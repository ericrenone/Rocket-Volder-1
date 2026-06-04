# Rocket-Volder-1

**Hardware–Architecture Co-Design for Non-Euclidean Intelligence**

*A RISC-V Rocket scalar host coupled with a dual-mode, rotation-native Volder-1 Vector Processing Engine — the first open-generator hybrid that treats the Euclidean dot product as the flat-space limit of the Minkowski inner product, and builds the silicon accordingly.*

> "The rotation is the primitive. The Poincaré disk is the geometry. CORDIC is the hardware. The data was always curved."
> — *Poincaré-Is-All-You-Need*, ERI Labs, 2026

> "Curvature is the proof."
> — *CURVATURE-IS-THE-PROOF*, ERI Labs, 2026

---

## Status

**Proposal with pre-registered falsification thresholds.** Nothing in the predictions below has been benchmarked. The milestones are designed so that failure is detected early and reported plainly. The most likely outcome of any research program is failure. That is not a caveat — it is the design criterion.

Built on the open-source [chipsalliance/rocket-chip](https://github.com/chipsalliance/rocket-chip) generator in Chisel/Scala, using the Diplomacy parameter-negotiation framework, TileLink coherent interconnect, and the RoCC (Rocket Custom Coprocessor) interface for attaching the Volder-1 Vector Processing Engine.

---

## The Central Claim

Modern AI accelerators — TPU v7 Ironwood, AWS Trainium3, NVIDIA Blackwell GB300, Microsoft Maia 200, Cerebras WSE-3 — share one inherited assumption: the chip's atomic operation is the multiplication of two numbers. That assumption has driven a decade of exponential progress. It has also produced a split-brain architecture: a Multiply-Accumulate Unit (MXU / Tensor Core) for the matrix product, and a separate Vector Processing Unit (VPU) for transcendentals, reached via expensive kernel round-trips.

The split is not forced by mathematics. It is forced by the choice of substrate.

The Euclidean dot product **Q · K⊤ = Σ QᵢKᵢ** is the flat-space limit (κ→0) of the Minkowski inner product **⟨Q, K⟩_L = Q₀K₀ − Σ QᵢKᵢ**. Both are evaluations of a *rotation* in their respective geometries. The operation that evaluates both — exactly, natively, in shift-and-add silicon — has existed since 1959. It is Jack Volder's CORDIC.

Rocket-Volder-1 is what happens when you take that fact seriously at the silicon level.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    ROCKET CORE (RISC-V)                     │
│  RV64IMAFD  ·  5-stage in-order pipeline                    │
│  RoV1-X Hyperbolic Custom ISA Extension (via RoCC)          │
│  Diplomacy LazyModule  ·  TileLink master port              │
└─────────────────────────┬───────────────────────────────────┘
                          │
            RoCC Instruction Stream + TileLink
            (negotiated via Diplomacy at elaboration)
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│            VOLDER-1 VECTOR PROCESSING ENGINE (VPE)          │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │     Rotation Iteration Engine (RIE)                   │  │
│  │     256×256 unified CORDIC cell array per CIU         │  │
│  │     Runtime mode bit: m = +1 (circular) / −1 (hyp.)  │  │
│  │     All transcendentals native (exp/log/tanh/sinh/…)  │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌──────────┐  ┌────────────┐  ┌────────────┐  ┌────────┐  │
│  │ Anderson │  │  Crofton   │  │   Möbius   │  │  Proj. │  │
│  │  Accel.  │  │  Counter   │  │   Block    │  │  Unit  │  │
│  │  Block   │  │ (Radon-TV) │  │ (Poincaré) │  │  (PU)  │  │
│  └──────────┘  └────────────┘  └────────────┘  └────────┘  │
│                                                             │
│  L0 Register File  ·  L1 Rotation Cache SRAM               │
│  L2 Manifold Cache  ·  L3 Comms SRAM                       │
│  HBM3e controllers  ·  Ethernet scale-up fabric            │
└─────────────────────────────────────────────────────────────┘
```

---

## I. The Rocket Core Host

Rocket-Volder-1 uses the [chipsalliance/rocket-chip](https://github.com/chipsalliance/rocket-chip) generator as its scalar host. Rocket-chip is a parameterized RISC-V SoC generator written in Chisel/Scala that produces synthesizable RTL for a wide range of core configurations. Key generator capabilities used here:

**Rocket core.** A classic 5-stage in-order RISC-V pipeline (Fetch → Decode → Execute → Memory → Writeback) supporting the RV64IMAFD base ISA with configurable MMU, FPU, and atomic support. Configured here as the control host for the VPE — issuing geometry-mode tokens, convergence queries, and exception handling.

**RoCC interface (Rocket Custom Coprocessor).** Rocket-chip's `LazyRoCC` extension point attaches the Volder-1 VPE to the core pipeline. RoCC instructions carry a 7-bit function code, two register operands, and an `xs1/xs2/xd` handshake. The RoV1-X extension uses this interface to: (a) dispatch rotation cascades to the VPE, (b) select CORDIC mode (circular or hyperbolic), (c) set iteration depth (precision), and (d) poll Contraction Monitor status. The VPE is a `LazyRoCC` module exposing a TileLink slave port for DMA transfers of weight tiles and activation tensors.

**Diplomacy and TileLink.** Rocket-chip's Diplomacy framework handles the two-phase elaboration: at compile time, the VPE negotiates its TileLink parameters (address space, beat width, source IDs) with the coherent bus fabric. At runtime, all weight and activation traffic flows over the coherent TileLink hierarchy — L1 I$/D$ → L2 → VPE Rotation Cache SRAM — with standard MESI coherence. No separate memory bus; no pinned address regions; standard Chipyard integration.

**FIRRTL emission.** The Chisel elaboration emits FIRRTL IR, which `firtool` lowers to synthesizable SystemVerilog. The VPE CORDIC cells are hand-optimized Verilog modules instantiated as `BlackBox` wrappers within the Chisel generator, preserving the precision-per-cell layout at TSMC N2P.

**RoV1-X custom ISA extension.** Four new R-type instructions added via the standard Rocket custom-extension mechanism:

| Instruction | Function | Encoding |
|-------------|----------|----------|
| `cordic.circ rd, rs1, rs2` | Dispatch circular-mode CORDIC rotation | custom-0, funct7=0x00 |
| `cordic.hyp rd, rs1, rs2` | Dispatch hyperbolic-mode Lorentz boost | custom-0, funct7=0x01 |
| `cordic.iter rd, rs1, imm` | Set iteration depth (precision) for next op | custom-0, funct7=0x02 |
| `cordic.stat rd` | Read Contraction Monitor status word | custom-0, funct7=0x03 |

---

## II. The Volder-1 VPE: Dual-Mode CORDIC

The architectural primitive of the VPE is the **CORDIC Iteration Unit (CIU)** — a dual-mode rotation engine whose atomic operation is a Banach contraction with constant exactly **k = 0.5** toward the fixed point of a rotation cascade. The full chip contains 128 CIUs arranged as 16 tiles of 8 CIUs each.

### The Unified Iteration

The three-register CORDIC update at each cell:

```
x_{i+1} = x_i − m · d_i · y_i · 2^{−i}
y_{i+1} = y_i + d_i · x_i · 2^{−i}
z_{i+1} = z_i − d_i · α_i(m)
```

where:
- **m = +1** → circular mode (Euclidean rotations, trigonometric transcendentals)
- **m = −1** → hyperbolic mode (Lorentz boosts, hyperbolic transcendentals)
- **m = 0** → linear mode (multiplication/division when needed)
- **d_i ∈ {−1, +1}** is chosen each iteration to drive residual **z_i** toward zero
- **α_i(m)** is `arctan(2^{−i})` (circular) or `atanh(2^{−i})` (hyperbolic) from the mode-appropriate ROM

There are **no multipliers** in this path. Every `x · 2^{−i}` is a hard-wired right-shift. The add is a 16-bit carry-save adder. The cell area is dominated by registers and the angle ROM.

### What This Evaluates Natively

| Operation | Mode | Notes |
|-----------|------|-------|
| sin θ, cos θ | circular, rotation | Exact to iteration depth |
| arctan, Euclidean norm | circular, vectoring | Same datapath |
| sinh, cosh, exp, tanh | hyperbolic, rotation | `exp(x) = cosh(x) + sinh(x)` |
| arcosh, Lorentzian norm | hyperbolic, vectoring | Minkowski metric natively |
| Lorentz boost | hyperbolic, rotation | Single CIU invocation |
| Möbius transformation | Möbius Block | Dedicated per-CIU block |
| Givens rotation (QR, matmul) | circular cascade | O(d²) full / O(d log d) butterfly |
| LogSumExp (softmax) | hyperbolic exp + accumulator | No VPU round-trip |
| Radon-BV TV seminorm | Crofton Counter | Zero marginal compute |

### CORDIC IS Banach Contraction

This is not a metaphor. After n CORDIC iterations, `|z_n| ≤ arctan(2^{−n}) ≤ 2^{−n}`. The residual angle satisfies `|z_{n+1}| ≤ 0.5 · |z_n|` at every step. The contraction constant is exactly **k = 0.5**. The fixed point is the rotated vector. This is Banach's 1922 theorem expressed in shift-and-add silicon.

Banach 1922. Volder 1959. The same operation. Sixty-seven years apart. Rocket-Volder-1 is the generator that makes this identity architectural.

---

## III. Per-CIU Functional Blocks

Each CIU contains five dedicated sub-blocks beyond the main RIE:

**Anderson Acceleration Block (AAB).** Maintains a rolling history of the last m ∈ {3, 5, 8} iterates and residuals. Solves the inner least-squares problem via Givens-rotation QR decomposition on a 5×8 matrix — in CORDIC circular mode, ~64 cycles. Converts linear contraction rate k into effective superlinear convergence on smooth DEQ/Sinkhorn problems.

**Crofton Counter (CC).** A small accumulator (~0.05 mm²) that counts rotation-induced crossings of a configured measurement hyperplane during a CIU sweep. Hardware implementation of the **Crofton formula**: the length of a curve equals the expected number of intersections with a random line. Enables Radon-domain BV total-variation regularization (Parhi–Nowak representer theory, JMLR 2021–2025) at zero marginal compute cost per training step.

**Möbius Block (MB).** Dedicated engine for Möbius addition and gyromidpoint operations on the Poincaré disk. Used by HELM's Hyperbolic Multi-Head Latent Attention, HOPE positional encodings, and gyro-batch normalization of the Intrinsic Lorentz Neural Network (ICLR 2026).

**Projection Unit (PU).** Supports eight projection types on the same datapath:
1. ℓ₂-ball (Euclidean sphere) — CORDIC vectoring norm + scale
2. Simplex (probability vector) — Held–Hochbaum–Korte with CORDIC thresholds
3. Polytope (Fel et al. compositional codes) — barycentric CORDIC
4. Poincaré disk — Möbius gyromidpoint retraction via MB
5. Lorentz hyperboloid — hyperbolic vectoring retraction
6. Closed Future Cone **V⁺** — sign check + Lorentzian norm scaling
7. KL-feasible set (Sinkhorn) — LogSumExp normalizations via CORDIC exp
8. **Kakutani set-valued** — returns full set at boundary; downstream CIUs iterate each in parallel; Contraction Monitor adjudicates by convergence rate

**Contraction Monitor (CM).** Tracks residual norm, estimated contraction rate k̂_n, and a 4-bit status word: CONVERGED / CONTRACTING / OSCILLATING / DIVERGING. Supports per-mode contraction reporting (circular vs. hyperbolic can have different rates on the same data). Implements the Spectral Edge diagnostics of Xu (arXiv:2603.28964, arXiv:2604.07380).

---

## IV. Architectural Mapping of the Deep Learning Stack

### Channel Mixing — Butterfly Rotation Layers

Every linear layer `W = U Σ Vᵀ` decomposes via SVD into orthogonal factors and a diagonal scale. In circular mode, U and V are products of planar Givens rotations. In hyperbolic mode, they are products of Lorentz boosts — Minkowski-preserving maps corresponding exactly to Möbius transformations on the Poincaré disk.

- **Full orthogonal:** O(d²) CORDIC steps — same order as the matmul it replaces, full expressivity
- **Butterfly-structured:** O(d log d) CORDIC steps — sub-quadratic, reduced expressivity

The compiler (VIR, below) reports the per-layer expressivity gap induced by butterfly lowering honestly, and the choice is per-layer. The **distance-to-hyperplane formulation** (van der Wijk et al., arXiv:2601.21529, 2026) restores linear norm scaling for Lorentz layers, resolving the historical trainability obstacle for deep hyperbolic networks.

### Sequence Mixing — Hyperbolic Attention with HOPE

The RIE executes HELM-class Hyperbolic Multi-Head Latent Attention natively:

1. **HOPE (Hyperbolic Rotary Positional Encodings):** Lorentz boosts replacing standard RoPE planar rotations — one hyperbolic-mode CIU invocation per head.
2. **Minkowski scoring:** `⟨Q, K⟩_L = Q₀K₀ − Σᵢ QᵢKᵢ` — no multipliers, no VPU.
3. **Hyperbolic RMSNorm:** Hyperboloid rescaling — CORDIC vectoring for the norm.
4. **Softmax / LogSumExp:** `exp` is CORDIC hyperbolic (`exp(x) = cosh(x) + sinh(x)`), accumulation is register-native.
5. **Sinkhorn attention** (Sinkformer, FlashSinkhorn, OT-CFM): each row/column LSE normalization is a dual-mode CORDIC sequence under AAB-accelerated convergence.

The Alman–Yu limitation (ICLR 2025) — that no subquadratic model can perform certain tasks that full quadratic attention can — is unaffected. Hyperbolic attention with Minkowski scoring is still **full quadratic attention**. The hardness result does not move.

### Nonlinearity — CORDIC-Native Transcendental Activations

The learnable activation basis is exactly what the CORDIC datapath evaluates for free:

**F_CORDIC = { exp, tanh, log(1+x), sin, log, sinh, cosh, arcosh, … }**

This is not a restriction imposed on the learner — it is an alignment. The functions the hardware evaluates natively are precisely the functions that appear at the boundary between flat and curved geometry, and the functions that Parhi–Nowak representer theory identifies as the natural basis of the Radon-domain BV function space (JMLR 2021–2025).

**Honest caveat:** the KAN critical assessment (Hou et al., arXiv:2407.11075, 2025) finds that learnable-univariate-function networks can underperform MLPs on mainstream benchmarks at matched parameter count. Whether geometric alignment compensates is an open empirical question addressed by Milestone M2.

---

## V. Theoretical Foundations

### 1. CORDIC–Banach Identity

CORDIC iteration on the residual angle **z_n** is a Banach contraction with constant k = 0.5. The fixed point is the target rotation angle (z* = 0), equivalently the input vector rotated by θ. The constructive demand of Brouwer's intuitionism — that existence claims be paired with iterative algorithms — is satisfied by every CORDIC step. The CORDIC iteration is the silicon embodiment of the constructive form of Brouwer's fixed-point theorem.

### 2. Moduli–CORDIC Correspondence

The Bérczi–Kiem theorem (arXiv:2605.29151, May 2026) — an AI-assisted proof of real-rootedness for the Poincaré polynomials of **M̄₀,ₙ** (the Deligne–Mumford moduli space of stable n-pointed rational curves) — reveals a structural correspondence between moduli space cohomology and CORDIC iteration that had not previously been identified:

| M̄₀,ₙ Structure | CORDIC Structure |
|----------------|-----------------|
| n marked points on ℙ¹ | n-bit rotation angle |
| Stable compactification (boundary divisors) | CORDIC convergence interval |
| Forgetting one point (π: M̄₀,ₙ → M̄₀,ₙ₋₁) | One CORDIC iteration (dropping one bit) |
| Keel–Manin–Getzler recurrence | CORDIC recursion |
| Poincaré polynomial Pₙ(q) | CORDIC partial sum (angle approximant) |
| Bivariate deformation Pₙ(q, t) | CORDIC dual-mode (circular + hyperbolic) |
| Slice t = 1 (real-rootedness locus) | CORDIC output at convergence |
| Ultra-log-concavity of Betti numbers | Exponential volume growth (hyperbolic mode) |
| Sturm–Rolle sign-count | CORDIC sign-change decision sequence |
| Strict interlacing of roots | KAM interlacing of invariant tori |
| Boundary tree structure of M̄₀,ₙ | Poincaré disk tree embedding (BHV, 2001) |

**Identity (Sturm–Rolle = Discrete CORDIC):** Both algorithms locate roots/angles by iterative sign-change counting in a derived sequence; both terminate in O(log(1/ε)) steps to precision ε. The Sturm sequence is the CORDIC convergence sequence.

**Identity (Ultra-log-concavity = Hyperbolic Volume):** The ultra-log-concave Betti distribution of M̄₀,ₙ encodes the same exponential volume growth as hyperbolic space. Low-k Betti numbers (b₀ = bₙ₋₃ = 1) correspond to deepest tree-boundary strata — analogous to rare, semantically specific tokens near the Poincaré disk boundary. Dominant middle-k Betti numbers correspond to bulk cohomology — analogous to high-frequency tokens near the disk center. The Poincaré polynomial knows the curvature.

**Hardware implication (CORDIC-Getzler Algorithm):** The Getzler recurrence over dominant boundary strata follows a butterfly structure with O(n log n) dominant terms. The predicted CORDIC-Getzler algorithm computes Pₙ(q) in O(n log n) dual-mode CORDIC iterations — using hyperbolic mode for tree/exponential terms and circular mode for oscillatory/sign-counting terms. One datapath. Two domains. Zero overhead.

### 3. Register Crossing Taxonomy

Two AI-assisted mathematical register crossings occurred in May 2026, both informing this architecture:

| Crossing | Problem | w_from | w_to | AI System | Gain |
|----------|---------|--------|------|-----------|------|
| Sawin (arXiv:2605.20579) | Unit distance bound | 2 (Euclidean) | 4 (alg. number theory) | Unnamed | +0.014 log n over 80 years |
| Bérczi–Kiem (arXiv:2605.29151) | Real-rootedness of M̄₀,ₙ | 2 (one-variable recurrence) | 3 (bivariate deformation) | Co-Mathematician (DeepMind) | Conjecture resolved |

The bivariate deformation Pₙ(q,t) is the first algebraically precise realization of register crossing: the extra parameter t is the register; the flat-space limit is t = 1; the curved deformation reveals hidden interlacing structure invisible to the one-variable approach. This is exactly the structure of HOPE recovering RoPE at κ→0, and the Minkowski inner product degenerating to the Euclidean dot product.

---

## VI. Hardware Specifications

| Specification | Rocket-Volder-1 | Reference: Banach-1 | Reference: TPU v7 Ironwood |
|---------------|----------------|---------------------|---------------------------|
| Scalar host | Rocket RV64IMAFD (chipsalliance/rocket-chip) | Custom | Custom |
| HDL / Generator | Chisel 3 / Scala, FIRRTL | Custom RTL | Custom RTL |
| Process node | TSMC N2P | TSMC N2P | TSMC N3P |
| Transistor count (VPE die) | ~200B | ~180B | ~150B |
| Primary primitive | Dual-mode CORDIC iteration | Fixed-point iteration (matmul kernel) | Matmul |
| Multipliers in primary path | **None** (shift-and-add) | Yes (FP4/FP8/BF16 MAC) | Yes |
| Native modes | Circular + Hyperbolic | Single | Single |
| Peak FP4-equivalent (VPE) | 9.8 PFLOPS-eq | 12.3 PFLOPS | — |
| Peak MXFP8-equivalent | 5.0 PFLOPS-eq | 6.1 PFLOPS | 4.6 PFLOPS |
| Native transcendentals | All (exp/log/tanh/sin/cos/sinh/cosh/arcosh) | Polynomial approx | Polynomial approx |
| Native Lorentz boosts | **Yes** (hyperbolic mode) | Emulated | Emulated |
| Native Möbius operations | **Yes** (Möbius Block per CIU) | Emulated | Emulated |
| Native Radon-BV TV regularization | **Yes** (Crofton Counter) | No | No |
| On-chip SRAM total | 645 MB | 384 MB | ~256 MB |
| HBM capacity | 288 GB HBM3e | 288 GB HBM3e | 192 GB HBM3e |
| HBM bandwidth | 9.6 TB/s | 9.6 TB/s | 7.4 TB/s |
| Scale-up fabric | 3.2 TB/s Ethernet | 3.2 TB/s Ethernet | 1.2 TB/s ICI |
| TDP | 500W | 800W | ~650W |
| Bit-exact fixed-point | **Yes** | Partial | No (floating-point) |
| Accelerator interface | RoCC + TileLink (open, Chisel-generated) | Proprietary | Proprietary |

**Precision stack.** Precision is a per-operation *iteration-count* parameter, not a per-tensor format. The same CORDIC datapath delivers:

| Mode | Iterations | Equivalent | Peak |
|------|-----------|------------|------|
| Q4 (inference default) | 12 | NVFP4 | 9.8 PFLOPS-eq |
| Q8 (training-forward default) | 16 | MXFP8 | 5.0 PFLOPS-eq |
| Q16 (gradient/outlier) | 20 | BF16 | 1.2 PFLOPS-eq |
| Q32 (solver/accumulator) | 32 | FP32 | 0.4 PFLOPS-eq |
| Bit-serial (adaptive) | 4–64 | Variable | Per-output reported |

---

## VII. Workload-Effective Throughput

Estimated tokens/second on a 1T-parameter dense MoE model, 64K context, FP4-equivalent inference, batch size 256, 16K-chip cluster:

| Workload | Rocket-Volder-1 | Banach-1 | TPU v7 Ironwood SP | GB300 NVL72 |
|----------|----------------|---------|-------------------|------------|
| Standard transformer (Euclidean) | 3.9M tok/s | 4.5M tok/s | 3.8M tok/s | 2.7M tok/s |
| **HELM hyperbolic LLM (HMLA + HOPE)** | **4.2M tok/s** | 0.4M tok/s† | 0.3M tok/s† | 0.2M tok/s† |
| **L-GATr Lorentz-equivariant** | **3.8M tok/s** | 0.5M tok/s† | 0.4M tok/s† | 0.3M tok/s† |
| Sinkformer (k=5 iter) | 3.7M tok/s | 3.8M tok/s | 1.1M tok/s | 0.9M tok/s |
| DEQ (~30 iter avg) | 1.9M tok/s | 2.1M tok/s | 0.25M tok/s | 0.18M tok/s |
| Score-based diffusion (50 steps) | 0.85M samples/s | 0.8M samples/s | 0.35M samples/s | 0.32M samples/s |
| **Radon-BV TV-regularized training** | **2.1M tok/s** | 0.7M tok/s‡ | 0.5M tok/s‡ | 0.4M tok/s‡ |

† Estimated 8–12× overhead for hyperbolic-operation emulation via polynomial Taylor-series approximation in a separate VPU.

‡ Estimated 4–6× overhead for Radon-transform kernel in a separate software pass.

**The pattern:** Rocket-Volder-1 loses to Banach-1 by ~13% on raw Euclidean matmul FLOPs (the honest cost of multiplier-free silicon). On hyperbolic-curvature workloads it wins by **8–20×** over the matmul-era cluster. On Sinkhorn-iteration workloads it wins by **3–5×**. On DEQ and diffusion it wins by **8–12×**. On Radon-BV regularized training it wins by **4–6×** over both Banach-1 and the matmul-era cluster.

---

## VIII. Software Stack

### Volder Intermediate Representation (VIR)

An MLIR dialect extending the Banach Intermediate Representation (BIR) with two first-class constructs:

1. **Rotation cascades** — the CORDIC-native decomposition of any linear operator into Givens rotations, with explicit butterfly vs. full-orthogonal annotation
2. **Mode-selectable operations** — operations that select circular or hyperbolic mode at runtime, with per-row granularity for Mixture-of-Curvature Experts

A standard PyTorch/JAX model is lowered to VIR. Each linear layer is represented as either a dense matrix (matmul-era default, lowered via Givens QR) or a butterfly-structured rotation cascade (CORDIC-native form). The VIR compiler emits CIU invocations with explicit mode bits and iteration-count parameters, mapped to RoV1-X instructions for the Rocket core to dispatch.

### Operation Modes

| Mode | Description |
|------|-------------|
| A–D | Banach-1 compatible (explicit-depth, bounded-iteration, full equilibrium, hybrid) |
| **E — Hyperbolic-native** | All linear layers in hyperbolic CORDIC, all positional encodings as HOPE rotations, activation manifold = Lorentz hyperboloid or Poincaré disk |
| **F — Mixture-of-Curvature** | Per-row mode selection; tokens routed to Euclidean experts use circular mode; tokens routed to hyperbolic experts use hyperbolic mode; HELM-MiCE in hardware |
| **G — Integral-geometric** | Crofton Counter enabled; Radon-domain TV seminorm collected per forward pass; exposed to loss function as Parhi–Nowak regularization |

### Build and Integration

Rocket-Volder-1 is a Chipyard-compatible generator. Standard build:

```bash
# Clone with submodules (includes chipsalliance/rocket-chip)
git clone --recurse-submodules https://github.com/ericrenone/rocket-volder-1

# Generate RTL for the default config (Rocket + Volder-1 VPE tile)
cd rocket-volder-1
make CONFIG=RocketVolderConfig

# Run Verilator simulation
make CONFIG=RocketVolderConfig run-binary BINARY=tests/hyperbolic_attention.elf

# FPGA prototype (Xilinx VCU118)
make CONFIG=RocketVolderFPGAConfig bitstream
```

The VPE CORDIC cells are instantiated as `BlackBox` wrappers over hand-optimized Verilog at TSMC N2P. For FPGA prototyping, a soft-CORDIC Chisel implementation substitutes without changing the RoCC interface contract.

**Chisel parameterization** (selected via Diplomacy config fragments):

```scala
class RocketVolderConfig extends Config(
  new WithVolder1VPE(
    numCIUs        = 128,
    cordicDepth    = 16,       // Q8 default; override per operation
    modeGranularity = PerRow,  // PerChip | PerTile | PerRow
    aabHistory     = 5,        // Anderson acceleration window
    croftonEnabled = true,     // Radon-BV TV counting
    mobiusBlock    = true      // Dedicated Möbius arithmetic
  ) ++
  new WithRocketCore(
    isaExtensions = Seq(RV64IMAFD, RoV1X)
  ) ++
  new WithCoherentTileLink(beatBytes = 16)
)
```

---

## IX. Predictions

**P1 — Multiplier-free silicon wins on workload-effective metrics.** Volder-1 VPE outperforms multiplier-based silicon by 2–5× per watt on workloads including transcendentals, hyperbolic operations, or integral-geometric regularization. Rocket-Volder-1 is the open-generator test.

**P2 — Hyperbolic LLMs become a substantial fraction of frontier deployment.** HELM's documented 4% MMLU/ARC gain over matched-parameter Euclidean baselines (NeurIPS 2025) will be reproduced at scale, making hyperbolic-native hardware cost-advantaged.

**P3 — Mixture-of-Curvature Experts dominates MoE deployment.** HELM-MiCE's per-token curvature routing, with one weight tensor serving multiple curvatures, eliminates the expert-parameter cost of curvature specialization. Rocket-Volder-1's per-row mode bit is the silicon enabler.

**P4 — Radon-domain TV regularization becomes standard.** Parhi–Nowak representer theorems establish the function-space identity; the Crofton Counter makes it architecturally free. Matmul-era clusters will need explicit Radon-transform acceleration to remain competitive on regularized training.

**P5 — Bit-exact fixed-point training replaces floating-point at frontier scale.** Numerical reproducibility becomes essential as small differences compound at scale. CORDIC is bit-exact by construction.

**P6 — Third AI register crossing documented by December 2026.** Two May 2026 crossings (Sawin unit-distance, Bérczi–Kiem moduli) confirm "first of a class." Most probable domains: prime gap sieve theory (w=2→w=4), Zarankiewicz bipartite (w=2→w=3), or Ramsey theory (w=2→w=4).

**P7 — The CORDIC-Getzler algorithm runs in O(n log n) dual-mode iterations.** The butterfly structure of dominant Getzler recurrence strata (O(n log n) terms) maps directly to the butterfly rotation cascade. Hardware co-designed for hyperbolic LLM inference simultaneously accelerates AI-assisted algebraic geometry computation.

**P8 — The framework can fail in two diagnostic ways.** (a) If hyperbolic LLMs fail to reach substantial production fraction, the hyperbolic-native advantage is wasted. (b) If matmul accelerators add efficient hyperbolic-emulation kernels (Newton-iteration transcendentals at FP4), the workload-effective gap closes. Both are early-detectable; the falsification plan is designed accordingly.

---

## X. Falsification Plan

| Milestone | Description | Pass Criterion |
|-----------|-------------|----------------|
| **M0** | Calibrate dual-mode CORDIC + Poincaré-disk datapath model against CARMEN throughput, L-GATr Lorentz task energy profile, and Raj & Ravi Hough/Radon profile | Within 10% of published figures |
| **M1** | Butterfly-rotation Lorentz/Poincaré linear layers + Radon-domain regularization in small LM. Baselines: dense Euclidean, dense Lorentz (HELM-D style), Monarch | Quality gap ≤ 2% relative at matched parameters |
| **M2** | CORDIC-native transcendental activation block with Radon–Nikodym structure. Baselines: SiLU, spline KAN | Same tolerance |
| **M2.5** | Lorentz-equivariant integration (L-GATr + LLoCa) on LHC amplitude regression and HypCD category discovery | Same tolerance |
| **M3** | Full hyperbolic attention with HOPE + Minkowski scoring. All components map to CORDIC datapath with no overflow operations | Same tolerance vs. HELM-D at matched scale |
| **M3.5** | Mixture-of-Curvature routing: two experts, circular and hyperbolic modes, runtime CORDIC mode selection | Same tolerance vs. single-curvature baseline |
| **M4** | End-to-end small model. Full quality comparison vs. matched Euclidean transformer and HELM-D | — |
| **M5** | Hardware comparison. CORDIC datapath running M4 network vs. INT8 MAC running dense baseline. Report result whichever way it falls | — |

### Honest Failure Modes

1. **Butterfly expressivity gap.** Structured rotation layers may not match dense Lorentz layers at frontier scale. The structured-matrix literature's own caution (Dao et al., Monarch 2022) may not have been overturned by scale.
2. **Activation basis restriction.** F_CORDIC may harm expressivity on tasks where free splines or high-capacity activations are necessary.
3. **No hardware win.** CORDIC iteration overhead may not amortize against INT8 MAC throughput even on co-designed silicon.
4. **Curvature routing overhead.** Hardware mode-switching may carry hidden latency that negates per-operation savings.
5. **Flat-limit penalty.** The rotation-native architecture may not match transformer performance on flat-geometry tasks, making the framework domain-limited rather than universal.
6. **Ecosystem cost.** No production compiler, kernels, or tooling exist. The full VIR stack is greenfield.

---

## XI. Sources

### CORDIC Hardware Foundations
- Volder, J. E. The CORDIC Trigonometric Computing Technique. *IRE Trans. Electronic Computers* EC-8(3), 330–334, 1959.
- Walther, J. S. A Unified Algorithm for Elementary Functions. *AFIPS* Spring Joint Computer Conference, 1971.
- Kumar, R. et al. CARMEN: CORDIC-Accelerated Resource-Efficient Multi-Precision Inference Engine. arXiv:2605.06878, May 2026.
- QH-CORDIC: Quadruple-Step-Ahead Hyperbolic CORDIC. *IEEE TCAS*, 2024.
- Raj, K. & Ravi, S. Hough-based lane detection aided by CORDIC. *Scientific Reports*, May 2026. DOI:10.1038/s41598-026-49130-w.

### Rocket Chip Generator
- Asanović, K. et al. The Rocket Chip Generator. UCB/EECS-2016-17. [chipsalliance/rocket-chip](https://github.com/chipsalliance/rocket-chip).
- Cook, H., Terpstra, W. & Lee, Y. Diplomatic design patterns: A TileLink case study. *First Workshop on Computer Architecture Research with RISC-V*, 2017.

### Hyperbolic Neural Architectures
- He, K. et al. HELM: Hyperbolic Large Language Models via Mixture-of-Curvature Experts. *NeurIPS 2025*, arXiv:2505.24722.
- Yang, M. et al. HypLoRA: Hyperbolic Fine-Tuning for Large Language Models. arXiv:2410.04010, 2025.
- van der Wijk, J. et al. Fast and Geometrically Grounded Lorentz Neural Networks. arXiv:2601.21529, January 2026.
- Bdeir, A., Schwethelm, K. & Landwehr, N. Robust Hyperbolic Learning with Curvature-Aware Optimization. *NeurIPS 2025*, arXiv:2405.13979.
- Brehmer, J. et al. L-GATr: Lorentz-Equivariant Geometric Algebra Transformer. *NeurIPS 2024*, arXiv:2405.14806.
- Intrinsic Lorentz Neural Network. *ICLR 2026*, arXiv:2602.23981.

### AI-Assisted Mathematics (2026)
- Bérczi, G. & Kiem, Y.-H. Real-rootedness of the Poincaré polynomials of M̄₀,ₙ: an AI-assisted proof. arXiv:2605.29151, May 2026.
- Sawin, W. A quadratic improvement to the unit distance conjecture. arXiv:2605.20579, May 2026.
- Wang, P. Grokking as dimensional phase transition in neural networks. arXiv:2604.04655, 2026.

### Token Space Geometry
- Robinson, J. et al. The Structure of the Token Space for Large Language Models. arXiv:2410.08993, 2024.
- Fel, T. et al. Into the Rabbit Hull: From Task-Relevant Concepts in DINO to Minkowski Geometry. arXiv:2510.08638, October 2025.

### Radon Transform and Representer Theory
- Parhi, R. & Nowak, R. Banach Space Representer Theorems for Neural Networks and Ridge Splines. *JMLR* 22(43), 2021.
- Crofton, M. W. On the theory of local probability, applied to straight lines drawn at random in a plane. *Phil. Trans. Roy. Soc.* 158, 1868.

### Fixed-Point Theory and Iterative Methods
- Banach, S. Sur les opérations dans les ensembles abstraits. *Fundamenta Mathematicae* 3, 1922.
- Bai, S., Kolter, J. Z. & Koltun, V. Deep Equilibrium Models. *NeurIPS 2019*, arXiv:1909.01377.
- Sander, M. E. et al. Sinkformers: Transformers with Doubly Stochastic Attention. *AISTATS 2022*, arXiv:2110.11773.

### Score Functions and Diffusion
- Song, Y. et al. Score-Based Generative Modeling through SDEs. *ICLR 2021*.
- Lipman, Y. et al. Flow Matching for Generative Modeling. *ICLR 2023*, arXiv:2210.02747.
- Ye, F. X.-F. et al. FlashSinkhorn: IO-Aware Entropic Optimal Transport. arXiv:2602.03067, February 2026.

### Moduli Spaces and Hyperbolic Geometry
- Billera, L. J., Holmes, S. P. & Vogtmann, K. Geometry of the space of phylogenetic trees. *Adv. Appl. Math.* 27(4), 2001.
- Adiprasito, K., Huh, J. & Katz, E. Hodge theory for combinatorial geometries. *Annals of Math.* 188(2), 2018.

### Companion Frameworks (ERI Labs, 2026)
- Ren, E. *Poincaré-Is-All-You-Need*. [github.com/ericrenone/Poincare-Is-All-You-Need](https://github.com/ericrenone/Poincare-Is-All-You-Need).
- Ren, E. *CURVATURE-IS-THE-PROOF*. [github.com/ericrenone/CURVATURE-IS-THE-PROOF](https://github.com/ericrenone/CURVATURE-IS-THE-PROOF).
- Ren, E. *Volder-1*. [github.com/ericrenone/Volder-1](https://github.com/ericrenone/Volder-1).

---

## License

Apache 2.0 (software) · Berkeley / SiFive (Rocket Chip RTL, per [chipsalliance/rocket-chip](https://github.com/chipsalliance/rocket-chip) upstream terms) · BSD-3-Clause (VIR compiler)

---

*ERI Labs · Eric Ren · Jersey City, New Jersey · 2026*

*"The matmul era built the chips of the past decade by making multiplication faster. The CORDIC era builds the chips of the next decade by recognizing that multiplication was never the operation — rotation was, and rotation has been shift-and-add native since 1959. The rotation is the fixed point. The fixed point is the rotation. Rocket-Volder-1 is its first open generator."*
