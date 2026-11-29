I build signing protocols and proof systems as typed Rust whose laws are stated before the code and witnessed by tests or Lean proofs; a claim carries only measured numbers.

### Personal R&D

**PayMoney**
- Revolut transactions proven from XMSS-signed TLSNotary attestations: a Plonky3 proof per leg, aggregated into one signed sum; 7 STARK proofs aggregated and the root verified in a fresh Chromium worker in 350.4 s at about 5.9 GB peak Wasm memory.
- Payment page from Ed25519 compact-JWS orders with Polish VAT split payment; invoice totals proven in Lean against art. 106e: overflow refused exactly when it occurs, totals invariant under line order.

**bareminimum**
- Gateway that pseudonymizes Polish personal data before it leaves the operator: fine-tuned GLiNER2 NER for names and places, LightOnOCR for scanned pages, checksum grammars (PESEL, NIP, IBAN, Luhn) and HMAC-keyed stand-ins that keep a name's declension.

**Quantum-resistant privacy vault**
- Design on Stwo over M31 with Poseidon2 commitments and hash-based threshold authorization, leaving no Shor target in authorization, settlement or proving.

Rust, C/C++, Solidity, Python, Lean · Stwo, Plonky3, Circom, Gnark, Garaga · TLSNotary/mpz, Qiskit, TFHE

[LinkedIn](https://www.linkedin.com/in/neotheprogramist) · [pavlnowak@gmail.com](mailto:pavlnowak@gmail.com)
