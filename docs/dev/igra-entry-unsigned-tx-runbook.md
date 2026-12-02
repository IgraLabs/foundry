# IGRA Entry Unsigned Transaction Runbook

This document describes how to build, verify, sign, and broadcast an IGRA **entry** transaction
(payload header `0x92`) that spends KAS held by a multisig address of the same kaspawallet key tree
as the bridge, using the `cast igra` CLI. It complements
[igra-exit-unsigned-tx-runbook.md](igra-exit-unsigned-tx-runbook.md); the artifacts, signing, and
broadcast flow are the same.

An entry locks KAS in the IGRA KAS locking script and credits the same amount of iKAS to an L2
address (see [IGRA Tech Specs - Transaction Protocol.md](IGRA%20Tech%20Specs%20-%20Transaction%20Protocol.md),
section 4.3).

## What The Entry Commands Enforce

`build-entry`, `verify-entry`, and `sign-entry` accept only transactions with this shape:

- **Payload:** `[0x92] [20-byte recipient] [u64 little-endian amount in sompi] [u32 big-endian nonce]`,
  with the nonce mined so the txid starts with the configured IGRA prefix.
- **Lane:** an IGRA lane subnetwork id (Kaspa transaction version 1), as for exits.
- **Output 0:** the KAS locking output, using the IGRA KAS locking script, for exactly the payload
  amount. The amount must be at least 1 KAS.
- **Output 1 (optional):** change, which must go back to the source address.
- **Inputs:** UTXOs of ONE multisig address of the configured key tree. Every UTXO uses the same
  kaspawallet path `m/<cosigner>/<keychain>/<index>`, and its script must equal the script derived
  from the configured kpubs at that path.
- **Never the bridge itself:** spending the IGRA KAS locking script is refused, because an entry
  must bring KAS in from outside it.
- **Recipient:** a `0x`-prefixed 20-byte address. Mixed-case input must carry a valid EIP-55
  checksum. The manifest stores the checksummed form.

The exit commands refuse entry manifests, and the entry commands refuse exit manifests.

## Input JSON

```json
{
  "locking_utxos": [
    {
      "transaction_id": "<64-hex txid>",
      "index": 0,
      "amount_sompi": 1000000000,
      "script_public_key": { "version": 0, "script": "<P2SH script of the source address>" },
      "derivation_path": "m/<cosigner>/<keychain>/<index>"
    }
  ],
  "entry": {
    "recipient": "0x<20-byte L2 address>",
    "amount_sompi": 100000000
  },
  "change": {
    "derivation_path": "m/<cosigner>/<keychain>/<index>",
    "amount_sompi": 899950000
  },
  "fee_sompi": 50000,
  "multisig": {
    "minimum_signatures": 2,
    "extended_public_keys": ["kpub...", "kpub...", "kpub..."],
    "ecdsa": false
  }
}
```

Inputs must equal outputs plus `fee_sompi`. The builder reports the transaction mass in the
manifest (`mass.effective_mass`). Size the fee to your node's relay fee rate, and rebuild if needed.

## Build, Verify, Sign, Broadcast

```bash
cast igra build-entry \
  --network mainnet --tx-id-prefix 97b1 --lane-id 97b10000 \
  --input entry-input.json --out-json unsigned-entry.json --out-hex unsigned-entry.hex

cast igra verify-entry --manifest unsigned-entry.json --hex unsigned-entry.hex

cast igra inspect-exit --network mainnet --hex unsigned-entry.hex   # decodes the 0x92 payload too

# each signer, in turn
cast igra sign-entry --manifest unsigned-entry.json --hex unsigned-entry.hex \
  --keys-file <kaspawallet keys.json> --out-hex signed-1.hex

# once fully signed
cast igra verify-entry --manifest unsigned-entry.json --hex signed-2.hex \
  --allow-signatures --require-fully-signed \
  --broadcast --kaspa-rpc-url grpc://<node>:16110
```

`sign-entry` verifies the signed result with the entry rules before writing any output.
`verify-entry --broadcast` runs the full script validation before submitting.
