# Technical Specification: Neutral Federated Oracle (NFO)

## 1. Ephemeral Code Composition (ECC)
To eliminate supply-chain attacks (like the xz-utils backdoor), the NFO does not store static software libraries.
*   **Fragmentation:** An algorithm (e.g., AES encryption) is mathematically split into 100 distinct fragments.
*   **Distribution:** These fragments are hosted on different nodes across the DNS-Mesh, maintained by different developers.
*   **Execution:** When a device needs to execute a function, it pulls the fragments via Channel Hopping, assembles them in the volatile memory (Operative Chain), executes the action, and immediately zeroizes (deletes) the memory.
*   **Security:** An attacker would have to compromise all 100 sources simultaneously and intercept the ephemeral assembly process. This is mathematically and physically near-impossible.

## 2. Moving Target Memory (MTM) & Channel Hopping
Data and model updates are never static.
*   The NFO constantly changes the frequency, IP, and routing path (Channel Hopping) for data transmission.
*   Model updates are split into micro-packages. If a hostile actor tries to intercept them, they only capture useless, encrypted noise. The "memory" of the network is constantly moving.

## 3. Proof of Federated Contribution (Aura-Seeds)
How do we reward users without violating their privacy?
*   **Local Training:** The NFO sends the current model to the user's device. The device trains on the user's local data (e.g., verifying a fact within the `.seal` container).
*   **The Seed:** The device generates a cryptographic proof of work (the Aura-Seed). It contains no personal data, only a mathematical proof that the device did the work.
*   **Reward:** The ITS `ITSRoyaltyEngine` reads the Aura-Seed and distributes micro-royalties to the user's hardware wallet.

## 4. Byzantine Fault Tolerance (Anti-Poisoning)
Because anyone can join the network, we must prevent bad actors from poisoning the AI.
*   The NFO uses BFT algorithms to ignore outliers. If 1,000 nodes send a correct update and 3 nodes send malicious data, the network mathematically filters out the malicious nodes.
*   Furthermore, every node requires a valid ITS Aura. Bots or compromised servers without human backing cannot participate in the training.

## 5. The Compute Threshold (Early Node Incentive)
To train the decentralized AI (NFO), we need compute. The network cannot start without early contributors.
*   **Proof of Early Contribution (PoEC):** The first 10,000 devices that provide compute for the NFO receive a 5x multiplier on their Aura-Seed rewards.
*   **The Trap for Latecomers:** Once the NFO reaches a critical mass (e.g., 1 million nodes), the reward drops to a baseline. If a user waits, their compute is no longer needed, and they lose their stake in the network. The system forces users to move *now*.
