# Agent Deed — ledger anchors

Daily signed ledger-head statements from the Agent Deed registry (https://agentdeed.ai). Each file under anchors/ is the registry's statement of its own history for one UTC date: the SHA-256 head over the canonical list of every ledger record, signed by the registry's operational key (hybrid Ed25519 + ML-DSA-65), chained to the previous day's head. Recompute the head from the public ledger and compare: a registry database that does not recompute to an anchored head has been rewritten. The .ots files are OpenTimestamps proofs for the same head hashes.
