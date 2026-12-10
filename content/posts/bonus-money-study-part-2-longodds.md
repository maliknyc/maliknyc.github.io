+++
title = 'Bonus Money Part 2: Long-Odds Hedging'
date = '2025-05-15'
math = true
+++

A common way to convert bonus money into real cash is to place the bonus bet on one side of a two-outcome event and simultaneously place a real-money hedge on the opposite side. When both wagers are accepted and settle normally without pushes or voids, the conversion can be made independent of the outcome of the event.

Consider a two-outcome event with mutually exclusive and collectively exhaustive outcomes \(E_A\) and \(E_B\). Suppose a bettor places the total available bonus balance \(B>0\) on outcome \(E_A\) at decimal odds \(D_A>1\), and places a cash hedge of size \(H>0\) on outcome \(E_B\) at decimal odds \(D_B>1\).

Under the payout convention established in Part 1, if the bonus bet on \(E_A\) wins, it returns only the profit component \(B(D_A-1)\), while the cash hedge \(H\) is lost. Thus the net cash conversion if \(E_A\) occurs is

$$
Y_A(H)=B(D_A-1)-H.
$$

If instead \(E_B\) occurs, the bonus bet loses, but the cash hedge wins and generates net profit \(H(D_B-1)\). Thus the net cash conversion if \(E_B\) occurs is

$$
Y_B(H)=H(D_B-1).
$$

The bettor's objective is to choose \(H\) so as to maximize the guaranteed amount of cash extracted from the bonus, that is, to maximize

$$
\min\{Y_A(H),Y_B(H)\}.
$$

## The Risk-Free Hedge

Because \(Y_A(H)\) is strictly decreasing in \(H\) and \(Y_B(H)\) is strictly increasing in \(H\), the guaranteed conversion is maximized when the two outcomes yield the same cash amount. Thus the optimal hedge solves

$$
\begin{aligned}
    B(D_A-1)-H&=H(D_B-1),\\
    B(D_A-1)&=HD_B.
\end{aligned}
$$

Solving for \(H\), we obtain the unique risk-free hedge stake

$$
H^*=\frac{B(D_A-1)}{D_B}.
\tag{1}
$$

Substituting \(H^*\) into either outcome gives the guaranteed cash conversion

$$
\begin{aligned}
    Y^*
    &=B(D_A-1)-H^*\\
    &=B(D_A-1)-\frac{B(D_A-1)}{D_B}\\
    &=B(D_A-1)\left(1-\frac{1}{D_B}\right).
\end{aligned}
$$

Dividing by \(B\), the corresponding conversion rate is

$$
C^*=\frac{Y^*}{B}=(D_A-1)\left(1-\frac{1}{D_B}\right).
\tag{2}
$$

This is the standard formula for single-event bonus-bet conversion. It shows that the conversion rate depends only on the two quoted prices: the odds on the bonus side and the odds on the hedge side.

Recall that if the two prices are fair for a binary event, then \(1/D_A+1/D_B=1\). In that case, \(1-1/D_B=1/D_A\), allowing us to simplify equation (2) to

$$
\begin{aligned}
    C^*
    &=(D_A-1)\frac{1}{D_A}\\
    &=\frac{D_A-1}{D_A}.
\end{aligned}
$$

This is exactly the expected conversion rate of an unhedged bonus bet placed at fair odds, as derived in Part 1. Thus, in a fair two-outcome market, single-event hedging transforms the expected cash conversion of the bonus bet into a certainty. In particular, under fair pricing, longer odds always improve the guaranteed conversion rate, since \(1-1/D_A\) is increasing in \(D_A\), with

$$
\lim_{D_A\to\infty}\frac{D_A-1}{D_A}=1.
$$

So in the zero-vigorish benchmark, the guaranteed conversion rate can approach \(100\%\) as the bonus-side odds become arbitrarily long.

## The Effect of the Sportsbook Vigorish

In real sportsbook markets, the two-way odds are usually not fair. Let \(q_A=1/D_A\) and \(q_B=1/D_B\) denote the implied probabilities, and define the two-way overround by \(h=q_A+q_B-1\). A positive overround corresponds to \(h>0\). As established in Part 1, we distinguish the overround \(h\) from the vigorish \(m\), which we define as the expected loss per dollar wagered on an ordinary cash bet.

Rearranging the definition of the overround gives \(1-q_B=q_A-h\). We can then rewrite equation (2) as

$$
\begin{aligned}
    C^*
    &=(D_A-1)\left(1-\frac{1}{D_B}\right)\\
    &=\left(\frac{1-q_A}{q_A}\right)(1-q_B)\\
    &=\left(\frac{1-q_A}{q_A}\right)(q_A-h).
\end{aligned}
$$

A useful decomposition is obtained by substituting \(q_A=1/D_A\):

$$
\begin{aligned}
    C^*
    &=(D_A-1)\left(\frac{1}{D_A}-h\right)\\
    &=\frac{D_A-1}{D_A}-h(D_A-1).
\end{aligned}
$$

The first term, \((D_A-1)/D_A\), can be treated as the fair-odds benchmark, while the second term, \(h(D_A-1)\), is the reduction in conversion caused by the overround. It follows immediately that, for fixed \(D_A\), a higher overround lowers the conversion rate, and that this penalty is larger for longer bonus-side odds.

If the sportsbook imposes the same expected loss rate \(m\) on wagers on either outcome, the relationship between the overround and the vigorish is particularly simple. Let \(p_A\) and \(p_B=1-p_A\) denote the true probabilities of the two outcomes. Under the constant-vigorish assumption, \(p_A D_A=p_B D_B=1-m\). Consequently,

$$
\begin{aligned}
    h
    &=\frac{1}{D_A}+\frac{1}{D_B}-1\\
    &=\frac{p_A+p_B}{1-m}-1\\
    &=\frac{1}{1-m}-1\\
    &=\frac{m}{1-m}.
\end{aligned}
$$

Thus, under this assumption, \(m=h/(1+h)\). Holding the overround fixed is equivalent to holding the common vigorish fixed, although their numerical values differ. The analysis below holds the overround fixed and does not otherwise require the two outcomes to have the same expected loss rate.

## Deriving the Optimal Bonus-Side Odds

A natural question that follows is whether, under a fixed overround, the bettor should simply place the bonus bet on the longest odds available. The answer is no. If \(h\) is held fixed at a positive value, there is an interior optimum. Let \(C(q_A;h)\) denote the guaranteed conversion rate obtained using the optimal hedge stake from equation (1) for a bonus-side implied probability of \(q_A\) and an overround of \(h\). We want to maximize

$$
C(q_A;h)=\left(\frac{1-q_A}{q_A}\right)(q_A-h).
\tag{3}
$$

Since both decimal odds must be greater than one, we have \(0<h<1\) and \(h<q_A<1\). Holding \(h\) constant, we can expand equation (3) and differentiate with respect to \(q_A\):

$$
\begin{aligned}
    C(q_A;h)
    &=1+h-q_A-\frac{h}{q_A},\\
    \frac{\partial C(q_A;h)}{\partial q_A}
    &=-1+\frac{h}{q_A^2}.
\end{aligned}
$$

Setting the derivative equal to zero gives

$$
\begin{aligned}
    -1+\frac{h}{q_A^2}&=0,\\
    q_A^2&=h,\\
    q_A^*&=\sqrt{h}.
\end{aligned}
$$

Since \(0<h<1\), we have \(h<\sqrt{h}<1\), so the stationary point lies within the feasible interval. Moreover,

$$
\frac{\partial^2 C(q_A;h)}{\partial q_A^2}
    =-\frac{2h}{q_A^3}<0,
$$

so this is the unique global maximizer. Therefore, under a fixed two-way overround \(h\), the optimal implied probability on the bonus side is \(q_A^*=\sqrt{h}\), or equivalently,

$$
D_A^*=\frac{1}{\sqrt{h}}.
\tag{4}
$$

Substituting \(q_A^*=\sqrt{h}\) into the conversion formula gives

$$
\begin{aligned}
    C(\sqrt{h};h)
    &=1+h-\sqrt{h}-\frac{h}{\sqrt{h}}\\
    &=1-2\sqrt{h}+h\\
    &=(1-\sqrt{h})^2.
\end{aligned}
$$

Thus, denoting the maximum guaranteed conversion rate at a fixed overround by \(C_{\max}(h)\),

$$
C_{\max}(h)=(1-\sqrt{h})^2.
\tag{5}
$$

Under the constant-vigorish assumption, this can equivalently be written as \(\left(1-\sqrt{m/(1-m)}\right)^2\).

This result formalizes an important practical point. Very short odds waste bonus value because the stake-not-returned structure is unfavorable there. But extremely long odds make the required hedge too expensive when factoring in the overround. At typical sportsbook margins, the optimal single-event hedge lies at moderately long plus-money odds.

## Example Using the Overround at Symmetric -110 Odds

Consider a symmetric \(-110/-110\) market as a benchmark for the overround. In decimal form,

$$
D_A=D_B=1+\frac{100}{110}=\frac{21}{11}.
$$

The corresponding overround is

$$
\begin{aligned}
    h
    &=\frac{11}{21}+\frac{11}{21}-1\\
    &=\frac{1}{21}\\
    &\approx 4.76\%.
\end{aligned}
$$

For a symmetrically priced event with a win probability of \(1/2\) on either side, the corresponding vigorish is \(m=1-D_A/2=1/22\approx 4.55\%\).

Holding this overround fixed while allowing the odds on each side to vary, the optimal implied probability and decimal odds on the bonus side are

$$
\begin{aligned}
    q_A^*
    &=\sqrt{\frac{1}{21}}\approx 0.2182,\\
    D_A^*
    &=\sqrt{21}\approx 4.5826.
\end{aligned}
$$

This corresponds to approximately \(+358\) in American odds. Using equation (5), the associated maximum guaranteed conversion rate is

$$
\begin{aligned}
    C_{\max}(1/21)
    &=\left(1-\sqrt{\frac{1}{21}}\right)^2\\
    &\approx 61.12\%.
\end{aligned}
$$

So under a standard sportsbook-style two-way overround of approximately \(4.76\%\), equivalent to a common vigorish of approximately \(4.55\%\), the best possible single-event hedge converts about \(61.12\%\) of the bonus face value into cash, assuming the required odds are available. Note that the symmetric \(-110/-110\) market is used only to establish the overround; it is not itself the optimal market for this method.

## Capital Requirement

One final point is worth noting. Better conversion at longer bonus-side odds generally requires more real money to complete the hedge. Recall from equation (1) that \(H^*=B(D_A-1)/D_B\). The hedge stake can become quite large when \(D_A\) is large and \(D_B\) is correspondingly short. Thus, even when longer odds improve the conversion rate, they may be less practical for bettors with limited available cash.
