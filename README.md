# Neutral Federated Oracle (NFO)

**The Unstoppable, Decentralized Brain for a Fair Internet**

[![Version DOI](https://img.shields.io/badge/Version%20DOI-10.5281%2Fzenodo.25455312-blue)](https://doi.org/10.5281/zenodo.25455312)
[![Concept DOI](https://img.shields.io/badge/Concept%20DOI-10.5281%2Fzenodo.24698749-lightgrey)](https://doi.org/10.5281/zenodo.24698749)

## The Core Problem

Current AI is centralized, easily censored by states or corporations, and relies on massive data extraction. Furthermore, Open Source software is highly vulnerable to supply-chain attacks (e.g., a single compromised maintainer can backdoor millions of systems).

## The Solution: The NFO Ecosystem

The NFO is not a chatbot. It is a decentralized, federated neural network that serves as the validation layer for the entire ITS-TGO ecosystem. It combines three radical technologies:

1. **Neutral Federated Learning:** The AI learns locally on user devices. Raw data never leaves the `.seal` container. Only encrypted model updates are shared, making censorship impossible.
2. **Moving Target Memory (MTM):** Code and data fragments never rest on a single device. They are split, encrypted, and constantly moved through the DNS-Mesh (Channel Hopping). Attackers cannot find or poison the network.
3. **Ephemeral Code Composition (ECC):** Open-source libraries are no longer downloaded as static files. They are split into mathematical fragments, sourced from different independent projects, and assembled in volatile memory only when needed. No single point of failure.

## The Incentive: Proof of Federated Contribution (PoFC)

If users contribute their compute power and data to train this AI, they must be rewarded. The NFO uses **Aura-Seeds**. When a user's hardware successfully trains a model update, its Hardware (Z6) generates a zero-knowledge proof (the Seed). This Seed is bound to the user's Aura. The IIS (Investment & Royalty Engine) uses these Seeds to reward users anonymously when the NFO generates economic value.

## Ecosystem Integration

The NFO is the cognitive layer of a five-part ecosystem:

1. [ITS Framework](https://github.com/its-tgo-collective/individual-tech-seal-and-framework): Provides the Aura and Z6 Hardware rules.
2. [TGO Framework](https://github.com/its-tgo-collective/tech-governance-organization): Provides the governance and the Immutable Core Intent (prevents AI bias).
3. [ITS Art & NFT Protocol](https://github.com/its-tgo-collective/its-art-and-nft-protocol): Allows artists to train the AI without their art being stolen.
4. [Do-Not-Sense Mesh](https://github.com/its-tgo-collective/do-not-sense-mesh): Provides the physical privacy layer for human contributors.
5. **NFO (This Repo):** The decentralized brain that processes and validates information without a central server.

### Usage Markers & Standalone Provenance

UsageMarkers for `.seal`-protected data can be produced today without the
TGO network using `../individual-tech-seal-and-framework/prototypes/seal-provenance-token/`
(PQC-encrypted log store, ML-DSA-65 signatures). The prototype exports a
Merkle root that can later be anchored on the Storage Chain via NFO
attestation (`StorageChain::anchor_merkle_root`).

## License

- Concept and philosophical texts (e.g. MANIFESTO.md, ECOSYSTEM_MAP.md): CC0-1.0
- Specifications, reference implementations, contracts, .seal and Z6 definitions: ITS Public License v1.2.0 (see LICENSE.md)
- Names "ITS", "TGO", "Aura", "Z6": trademarks of The ITS Collective; no trademark license granted

See NOTICE.md for licensor identification, Core Intent, and contract addresses.

## Resources

- NFO v1.3.0 (Version DOI): [10.5281/zenodo.25455312](https://doi.org/10.5281/zenodo.25455312)
- NFO Concept (Concept DOI, always latest): [10.5281/zenodo.24698749](https://doi.org/10.5281/zenodo.24698749)
- Individual Tech Seal (ITS): [10.5281/zenodo.24055640](https://doi.org/10.5281/zenodo.24055640)
- TGO Framework: [10.5281/zenodo.24056813](https://doi.org/10.5281/zenodo.24056813)
- DNS-Mesh: [10.5281/zenodo.24660460](https://doi.org/10.5281/zenodo.24660460)
- ITS Art & NFT Protocol: [10.5281/zenodo.24093654](https://doi.org/10.5281/zenodo.24093654)
