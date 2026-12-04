---
spec: submission.md/v1
problem: ../../PROBLEM.md
title: "Inference-002: exact signed dot8 at 1,791 generic cells"
author: fabriciopdesouza
date: 2026-12-04
results:
  - track: inference-002
    value: 1791
code: ./
---

# Approach

This revision replaces the 1,793-cell candidate in PR #37. The stateless datapath computes the exact sum of eight signed INT8 products. The radix-4 Booth decoder is unchanged. For columns 0–2, partial products are reduced to two rows independently in groups of two and six lanes. The remaining bit piles are combined for the global carry-save reduction and final addition. Local and global reductions preserve weighted column sums; the interface, precision and combinational behavior are unchanged.

The underlying multiplication techniques build on the signed multiplication and two-bit grouping literature, including [O. L. MacSorley, “High-Speed Arithmetic in Binary Computers” (1961)](https://www.ece.ucdavis.edu/~bbaas/281/papers/MacSorley.1961.pdf). The benchmark, reference and evaluator are credited to the SiliconArena maintainers. Implementation and experiments: Fabrício Souza with Lia, an OpenAI ChatGPT agent, using AI-assisted Python/SystemVerilog; exact model snapshot was not exposed.

# Reproduction

- Evaluator SHA-256: `ff6ce60e72a7cb8e6b0d58117583978bfeb5e072c97f5b8f6178b9ae85a5cb9b`. Vector verifier SHA-256: `f890b8d6bfabbddb00cd5a4385ddc71691a1c9772c45c9f3e22f79ce63f53b32`.
- `python3 tools/fast_judge.py submissions/fabriciopdesouza-paired-booth-1901/dot8.sv --engine wasm`: Yosys 0.33 (git `2584903a0`), reference 4,069 cells, candidate **1,791**. Status: `proved`, algebraic rewriting of the scored netlist against the exact signed dot-product polynomial modulo 2^19 with sign extension. Proof log SHA-256: `00f6b9895e9645809c861bd3ac094da94b311f271941a42ab6c88ef4d2b5f7b3`.
- `python3 tools/verify_kernels.py --track inference --trusted-candidate submissions/fabriciopdesouza-paired-booth-1901/dot8.sv --workers 1`: Icarus Verilog 12.0, all 75,540 deterministic vectors passed. The separate `--track inference --self-test --workers 1` run passed the reference vectors and rejected the deliberately incorrect multiply-to-add control.
- Candidate RTL SHA-256: `4cf26c320e34fa918b6cdfa914ffe9c5e9eacd956a5532c272fc6c5cd2b4d164`.
- Reference RTL SHA-256: `a41f047a8bebbce72cf331b7fcad1d61d4f9e6e6ff6b854a1cbfbd1a274b3ab5`.
- Official vector stream SHA-256: `10fdd1936a39fbfc1006889a8162b5be347cee37caa02ef5c6c587706f7d3b6a`.

# Limitations

These are local results. Review and independent reproduction in the trusted workflow are pending. Generic cell counts do not measure physical cell area, timing, power or manufacturing performance.
