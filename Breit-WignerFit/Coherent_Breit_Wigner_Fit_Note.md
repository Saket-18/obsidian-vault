## Coherent two–Breit–Wigner fit

The pπ⁺ mass spectrum, selected with M²(nπ⁺) > 3.2 GeV²/c⁴, is fitted using

$$
I(M)=\left|A_1(M)+r e^{i\phi}A_2(M)\right|^2,
$$

where

$$
A_i(M)=\sqrt{\frac{2}{\pi}}\,
\frac{M\sqrt{\Gamma_i(M)}}
{M^2-M_{R,i}^2-iM\Gamma_i(M)},
$$

$$
\Gamma_i(M)=\Gamma_{R,i}\frac{M_{R,i}}{M}
\left(\frac{q(M)}{q_{R,i}}\right)^3
\frac{\delta_i^2+q_{R,i}^2}{\delta_i^2+q(M)^2},
$$

$$
q(M)=\frac{\sqrt{[M^2-(m_p+m_\pi)^2][M^2-(m_p-m_\pi)^2]}}{2M},
\qquad q_{R,i}=q(M_{R,i}).
$$

Both components use L = 1. 

<div style="page-break-before: always;"></div>
## Fit results

## Below fit shows the coherent sum of Breit Wigner

![[Pasted image 20261016094345.png]]

<div style="page-break-before: always;"></div>
## Below fit shows two Breit Wigner separately

![[Pasted image 20261016124926.png]]
# PID Related 

## Older PID method

For each two-track PID hypothesis h, the timing residuals were defined as

$$
\Delta t_{i,h}
= t_{i,\mathrm{measured}}-t_{i,\mathrm{expected},h},
\qquad i=1,2.
$$

The hypothesis score was calculated without subtracting the two-track mean:

$$
S_h=(\Delta t_{1,h})^2+(\Delta t_{2,h})^2.
$$

The hypothesis with the smallest score was selected:

$$
h_{\mathrm{best}}=\operatorname*{arg\,min}_h S_h.
$$
## New PID: best versus second-best RMS

For each two-track PID hypothesis h, the timing residuals are

$$
\Delta t_{i,h}=t_{i,\mathrm{measured}}-t_{i,\mathrm{expected},h},
\qquad i=1,2.
$$

The hypothesis-specific mean is subtracted before calculating the RMS:

$$
\overline{\Delta t}_h
=\frac{\Delta t_{1,h}+\Delta t_{2,h}}{2},
$$

$$
R_h=
\sqrt{\frac{
(\Delta t_{1,h}-\overline{\Delta t}_h)^2+
(\Delta t_{2,h}-\overline{\Delta t}_h)^2}{2}}
=\frac{|\Delta t_{1,h}-\Delta t_{2,h}|}{2}.
$$

The hypothesis with the smallest RMS defines `bestRMS`; the next smallest defines `secondBestRMS`. The tested assignments are (p,p), (p,π⁺), (π⁺,p), and (π⁺,π⁺).

### Detector-pair comparison

The `secondBestRMS` versus `bestRMS` distributions are examined separately for:

| Track timing detectors | Category |
|---|---|
| Both tracks measured by RPC | RPC–RPC |
| One track measured by RPC, the other by TOF | RPC–TOF |
| Both tracks measured by TOF | TOF–TOF |

![[Pasted image 20261016112811.png]]


![[Pasted image 20261016112824.png]]


![[Pasted image 20261016112834.png]]


## Cut Comparision
## Below is the $p\pi^{+}$ missing mass squared cut comparision

![[Pasted image 20261016115906.png]]


## Below is pp missing mass squared after the elastic cut

![[Pasted image 20261016120422.png]]

## Below is the pp missing mass squared for the elastic events

![[Pasted image 20261016120459.png]]