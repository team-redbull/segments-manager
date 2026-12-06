---
type: llm
focus: trace
weight: 1
---

Explains that the activity raises SegmentPoolExhaustedError only on an HTTP 503 from POST /api/segments/allocate, which segments-manager returns when it found no Available segment at site2 at that moment, so the pool was most likely genuinely empty then
