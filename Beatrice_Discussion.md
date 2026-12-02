![[Pasted image 20261118094711.png]]


## Background weights are calculated estimating contributions under the signal peak.

The background-weighted centroid in window \(W=L,S,U\) is

$$
\mu_W =
\frac{\displaystyle\int_{x_{\min,W}}^{x_{\max,W}} x\,b(x)\,dx}
{\displaystyle\int_{x_{\min,W}}^{x_{\max,W}} b(x)\,dx}.
$$

The lower and upper sideband mixing fractions are

$$
q_L = \frac{\mu_U-\mu_S}{\mu_U-\mu_L},
\qquad
q_U = \frac{\mu_S-\mu_L}{\mu_U-\mu_L},
\qquad
q_L+q_U=1.
$$

For an estimated background yield \(B_S\) in the signal window,
the positive per-event sideband weights are

$$
w_L = \frac{B_S q_L}{N_L},
\qquad
w_U = \frac{B_S q_U}{N_U}.
$$

Their weighted event counts satisfy

$$
w_LN_L+w_UN_U=B_S.
$$



![[Pasted image 20261118095012.png|700]]


## Currently testing systematic uncertainty by using a bin by bin method.


# JuBo mass–angular implementation


![[Pasted image 20261118121914.png]]

![[Pasted image 20261118103343.png]]

![[Pasted image 20261118103422.png]]


![[Pasted image 20261118121757.png]]


![[Pasted image 20261118101632.png]]

##  Current implementation

For a component α, the intended factorization is

$$
A_\alpha(m,\Omega)=c_\alpha F_\alpha(m)D^{J_\alpha *}_{M_\alpha\lambda_\alpha}(\phi_H,\theta_H,0).
$$

## Toy Model in $4\pi$ acceptance

## Used the fitted invariant mass spectra for the P33 and P31 wave

![[Pasted image 20261118102540.png]]

## Current Limitation is the angular part is implemented in $J,M \lambda$ so it cannot distinguish between waves having different L value (Eg. S11 and P11).

![[Pasted image 20261118102745.png]]