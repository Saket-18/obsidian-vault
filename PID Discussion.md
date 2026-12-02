
## Older PID method

- For each event, calculated $\chi^{2} = \Delta \mathrm{TOF}_{track1}^{2} + \Delta \mathrm{TOF}_{track2}^{2}$, where $\Delta \mathrm{TOF} = \mathrm{TOF}_{measured}-\mathrm{TOF}_{expected}$

- Then the least $\chi^{2}$ value is chosen to assign the PID hypothesis. 


## New PID method

- For each event $\chi^{2} = (\Delta \mathrm{TOF}_{track1}-\mathrm{mean}(\Delta \mathrm{TOF}))^{2} + (\Delta \mathrm{TOF}_{track1}-\mathrm{mean}(\Delta \mathrm{TOF}))^{2}$

- Then the least $\chi^{2}$ value is chosen to assign the PID hypothesis.

<div style="page-break-after: always;"></div>
## Comparision 

- Before PID all positive 2 tracks ($\chi^{2}$  vs $\mathrm{mean}\ \Delta TOF$)
![[Pasted image 20260926205046.png|350]]![[Pasted image 20260926205230.png|350]]![[Pasted image 20260926205324.png|350]]![[Pasted image 20260926205402.png|350]] 

<div style="page-break-after: always;"></div>

- After PID  ($\chi^{2}$  vs $\mathrm{mean}\ \Delta TOF$)
![[Pasted image 20260926210914.png|350]]![[Pasted image 20260926211124.png|350]]![[Pasted image 20260926211249.png|350]]![[Pasted image 20260926211425.png|350]]



<div style="page-break-after: always;"></div>

- This plot is the least $\chi^{2}$ vs the mean $\Delta$TOF for that hypothesis.

![[Pasted image 20260926211824.png]]


<div style="page-break-after: always;"></div>

- Missing Mass Squared Comparision

|            $MM^{2}_{pp}$             |         $MM^{2}_{p\pi^{+}}$          |
| :----------------------------------: | :----------------------------------: |
| ![[Pasted image 20260926214450.png]] | ![[Pasted image 20260926213929.png]] |
|                                      |                                      |

### Detector-dependent timing resolutions

The effective single-track timing resolutions are estimated from the fitted core widths of the corresponding same-detector pair-RMS distributions:

$$
\sigma_{\mathrm{RPC}} = \sqrt{2}\,\sigma_{\mathrm{core,RR}},
\qquad
\sigma_{\mathrm{TOF}} = \sqrt{2}\,\sigma_{\mathrm{core,TT}}.
$$

This conversion assumes independent timing errors with equal single-track resolution within each same-detector pair, and a pair RMS defined as
$|\Delta t_1-\Delta t_2|/2$, with the core width obtained from its mirrored distribution.

### Timing-pair classification

Each track is classified using its associated timing detector:

- **RPC:** `isRpcClstUsed()`.
- **TOF:** `isTofHitUsed()` or `isTofClstUsed()`.

The single-track resolutions are assigned according to the timing pair:

| Timing pair | Pair index | $\sigma_1$ | $\sigma_2$ |
|---|---:|---|---|
| RPC–RPC | 0 | $\sigma_{\mathrm{RPC}}$ | $\sigma_{\mathrm{RPC}}$ |
| RPC–TOF | 1 | $\sigma_{\mathrm{RPC}}$ | $\sigma_{\mathrm{TOF}}$ |
| TOF–RPC | 1 | $\sigma_{\mathrm{TOF}}$ | $\sigma_{\mathrm{RPC}}$ |
| TOF–TOF | 2 | $\sigma_{\mathrm{TOF}}$ | $\sigma_{\mathrm{TOF}}$ |

Events without a recognised timing pair are skipped. This classification assumes an unambiguous detector assignment for each track.

### Inverse-variance weights

For each track, the weight is the inverse square of its assigned timing resolution:

$$
w_1 = \frac{1}{\sigma_1^2},
\qquad
w_2 = \frac{1}{\sigma_2^2}.
$$

A track with a smaller timing uncertainty therefore receives a larger weight.

### Weighted mean and residuals

For each PID hypothesis, let $\Delta t_1$ and $\Delta t_2$ denote `h.dT1` and `h.dT2`, corresponding to `posCands[0]` and `posCands[1]`, respectively. Hypotheses with non-finite timing differences are skipped.

The weighted two-track mean is

$$
\overline{\Delta t}_w =
\frac{w_1\Delta t_1+w_2\Delta t_2}{w_1+w_2}.
$$

The residuals relative to this mean are

$$
r_1 = \Delta t_1-\overline{\Delta t}_w,
\qquad
r_2 = \Delta t_2-\overline{\Delta t}_w.
$$

### Weighted RMS score

The timing score for each hypothesis is

$$
\boxed{
\mathrm{RMS}_w =
\sqrt{
\frac{w_1r_1^2+w_2r_2^2}{w_1+w_2}
}
}.
$$

Equivalently, for two tracks,

$$
\mathrm{RMS}_w =
\frac{\sqrt{w_1w_2}}{w_1+w_2}
|\Delta t_1-\Delta t_2|
=
\frac{\sigma_1\sigma_2}{\sigma_1^2+\sigma_2^2}
|\Delta t_1-\Delta t_2|.
$$

For equal timing resolutions, this reduces to the original unweighted two-track RMS:

$$
\mathrm{RMS}_w = \frac{|\Delta t_1-\Delta t_2|}{2}.
$$

The weighted RMS has units of **ns** when the timing differences and resolutions are expressed in ns. It is not a dimensionless chi-square score.

![[Pasted image 20261102150126.png]]

<span style="color: red;">RMS Method</span>

<span style="background-color: white; color: black;">
Weighted RMS
</span>

<span style="color: magenta;">Old PID Method</span>







