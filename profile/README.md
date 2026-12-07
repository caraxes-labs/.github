# Caraxes Labs

**Formally verified CUDA kernels: TB/s GPU erasure coding, bit-exact deterministic RL/inference & `6.03125 B/p` lossless-master training (`Lean 4.36.0` / `Z3 5.5.0`).**

![Caraxes Labs Live Blackwell Overview](charts/blackwell_overview.png)

Every metric below is measured on physical **`NVIDIA RTX PRO 6000 Blackwell Server Edition` (`sm_120`, `94.97 GiB` GDDR7 ECC, `1,597 GB/s`, `600 W` TDP)** and pinned to its exact testbed (**honest TRL 3-4 single-GPU silicon; multi-node NVLink5/RDMA evaluation conducted in cluster pilots**). Public repositories ship C-ABI GPU interface headers (`include/*.h`), runnable baseline reproduction harnesses, `ctypes` / Rust contract test suites, and sanitized telemetry receipts.

---

## Complete 6-Repository Architectural Stack

| Repository | Layer / Problem Solved | Verified Blackwell / CPU Headline (Exact Testbed) | Local Verification (2-10 s) |
| :--- | :--- | :--- | :--- |
| **[`caraxes-exact-optim`](https://github.com/caraxes-labs/caraxes-exact-optim)** | `6.03125 B/p` full-param optimizer, `2.65x` live VRAM / `1.99x` canonical checkpoint compaction & Two-Phase hardware DVFS | **`Qwen2.5-14B` full-param** on 1x 95 GiB (`87.63 GiB`, `1,239.6 tok/s`, **`+21%`** vs `bnb`, PyTorch **OOM**); 7B **`99.98%`** alive @ `LR=5e-6`; 1,000-step **`rel_l2 = 2.86e-5`** (`3.331 ms / 256M`); DVFS **`-50%` W (`+31.0% TFLOPS/W`, `100%` compute / `0%` SW PWM) -> `52.5 W @ 180 MHz` (`-91.2%`)** | `python benchmarks/reproduce_baseline_pain.py`<br>`python tests/test_c_abi_contract.py` |
| **[`caraxes-deterministic-rl`](https://github.com/caraxes-labs/caraxes-deterministic-rl)** | Reduction-boundary RLVR determinism, zero-copy `KL === 0.0`, `0-ULP` `NVFP4` & MoE router stability | **7B TP drift `1,780 -> 0`**; **MoE Top-8 flip `38.48% -> 0.00%`**; **`KL === 0.0`** zero-copy (`310/310` ptrs); **`0 / 65,536`** `NVFP4` (`Ampere === Blackwell`); **`1.04 TB/s`** exact reduction; **`19.17x`** det-SGMV (`BitDiff=0`) | `python benchmarks/reproduce_baseline_pain.py`<br>`python tests/test_c_abi_contract.py` |
| **[`caraxes-kv-erasure`](https://github.com/caraxes-labs/caraxes-kv-erasure)** | Line-rate GPU parity generator & blind SDC healer for disaggregated KV pools | **`1,461.6 - 1,478.9 GB/s` (`91.5%-92.6%` GDDR7)** cold `4 GiB`; **`1,000+500`** blind 1-/2-err SDC heals (`BitDiff=0`); **`0.179 ms`** live `Qwen/Qwen4-35B-A3B-FP8` 4-shard heal (`16,655x` vs recompute); honest Split-KV `0.92x @ 128K` / **`1.23x @ 256K`** | `python benchmarks/reproduce_baseline_pain.py`<br>`python tests/test_c_abi_contract.py` |
| **[`caraxes-ghost-shapley`](https://github.com/caraxes-labs/caraxes-ghost-shapley)** | Zero-VRAM training-data poison filtering, RK2 HVP curvature & near-duplicate cluster capping | **`0.00 B/p`** extra VRAM (`+8 pp` live `Qwen/Qwen4-35B-A3B-FP8` LoRA poison AUROC `0.84` vs `0.76`); controlled oracles: **`R = 0.9997`**, **`32/32`** (`0/68` FP), **`0/8` vs `8/8`** saddle flips, **`1.0000x`** 10x duplicate cap | `python benchmarks/reproduce_baseline_pain.py`<br>`python tests/test_c_abi_contract.py` |
| **[`caraxes-reversible-symplectic`](https://github.com/caraxes-labs/caraxes-reversible-symplectic)** | `O(1)`-VRAM bit-bijective symplectic dynamics (diagonal + coupled `force_fn` C-ABI) & prime-field transforms (`M31` / `BabyBear-31` / `Goldilocks-64`) | **`0 / 65,536` (`0.0%`)** drifted trajectories over 256 steps (`0.185 ms`) vs **`96.4%` FP64**; 32-stage `N=65,536` transform **`0.211 ms`** (`BitDiff=0`) | `python benchmarks/reproduce_baseline_pain.py`<br>`python tests/test_c_abi_contract.py` |
| **[`caraxes-privatezk-verifier`](https://github.com/caraxes-labs/caraxes-privatezk-verifier)** | Post-quantum verifiable inference opaque FFI interface & 130-vector Rust forgery harness | **1 CPU core binary** verifies 40L Hybrid-MoE (`6.03 MB`, `1,540 ms`) & Dense/Custom models at scaled width (`130/130` forgeries rejected, `0 B` weights read) + `411.6 ms` standalone GPU witnesses | `cargo test --release`<br>`python tests/forgery_harness.py --self-test` |

---

## Formal Verification Across the Caraxes Core Suite (`42 + 3 = 45` Lean 4 | `21 + 1 = 22` Z3)

Core mathematical invariants are machine-checked without gaps (**`45 / 45` Lean 4.36.0 theorems** with `0 sorry`, `0 axiom`, `0 admit`, `0 native_decide`, `0` warnings; **`22 / 22` Z3 5.5.0 non-vacuous `sat + unsat` proofs**):

- **Module-Specific Proofs (`42` Lean 4 theorems | `21` Z3 scopes):**
  - Verifiable Inference (`caraxes-privatezk-verifier`): `23` Lean 4 theorems + `14` Z3 scopes
  - KV Erasure (`caraxes-kv-erasure`): `7` Lean 4 theorems + `3` Z3 scopes
  - Reversible Symplectic & Domain Transform (`caraxes-reversible-symplectic`): `6` Lean 4 theorems + `1` Z3 scope
  - Data Quality Filtering (`caraxes-ghost-shapley`): `4` Lean 4 theorems + `2` Z3 scopes
  - Deterministic RL (`caraxes-deterministic-rl`): `1` Lean 4 theorem + `1` Z3 scope
  - Exact Optimizer & Checkpoint Compaction (`caraxes-exact-optim`): `1` Lean 4 theorem + `0` Z3 scopes *(paired with live 100% 16 GiB SHA-256 verification)*
- **Shared Core Arithmetic & Runtime Invariants (`3` Lean 4 theorems | `1` Z3 scope):** shared across internal multi-module kernels.
- **Disjoint Grand Total:** **`42 + 3 = 45` Lean 4.36.0 theorems** | **`21 + 1 = 22` Z3 5.5.0 scopes**.

---

## Licensing & Enterprise Supply-Chain Security Model

- **Why `caraxes-privatezk-verifier` uses `Apache-2.0` while the 5 GPU-kernel repositories are proprietary evaluation interfaces:** In `caraxes-privatezk-verifier`, **`Apache-2.0` applies strictly to the public opaque Rust/C-ABI interface crate (`include/caraxes_verifier.h`, `src/lib.rs`) and 130-vector forgery test harness** (containing zero prover/verifier internals) so enterprise compliance teams can embed the FFI and forgery suite directly into CI pipelines without licensing friction. The standalone CPU Verifier Core, GPU Prover, and all five GPU CUDA kernel implementations are closed-source commercial software licensed commercially for cluster pilots.
- **Zero Blind `dlopen()` Requirement for Hyperscale Pilots:** For frontier AI labs and enterprise security reviews, Caraxes supports **source-available CUDA security audits and reproducible builds inside the customer's security perimeter**, along with the full `lake build` / `z3` verification bundle and unredacted Blackwell hardware logs.

---

## Signed Physical Blackwell Receipt Ledger (Full 64-Char SHA-256)

Raw unredacted JSON logs matching these exact 64-character SHA-256 digests are provided in the evaluation data room:

| Physical Blackwell Run | Scope Covered | Full 64-Char File SHA-256 |
| :--- | :--- | :--- |
| Two-Phase Hardware DVFS + 1,000-Step Readback | NVML `300 W` DVFS (`+31.0%` TFLOPS/W, `0%` SW PWM), `180 MHz` deep hold (`52.53 W`), 1,000-step `kappa=10,000` SR/RNE convergence, cold `256M` step (`3.331 ms`) | `54c8da5db25d3ecb8174dd138c28ae951228f0ac21611265f4d04b522f42f37d` |
| Real LLM 14B/7B + Split-KV Suite | `Qwen2.5-14B` full-param 1x 95 GiB (`+21%` vs `bnb`), `Qwen2.5-7B` `LR=5e-6` (`99.98%`) & TP logit determinism (`0` drift), Shared-Prefix Split-KV (`0.92x @ 128K` / `1.23x @ 256K`) | `9b28990fc1718d6478ebabdb9fe3eb51d0ce9018e90b4884b605b7f57382aa0c` |
| Unified Multi-Module Blackwell Suite | PCIe Gen5 DMA & `16 GiB` zero-wipe SHA-256 restore, `4 GiB` KV parity (`1,461-1,479 GB/s`) + `1,000+500` blind SDC, `256`-step reversible symplectic (`0/65,536` drift), RK2 HVP saddle & `10x` duplicate cap | `e627d831df3a4b67c8c7f8de9231045121cd1323baacf0218f3bccce66fe1b20` |

## Contact & Cluster Pilot Evaluation

Run the public C-ABI contract and baseline reproduction harnesses in each repository locally, then contact `caraxeslabs@protonmail.com` for cluster pilot evaluations, evaluation data room access, and formal verification bundles.
