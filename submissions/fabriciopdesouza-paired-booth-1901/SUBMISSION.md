# Inference-002: correction-aware signed INT8 dot product

This independent combinational implementation computes the exact sum of eight signed INT8 products. It uses radix-4 Booth rows and pairs each sign-correction bit with its signed least-significant partial-row bit at the first 3:2 reduction when available. This reuses an existing intermediate Boolean signal. It retains the required interface and introduces no state, approximation or latency.

- **Candidate:** 1,901 mapped generic cells, local Yosys 0.33 (git 2584903a0; YoWASP package 0.33.0.0.post574).
- **Fixed controls:** the official judge reproduced the 4,069-cell reference and algebraically proved the candidate netlist against the exact signed dot-product polynomial. Icarus Verilog 12.0 checked the reference and candidate separately on all 75,540 official deterministic vectors, using two shards; the intentionally incorrect reference control was rejected.
- **Candidate SHA-256:** `01f6353ad616d9318e21435a676ddd129c14ce33399b9790c18dc7cc8331eee7`.
- **Official vector stream SHA-256:** `10fdd1936a39fbfc1006889a8162b5be347cee37caa02ef5c6c587706f7d3b6a`.
- **Judge revision:** `59f555bb199d7119cb0ae7fba6d4f0d93efa1835`. Verified with the fixed synthesis flow published by SiliconArena.
- **Attribution:** Developed for Fabrício Souza through Lia, an OpenAI ChatGPT agent, with OpenAI AI-assisted coding, local Python/SystemVerilog, Yosys and Icarus. The exact assistant model snapshot was not exposed. No paid model API was used for this work.

These are local results, not an official rank or a measurement of timing, area, power or manufacturing performance.
