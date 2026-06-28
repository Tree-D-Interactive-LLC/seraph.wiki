The Frame is the atomic unit of the substrate. It is what is created on ingest, it is composed of:

Key fields: 
identity (id UUIDv7, watermark, parent_id, status), 
content (content, content_hash), 
semantics (embedding f32, quantized_fine u16, codes packed 4-bit for v2), 
graph (in_degree, model_id),  
mode-gated fields (customer_uuid 16B + writer_signature 64B in SECURE; marking_bytes in Gov).

The lifecycle:
Frames are **never modified**. Supersession, consolidation, and correction all produce new frames.

1.Parent Selection
2.Watermark Computation
3.Frame Construction
4.Commit
5.Update Graph
6.Eigenframe Promotion Criteria check

Types of frames
Genesis Frame:  version, creation time, model_id, config hash, anchor token, operator identity
