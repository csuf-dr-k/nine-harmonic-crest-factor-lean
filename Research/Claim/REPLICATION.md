# Nine-harmonic verification and replication

For the sum of the first nine equal-amplitude sine harmonics divided by $\sqrt{18}$, the minimum absolute peak is $m/\sqrt{18}$, approximately **0.6980704499**, and the minimum crest factor is $2m/\sqrt{18}$, approximately **1.3961408999**. The unscaled peak $m$, approximately **2.96166209343095**, is the last coordinate of the unique real root of the contact system in the explicit open rational box in the [README](../../README.md). The minima are attained at the four minimizing relative phase vectors described there.

## What Lean checks

- The signal is periodic with period one. Its absolute peak on $[0,1]$ is attained and its RMS is $1/2$ (decimal $0.5$) for every real phase vector.
- `CFM.Nine.caseA` proves existence and uniqueness of the zero in the open box, membership in the tighter rational box, and feasibility of the candidate at all times. It identifies the optimum over all phases and characterizes all equality cases via the two signs in `Orbit`.
- `CFM.Nine.optimal_decimals` proves the strict intervals $(0.6980704499,0.6980704500)$ for the normalized peak and $(1.3961408998,1.3961409000)$ for the crest factor. The tight box in `caseA` certifies the approximation of $m$.

The proof checks a rational phase cover to bound the peak outside the local region. A contraction in angle coordinates supplies a unique nearby contact point. Bounds near the contacts and across a partition of time prove feasibility. Weighted contact inequalities give local optimality and the equality condition. The polynomial chart changes and the two symmetries transfer these conclusions to the original phases. Lean checks the embedded cover and rational tables using kernel reduction.

## Replay

Run `bash verify.sh` from the repository root. For a machine with a populated pinned dependency directory and Mathlib cache, `bash verify.sh --offline` uses those installed dependencies. The verifier checks all dependency revisions in `lake-manifest.json` and compares the two elaborated statements and transitive axiom lists to `verification/result.json`. Each declaration must use exactly `Classical.choice`, `Quot.sound`, and `propext`.

The complete proof and all embedded certificates are in [Main.lean](Main.lean). The submitted source is preserved byte for byte with SHA-256 `2637c8c8a14d8c7ad524517d091bef0f18a47cef818d15178f809f318064862a`. The proof replay starts from these embedded certificates and requires no numerical search or certificate generators.
