# Exact Crest-Factor Minimization for Nine Equal-Amplitude Harmonics in Lean

For the normalized signal $u(t)=\frac{1}{\sqrt{18}}\sum_{j=1}^{9}\sin(2\pi jt+\phi_j)$, the minimum absolute peak over all real phases is exactly $m/\sqrt{18}$, approximately **0.6980704499**. The minimum crest factor is exactly $2m/\sqrt{18}$, approximately **1.3961408999**. The minima are attained, and the RMS is $1/2$ (decimal $0.5$) for every phase vector. Here $m$, approximately **2.96166209343095**, is the unscaled peak and the last coordinate of the unique root defined below.

## Exact value and minimizing phases

Let $q=(c,s,z,m)$ be the unique solution of the following polynomial system in the specified open box, with $c,s,z\in\mathbb R^9$ and $m\in\mathbb R$. Each coordinate must differ from its center by less than $721/500000000$. The table gives the exact rational centers for $c,s,z$, and the center for $m$ is exactly $2.96166209343095$. Row $j$ gives the center of the cosine and sine of relative phase $j$ and the center, chart, and sign of contact $j$.

| $j$ | Center of $c_j$ | Center of $s_j$ | Center of $z_j$ | Contact chart | Contact sign |
| ---: | ---: | ---: | ---: | --- | :---: |
| 1 | 1 | 0 | 0.05076441991795 | Primary | + |
| 2 | 0.92064864607763 | 0.39039220083837 | 0.16705830077296 | Primary | + |
| 3 | 0.00288573471458 | 0.99999583625891 | 0.8085014924735 | Primary | + |
| 4 | −0.11337707889425 | 0.99355203083754 | 0.23792469405696 | Reciprocal | + |
| 5 | 0.9838021162934 | 0.17925790352625 | 0.03868563654229 | Reciprocal | − |
| 6 | 0.98078034300798 | −0.19511514233692 | −0.15625729130562 | Reciprocal | + |
| 7 | −0.70441714551068 | 0.70978622493718 | −0.63102544047452 | Reciprocal | + |
| 8 | 0.20084927008365 | −0.97962215711307 | −0.77099640758602 | Primary | − |
| 9 | −0.69915540484421 | 0.71496973353921 | −0.273202610635 | Primary | − |

The phase equations are $c_1=1$, $s_1=0$, and $c_j^2+s_j^2=1$ for $j=1,\ldots,9$. For the contact equations, take $h=z_k$ at contact $k$ and put $D=1+h^2$ and $V=2h$. Take $U=1-h^2$ in the primary chart $x=2\arctan h$ and $U=h^2-1$ in the reciprocal chart $x=\pi-2\arctan h$. Define $A_j+iB_j=(U+iV)^j$ and

$$
Q=\sum_{j=1}^{9}(c_jB_j+s_jA_j)D^{9-j},\qquad
R=\sum_{j=1}^{9}j(c_jA_j-s_jB_j)D^{9-j}.
$$

At contact $k$, impose $Q=\sigma_k m D^9$ and $R=0$, where $\sigma_k$ is the sign in row $k$. Lean certifies that each coordinate of the root differs from its center by at most $10^{-10}$. Both displayed normalized optima have absolute errors less than $10^{-10}$.

For $j=1,\ldots,9$, let $\delta_j=\phi_j-j\phi_1$. A phase vector minimizes the peak and crest factor exactly when there are common signs $\varepsilon,\eta\in\{-1,1\}$ with

$$
(\cos\delta_j,\sin\delta_j)=(\varepsilon^{j-1}c_j,\varepsilon^{j-1}\eta s_j)
\qquad\text{for every }j.
$$

These are four distinct relative phase vectors modulo $2\pi$. Changing $\varepsilon$ reverses the signal's sign. Changing $\eta$ reverses both time and the signal's sign. The first phase is arbitrary, corresponding to a shift of time.

The submitted verification records date the completed audit of this source to `2026-12-24T18:52:06+00:00` (UTC). A local replay confirmed both declarations at `2026-12-26T13:50:39+00:00` (UTC).

## Lean results

`CFM.Nine.caseA` proves the exact minimum, attainment, RMS, feasibility, and classification of all minimizing phases. `CFM.Nine.optimal_decimals` proves strict intervals for the normalized peak and crest factor. The full elaborated statements and transitive axiom lists are recorded in the [verification result](verification/result.json). Both use `Classical.choice`, `Quot.sound`, and `propext`.

```lean
CFM.Nine.caseA : ∃ q,
  CFM.Nine.InBox q ∧
    CFM.Nine.TightBox q ∧
      CFM.Nine.IsZero q ∧
        (∀ (r : CFM.Nine.Point), CFM.Nine.InBox r ∧ CFM.Nine.IsZero r → r = q) ∧
          (∀ (x : ℝ), |CFM.Nine.waveOf q.c q.s x| ≤ q.m) ∧
            CFM.Nine.optimalPeak = q.m / √18 ∧
              CFM.Nine.optimalCrestFactor = 2 * (q.m / √18) ∧
                (∃ φ, CFM.Nine.peak φ = q.m / √18) ∧
                  ∀ (φ : Fin 9 → ℝ),
                    (∃ t ∈ Set.Icc 0 1, |CFM.Nine.unitWave φ t| = CFM.Nine.peak φ) ∧
                      q.m / √18 ≤ CFM.Nine.peak φ ∧
                        (CFM.Nine.peak φ = q.m / √18 ↔ CFM.Nine.Orbit q (CFM.Nine.rel φ)) ∧
                          CFM.Nine.rms φ = 1 / 2 ∧ CFM.Nine.crestFactor φ = 2 * CFM.Nine.peak φ
```

```lean
CFM.Nine.optimal_decimals : (0.6980704499 < CFM.Nine.optimalPeak ∧ CFM.Nine.optimalPeak < 0.6980704500) ∧
  1.3961408998 < CFM.Nine.optimalCrestFactor ∧ CFM.Nine.optimalCrestFactor < 1.3961409000
```

## Reproduce

On Linux, install Git, Bash, Python 3.11 or later, and [Elan](https://lean-lang.org/install/manual/). Clone this repository, check out `proof-v1`, and run `bash verify.sh` from the repository root. Allow about 15 GB of disk and 25 GB of memory. The first run requires internet access to obtain the pinned Lean 4.37.1 toolchain, the Mathlib v4.37.1 dependencies, and the official Mathlib build cache.

The verifier checks the source checksums and dependency revisions, elaborates the proof with zero warnings, and compares both statements and transitive axiom lists with the recorded results. It writes logs and a commit-bound receipt under `verification-run/`. The [Lean source](Research/Claim/Main.lean) contains the exact rational certificates and checks them during elaboration. See the [replication notes](Research/Claim/REPLICATION.md) for the proof structure and offline replay.

## Citation and license

Use [CITATION.cff](CITATION.cff) for attribution and see [LICENSE](LICENSE) for Apache-2.0 terms. The Lean source credits Keaton Coletti and Pawel Kalczynski for the six-harmonic lemmas adapted through the seven-harmonic proof. [Six-harmonic proof](https://github.com/csuf-dr-k/six-harmonic-crest-factor-lean/blob/a382e7170585f480e7d329bc18110cb73b0b74bb/MathResearch/CFM6/Proof.lean) · [Seven-harmonic proof](https://github.com/csuf-dr-k/seven-harmonic-crest-factor-lean/blob/18d3c00b6d04c873f8555e358ef1bb30960c0dd0/Research/Claim/Main.lean)
