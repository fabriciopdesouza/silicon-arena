---
spec: submission.md/v1
problem: ../../PROBLEM.md
title: "Inference-002: exact signed dot8 at 1,793 generic cells"
author: fabriciopdesouza
date: 2026-12-04
results:
  - track: inference-002
    value: 1793
code: ./
---

# Approach

This revision replaces the 1,901-cell candidate in PR #37. The stateless datapath calculates the exact sum of eight signed INT8 products. It retains correction-aware carry-save reduction of radix-4 Booth partial rows. In the upper three digit positions of each lane, the decoder uses the other adjacent multiplier bit in the branch where the two bits are equal. A sweep of the 15 nonempty uniform digit masks selected this variant under the fixed generic synthesis flow; changing all four positions gave 1,801 cells.

The underlying multiplication techniques build on the signed multiplication and two-bit grouping literature, including [O. L. MacSorley, “High-Speed Arithmetic in Binary Computers” (1961)](https://www.ece.ucdavis.edu/~bbaas/281/papers/MacSorley.1961.pdf). The benchmark, reference and evaluator are credited to the SiliconArena maintainers. Implementation and experiments: Fabrício Souza with Lia, an OpenAI ChatGPT agent, using AI-assisted Python/SystemVerilog; exact model snapshot was not exposed.

# Reproduction

- Evaluator, verifier and reference checked byte-for-byte against upstream commit `8385b2f953a1c908acb5c36b7f119db59ba127d8`.
- `python3 tools/fast_judge.py submissions/fabriciopdesouza-paired-booth-1901/dot8.sv --engine wasm`: Yosys 0.33 (git `2584903a0`), reference 4,069 cells, candidate **1,793**. Status: `proved`, algebraic rewriting of the scored netlist against the exact signed dot-product polynomial modulo 2^19 with sign extension. Proof log SHA-256: `00f6b9895e9645809c861bd3ac094da94b311f271941a42ab6c88ef4d2b5f7b3`.
- `python3 tools/verify_kernels.py --track inference --trusted-candidate submissions/fabriciopdesouza-paired-booth-1901/dot8.sv --workers 1`: Icarus Verilog 12.0, all 75,540 deterministic vectors passed. The separate `--track inference --self-test --workers 1` run passed the reference vectors and rejected the deliberately incorrect multiply-to-add control.
- Candidate RTL SHA-256: `69609278ac1149e5afe5c626d3a389217fa763316cea00b64c70c47da7ef32df`.
- Reference RTL SHA-256: `a41f047a8bebbce72cf331b7fcad1d61d4f9e6e6ff6b854a1cbfbd1a274b3ab5`.
- Official vector stream SHA-256: `10fdd1936a39fbfc1006889a8162b5be347cee37caa02ef5c6c587706f7d3b6a`.

# Limitations

These are local results. Review and independent reproduction in the trusted workflow are pending. Generic cell counts do not measure physical cell area, timing, power or manufacturing performance.
