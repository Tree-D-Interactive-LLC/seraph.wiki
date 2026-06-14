SERAPH 0.2.0 — leaner stores, faster at scale, and bring-your-own encoder
0.2.0 is all about making SERAPH comfortable at large sizes and flexible about how you embed.

Your stores get a lot smaller. The same content now lands in roughly a quarter of the disk space. Big knowledge stores that used to feel heavy are now compact enough to keep around without thinking about it.

Search stays fast as you grow. Queries against very large stores — hundreds of thousands to a million-plus entries — return near-instantly. Scaling up no longer means trading away responsiveness.

Building large stores is quicker. Bulk ingest and re-encoding run a tuned pipeline under the hood, so loading a big corpus finishes noticeably faster.

Use any embedding model you like. SERAPH is no longer limited to its built-in encoders. Point it at your own model, calibrate it once, and you're set — the store remembers everything it needs, so it opens and works anywhere without extra setup or files on the side. Two encoders ship built-in for the common cases.

Self-contained, portable stores. A store is a single file that carries its own settings — copy it between machines and it just works.

All of this is available the same way in both Python and the C/FFI API — same calls, same behavior, your choice of language.