Every frame's watermark depends on its parent's watermark, which depends on *its* parent's watermark, all the way back to genesis. Modify one frame's content, embedding, or parent, and every descendant watermark breaks. This is the same mechanism as a blockchain — but SERAPH didn't add it for security. It's a consequence of how the watermark formula works.

**What this gives you:**
- Tamper-evidence across the entire store. `verify()` validates the full chain in one call.
- Every frame traces back to genesis. "When did we first know this?" has an exact, cryptographic answer.
- **Genesis attestation** binds the chain root to creation timestamp, embedding model, configuration, and optionally an external time proof (RFC 3161, OpenTimestamps) and operator identity. Every frame in the chain inherits this binding. Tampering with any genesis field invalidates the entire store.
- **Tip anchoring** periodically timestamps the current chain tip against an external authority, bounding every frame's existence time from both directions — creating a **temporal lattice** where each piece of knowledge has a provable earliest and latest existence time.
