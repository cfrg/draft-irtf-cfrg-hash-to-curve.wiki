This page collates known applications that require a hash-to-curve operation, split based on whether a random oracle or nonuniform encoding is required.

Random oracle encoding:
- [CPace](https://datatracker.ietf.org/doc/draft-haase-cpace/)
- [OPAQUE](https://datatracker.ietf.org/doc/draft-krawczyk-cfrg-opaque/) and [VOPRF](https://datatracker.ietf.org/doc/draft-irtf-cfrg-voprf/)
- [BLS Signatures](https://datatracker.ietf.org/doc/draft-irtf-cfrg-bls-signature/)
- [SPAKE2](https://datatracker.ietf.org/doc/html/draft-irtf-cfrg-spake2-10) 
- [AuCPace](https://datatracker.ietf.org/doc/draft-haase-aucpace/)
- [TrustToken](https://github.com/WICG/trust-token-api) (and [its implementation](https://github.com/google/boringssl/blob/eeb5bb3561347f121911781754cd464bf49e2c32/crypto/ec_extra/hash_to_curve.c))

Nonuniform encoding:
- [VRF](https://datatracker.ietf.org/doc/draft-irtf-cfrg-vrf/)