# Caraxes Labs

GPU systems research for deterministic RLVR execution and hybrid-LLM state protection on Blackwell (`sm_120`).

![Caraxes Labs Single-GPU Blackwell Overview](charts/blackwell_overview.png)

All hardware measurements below are **single-GPU** runs on **`NVIDIA RTX PRO 6000 Blackwell Server Edition` (`sm_120`, `94.97 GiB` GDDR7 ECC, `1,597 GB/s` physical peak, `600 W` TDP)**. `RTX PRO 6000` does not support NVLink; multi-node RDMA / NVLink evaluation (including separate datacenter Blackwell `B200`/`GB200` builds and AMD `MI300X` cross-vendor runs) is **planned** for cluster pilots.

---

## Primary Focus

| Repository | Problem & Scope | Key Single-GPU Blackwell Results | Runnable Locally |
| :--- | :--- | :--- | :--- |
| **[`caraxes-deterministic-rl`](https://github.com/caraxes-labs/caraxes-deterministic-rl)** | Reduction-boundary RLVR determinism, MoE Top-8 router stability, shared-memory weight arena, compared against Thinking Machines, `SGLang` / `TBIK`, `vLLM` (NVIDIA + AMD Instinct), `BlockLock`, and `EigenAI` | `Qwen2.5-7B` `B=1..64` & partitioned `TP=1..8` (1-GPU sim) drift `1,780 -> 0`; MoE Top-8 flips `38.48% -> 0.00%`; `0 / 65,536` `NVFP4` bitdiffs; `1.04 TB/s` exact `f64` reduction; `18.80x - 19.17x` det-SGMV (`BitDiff = 0`). End-to-end `vLLM`/`SGLang` `tok/s` benchmark pending. Includes an **MIT-licensed open reference CUDA kernel** (`reference/batch_invariant_rmsnorm.cu`). | `make -C reference && python reference/verify_rmsnorm_cpu_parity.py --lib reference/libcaraxes_ref_rmsnorm.so` |
| **[`caraxes-kv-erasure`](https://github.com/caraxes-labs/caraxes-kv-erasure)** | Zero-copy `RS(20,16)` parity generation for overwritten `Gated DeltaNet` / hybrid-LLM states (`101` heterogeneous tensors) & co-located `+25%` VRAM blind 1-/2-error SDC scrubbing | `1,478.9 GB/s` physical RW (`92.6%` of `1,597 GB/s` Server Ed.; **`1,183.2 GB/s` payload**); `0.089 - 0.1488 ms` (`2.15x - 2.81x` vs `torch.cat`) on live `Qwen/Qwen4-35B-A3B-FP8`; `1,000` 1-err + `500` 2-err blind SDC heals (`BitDiff = 0`); `0.179 ms` single-GPU compute heal (excluding network shard gather). | `python benchmarks/reproduce_baseline_pain.py`<br>`python tests/test_c_abi_contract.py` |

## Supporting Repository

- **[`caraxes-exact-optim`](https://github.com/caraxes-labs/caraxes-exact-optim)** - `6.03125 B/p` lossless-32-bit-master optimizer (`Qwen2.5-14B` full-param on 1x `95 GiB` at `87.63 GiB`, `1,239.6 tok/s`, `+21.0%` vs `bitsandbytes`; `99.98%` active weights at `LR = 5e-6`; `0` `Inf` at `|g| = 1e25`) + phase-aware NVML power/clock capping (`+31.0% TFLOPS/W` at `300 W`; `52.53 W` at `180 MHz`).

*(Additional experimental research prototypes - verifiable inference, zero-VRAM data attribution, and reversible symplectic dynamics - are maintained privately pending full-scale end-to-end evaluation.)*

---

## Verification Transparency

- **No self-testing mocks:** Without `--lib <compiled_binary>`, repository `tests/test_c_abi_contract.py` scripts verify C-ABI header declarations and 64-bit struct layouts only (no simulated decoding, optimization, or cryptographic checks in Python). For live open GPU verification, compile and run `caraxes-deterministic-rl/reference/batch_invariant_rmsnorm.cu`.
- **Formal arithmetic models (`45` Lean 4.36.0 theorems | `22` non-vacuous Z3 5.5.0 scopes):** Machine-checked mathematical models (`0 sorry`, `0 axiom`, `0 admit`, `0 native_decide`) covering arithmetic/rounding/protocol specifications across the core suite. Proofs cover the mathematical specifications, not CUDA/Rust memory safety.
- **SHA-256-anchored Blackwell receipt ledger** (raw unredacted logs supplied during pilot evaluation):
  - NVML power/clock + 1,000-step readback (`e35cb554110f9e4a`): `54c8da5db25d3ecb8174dd138c28ae951228f0ac21611265f4d04b522f42f37d`
  - `Qwen2.5-14B`/`7B` + Split-KV suite (`2fe328cf8aa8981b`): `9b28990fc1718d6478ebabdb9fe3eb51d0ce9018e90b4884b605b7f57382aa0c`
  - Unified multi-module Blackwell suite (`44f9e2435549fcda`): `e627d831df3a4b67c8c7f8de9231045121cd1323baacf0218f3bccce66fe1b20`

## Pilot Evaluation & Contact

For challenge-response evaluations on your own inputs, multi-node cluster pilots, or source-available security audits inside your perimeter: `caraxeslabs@protonmail.com`.
