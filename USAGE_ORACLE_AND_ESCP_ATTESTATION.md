# NFO Usage Oracle & ESCP Attestation Specification

Status: Released  
Baseline: NFO v1.3.0 (Concept DOI: 10.5281/zenodo.24698749)  
Date-Baseline: 2026-12-20

## 1. Purpose
Defines how AI token usage and derived idea or input usage are measured inside the ESCP containment boundary and attested without exposing raw payloads or model weights.

## 2. Measurement Inside ESCP (Sisyphus-Sandbox)
2.1 Model operators within the sandbox shall emit signed Usage Reports: `(sealId, modelId, operatorId, tokenCount, usageEpoch, usageClass, canaryStatus)`.
2.2 Token counts cover input, output, fine-tuning, and distillation events.
2.3 Raw data, prompts, and weights remain inside containment. Only hashes and proofs leave the sandbox via Data Diode.

## 3. Canary, Watermark & Zero-Knowledge Proofs
3.1 `.seal` Context Payload includes canary/watermark markers.
3.2 Detection in model output, distillation, or training logs emits a signed Inclusion Event.
3.3 Where full inspection is not permitted, NFO supports Zero-Knowledge Inclusion Proofs showing that a `.seal` hash was ingested without revealing dataset contents or model weights.
3.4 Physical-layer anomalies routed from DNS-Mesh / Do-Not-Sense zones may be attached as supplementary Physical-Layer Evidence only under Multi-Eye quorum.

## 4. AITR (Autonomous Idea & Threat Routing)
4.1 Derived prompts, ideas, or data contributions entering the network shall be attributed to Aura-bound contributor IDs when cryptographically identifiable.
4.2 Attribution events route to ITSQuoteEngine/ITSRoyaltyEngine for split and impact tracking.

## 5. Attestation and Rebuttal
5.1 NFO emits signed Usage Attestations to the Storage Chain (WORM).
5.2 Final violation or usage finding requires at least two independent attestation quorums.
5.3 Attestations are rebuttable: operator or contributor may submit Counter-Proof within 30 days; a second quorum verifies.
5.4 Minority veto and Counter-Quorum safeguards apply under TGO rules.
5.5 Cryptographic facts (signed sandbox reports, canary hits, timestamped reservation) are non-votable evidence.

## 6. Separation of Concerns
- NFO measures and attests facts.
- TGO evaluates impact/feasibility norms.
- ITS handles SAU quote, escrow, royalty split, and payout.

## 7. Merkle-Root Anchoring & Standalone Usage Markers

1. UsageMarkers produced by the standalone prototype are encrypted at
   rest with ML-KEM-768 + XChaCha20-Poly1305 and signed with ML-DSA-65.
2. The prototype computes a SHA3-256 Merkle root over all log entries
   per epoch.
3. When the TGO network is available, the Merkle root is anchored on the
   Storage Chain via NFO attestation:
   `StorageChain::anchor_merkle_root(root, epoch)`.
4. No raw payloads, no end-user identifiers, no network egress from the
   prototype.
5. ViolationMarker issuance remains gated by Multi-Eye Phases 1–4 and
   is not triggered by the prototype.
