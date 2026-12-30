# Shared Contracts

Owns cross-machine interfaces and system-wide invariants. Keep one canonical definition for each contract; reference an existing authoritative definition if it lives elsewhere.

Each contract should identify its owner, producers, consumers, required behavior, version or revision, and compatibility expectations.

Changes affecting consumers require an issue-level coordination decision and compatibility verification before integration. Machine-local contracts belong in the machine.

The machine-readable issue context format (state blocks and typed events) used across issue trees is defined in [skills/context/FORMAT.md](../skills/context/FORMAT.md).
