+++
title = 'Bonus Money Part 4: Parlay Hedging'
date = '2025-05-20'
math = true
+++

The idea of parlay hedging emerged from a conversation with a close friend with whom I used to figure out ways to hedge our sportsbook promotions with, among other things betting. While discussing the property of bonus money where its expected value increases with longer odds under fair pricing. He conjectured that this might make parlays particularly effective for hedging bonus money, a suggestion I initially dismissed, as I figured that the compounding vigorish would outweigh the benefit. Luckily, I took a second look at it, discovered he was right, and we fleshed out the process together. I do not know how widely known or practiced this approach is, but was our absolute favorite method of converting bonus money into cash. At standard symmetric -110 odds, it achieves a guaranteed conversion rate of 76.77%, all without committing any additional cash. Under more favorable pricing, the conversion rate could theoretically approach 100%. This post will explore the construction and mechanics of this method.

## Constructing the Parlay Hedge


Let \(B\) denote the total available bonus balance, \(n\) the number of legs in each parlay, and \(D\) the decimal odds offered on either outcome of every individual leg. We assume that bonus money is divisible, that parlay odds are obtained by multiplying the decimal odds of the individual legs, and that all bets are accepted and settle normally without pushes or voids.

Each of the \(n\) events has two mutually exclusive and collectively exhaustive outcomes. There are therefore \(2^n\) possible combinations of outcomes across the \(n\) events. We construct a separate \(n\)-leg parlay corresponding to each combination and allocate \(B/2^n\) in bonus money to each parlay. Since exactly one combination of outcomes will occur, exactly one of the \(2^n\) parlays will win. Each parlay has decimal odds \(D^n\), so regardless of which combination occurs, the winning parlay returns

$$
\frac{B}{2^n}(D^n-1)
$$

in cash. Allocating the bonus money equally ensures that every possible outcome produces the same payout. Since all parlays have identical odds, any unequal allocation would reduce the minimum possible payout. The guaranteed cash payout as a proportion of the original bonus balance is therefore

$$
C(n;m)=\frac{D^n-1}{2^n},
\tag{1}
$$

where \(C(n;m)\) denotes the conversion rate for \(n\) legs at a vigorish of \(m\) per leg, as defined below.

Suppose the sportsbook imposes an expected loss rate of \(m\) on each individual wager. For symmetrically priced events with a win probability of \(1/2\), the expected gross payout of an ordinary unit cash bet is \(D/2\). Consequently,

$$
\begin{aligned}
    \frac{D}{2} &= 1-m,\\
    D &= 2(1-m).
\end{aligned}
$$

Substituting this into equation (1),

$$
\begin{aligned}
    C(n;m)
    &= \frac{[2(1-m)]^n-1}{2^n}\\
    &= \frac{2^n(1-m)^n-1}{2^n}\\
    &= (1-m)^n-\frac{1}{2^n}.
\end{aligned}
$$

Thus,

$$
C(n;m)=(1-m)^n-2^{-n}.
\tag{2}
$$

There are two components to this expression. The first term, \((1-m)^n\), represents the proportion of the original balance that would be returned if the winning stake were included in the payout. Each additional leg compounds the vigorish, multiplying this term by \(1-m\). The second term, \(2^{-n}\), represents the proportion of the original bonus balance allocated to the winning parlay, which is not returned because the wager is funded with bonus money. Each additional leg doubles the number of possible combinations and therefore halves this term. Increasing the number of legs consequently has two opposing effects: it reduces the proportion of bonus money withheld as the winning stake, but it also increases the cumulative cost of the vigorish. The optimal number of legs balances these two effects.

## Deriving the Optimal Number of Legs

We want to solve

$$
\max_{n\in\mathbb{Z}_{>0}} C(n;m).
$$

Although \(n\) must be a positive integer, equation (2) is well-defined for \(n\in \mathbb{R}\). We can therefore temporarily relax the integer constraint, find the continuous maximizer, and use it to identify the optimal integer solution.

For \(0<m<1/2\), we have \(1<D<2\). Rewriting equation (1),

$$
\begin{aligned}
    C(n;m)
    &= \frac{D^n-1}{2^n}\\
    &= \left(\frac{D}{2}\right)^n-2^{-n}.
\end{aligned}
$$

Holding \(D\), and therefore \(m\), constant, differentiate with respect to \(n\):

$$
\frac{\partial C(n;m)}{\partial n}
    =
    \left(\frac{D}{2}\right)^n
    \ln\left(\frac{D}{2}\right)
    +2^{-n}\ln 2.
$$

Setting the derivative equal to zero gives

$$
\begin{aligned}
    \left(\frac{D}{2}\right)^n
    \ln\left(\frac{D}{2}\right)
    +2^{-n}\ln 2
    &=0,\\
    2^{-n}\ln 2
    &=-\left(\frac{D}{2}\right)^n
    \ln\left(\frac{D}{2}\right),\\
    2^{-n}\ln 2
    &=\left(\frac{D}{2}\right)^n
    \ln\left(\frac{2}{D}\right),\\
    \frac{\ln 2}{2^n}
    &=\frac{D^n}{2^n}
    \ln\left(\frac{2}{D}\right),\\
    \ln 2
    &=D^n\ln\left(\frac{2}{D}\right),\\
    D^n
    &=\frac{\ln 2}{\ln(2/D)},\\
    n\ln D
    &=\ln\left(\frac{\ln 2}{\ln(2/D)}\right).
\end{aligned}
$$

Denoting the continuous maximizer by \(n_c^*\), we obtain

$$
n_c^*
    =\frac{\ln\left(\dfrac{\ln 2}{\ln(2/D)}\right)}
    {\ln D}.
\tag{3}
$$

Equivalently, substituting \(D=2(1-m)\),

$$
\begin{aligned}
    n_c^*
    &=\frac{
    \ln\left(\dfrac{\ln 2}{\ln(1/(1-m))}\right)}
    {\ln[2(1-m)]}\\
    &=\frac{
    \ln\left(\dfrac{\ln 2}{-\ln(1-m)}\right)}
    {\ln[2(1-m)]}.
\end{aligned}
$$

Hence,

$$
n_c^*
    =\frac{
    \ln\left(\dfrac{\ln 2}{-\ln(1-m)}\right)}
    {\ln[2(1-m)]}.
\tag{4}
$$

We still have to establish that this stationary point is a global maximum. Factoring the derivative,

$$
\begin{aligned}
    \frac{\partial C(n;m)}{\partial n}
    &=
    -\frac{D^n}{2^n}\ln\left(\frac{2}{D}\right)
    +\frac{\ln 2}{2^n}\\
    &=
    2^{-n}
    \left[
        \ln 2-D^n\ln\left(\frac{2}{D}\right)
    \right].
\end{aligned}
$$

Since \(1<D<2\), we have \(\ln(2/D)>0\) and \(D^n\) is strictly increasing in \(n\). The expression inside the brackets is therefore strictly decreasing in \(n\), and equals zero precisely at \(n_c^*\). Since \(2^{-n}>0\), it follows that

$$
\frac{\partial C(n;m)}{\partial n}
    \begin{cases}
        >0, & n<n_c^*,\\
        =0, & n=n_c^*,\\
        <0, & n>n_c^*.
    \end{cases}
$$

Thus, \(C(n;m)\) is strictly increasing before \(n_c^*\) and strictly decreasing afterward, establishing that \(n_c^*\) is the unique global continuous maximizer. Moreover,

$$
\begin{aligned}
    C(2;m)-C(1;m)
    &=\frac{D^2-1}{4}-\frac{D-1}{2}\\
    &=\frac{(D-1)^2}{4}>0,
\end{aligned}
$$

so \(n_c^*>1\).

We now restore the integer constraint. Since the conversion rate increases monotonically before \(n_c^*\) and decreases monotonically afterward, no integer below \(\lfloor n_c^*\rfloor\) can outperform \(\lfloor n_c^*\rfloor\), and no integer above \(\lceil n_c^*\rceil\) can outperform \(\lceil n_c^*\rceil\). The optimal integer number of legs, denoted by \(n^*\), must therefore satisfy

$$
n^*\in\{\lfloor n_c^*\rfloor,\lceil n_c^*\rceil\}.
$$

The optimal integer solution is obtained by evaluating the conversion rate at these two integers and selecting whichever yields the greater conversion. Simply rounding \(n_c^*\) to the nearest integer is not generally sufficient, since the conversion function need not be symmetric around its maximum.

## Symmetric -110 Odds

At symmetric \(-110\) American odds, the decimal odds are

$$
D=1+\frac{100}{110}=\frac{21}{11}.
$$

The corresponding vigorish is

$$
\begin{aligned}
    m
    &=1-\frac{D}{2}\\
    &=1-\frac{21}{22}\\
    &=\frac{1}{22}\\
    &\approx 4.55\%.
\end{aligned}
$$

Note that we define the vigorish as the expected loss per dollar wagered, rather than the overround, which in this case is approximately \(4.76\%\).

Substituting \(D=21/11\) into equation (3),

$$
\begin{aligned}
    n_c^*
    &=\frac{
    \ln\left(\dfrac{\ln 2}{\ln(2/(21/11))}\right)}
    {\ln(21/11)}\\
    &=\frac{
    \ln\left(\dfrac{\ln 2}{\ln(22/21)}\right)}
    {\ln(21/11)}\\
    &\approx 4.1776.
\end{aligned}
$$

The optimal integer number of legs must therefore be either four or five. We can evaluate both using equation (2). For four legs,

$$
\begin{aligned}
    C(4;1/22)
    &=\left(1-\frac{1}{22}\right)^4-\frac{1}{2^4}\\
    &=\left(\frac{21}{22}\right)^4-\frac{1}{16}\\
    &\approx 76.77\%.
\end{aligned}
$$

For five legs,

$$
\begin{aligned}
    C(5;1/22)
    &=\left(1-\frac{1}{22}\right)^5-\frac{1}{2^5}\\
    &=\left(\frac{21}{22}\right)^5-\frac{1}{32}\\
    &\approx 76.12\%.
\end{aligned}
$$

Since \(C(4;1/22)>C(5;1/22)\), the unique optimal integer solution is \(n^*=4\). The maximum guaranteed conversion rate at symmetric \(-110\) odds is therefore approximately \(76.77\%\). The conversion rates for several nearby parlay lengths are summarized below. All percentage values are rounded to two decimal places.

| Number of legs | Number of parlays | Conversion rate |
| ---: | ---: | ---: |
| 1 | 2 | 45.45% |
| 2 | 4 | 66.12% |
| 3 | 8 | 74.47% |
| 4 | 16 | 76.77% |
| 5 | 32 | 76.12% |
| 6 | 64 | 74.08% |
| 7 | 128 | 71.43% |

*Conversion rates at symmetric -110 odds.*

Although four legs maximizes the conversion rate, using three legs sacrifices only about \(2.30\) percentage points of conversion while requiring half as many parlays.

## The Effect of the Sportsbook Vigorish

For any fixed number of legs, differentiating equation (2) with respect to \(m\) gives

$$
\frac{\partial C(n;m)}{\partial m}
    =-n(1-m)^{n-1}<0.
$$

Thus, increasing the vigorish strictly decreases the conversion rate for every fixed \(n \in \mathbb{Z}^+\). It also strictly decreases the maximum attainable conversion rate: any parlay length that is optimal at a higher vigorish would yield a strictly greater conversion rate at a lower vigorish.

The optimal number of legs also changes with the vigorish. To establish the direction of this relationship rigorously, it is useful to compare the conversion rates of two consecutive parlay lengths directly:

$$
\begin{aligned}
    C(n+1;m)-C(n;m)
    &=\frac{D^{n+1}-1}{2^{n+1}}
      -\frac{D^n-1}{2^n}\\
    &=\frac{D^{n+1}-2D^n+1}{2^{n+1}}\\
    &=\frac{D^n(D-1)-(D^n-1)}{2^{n+1}}.
\end{aligned}
$$

Using the finite geometric series identity

$$
D^n-1=(D-1)\sum_{j=0}^{n-1}D^j,
$$

we obtain

$$
\begin{aligned}
    C(n+1;m)-C(n;m)
    &=\frac{D-1}{2^{n+1}}
    \left(D^n-\sum_{j=0}^{n-1}D^j\right)\\
    &=\frac{(D-1)D^n}{2^{n+1}}
    \left(1-\sum_{j=1}^{n}D^{-j}\right).
\end{aligned}
$$

Since \((D-1)D^n/2^{n+1}>0\), adding another leg strictly improves conversion iff \(\sum_{j=1}^{n}D^{-j}<1\).
For any fixed \(n\), the sum on the left-hand side strictly increases as \(D\) decreases. Since \(D=2(1-m)\), increasing the vigorish makes this condition more difficult to satisfy. Furthermore, for any fixed \(D\), the sum strictly increases with \(n\). Once adding another leg becomes detrimental, adding any subsequent leg is also detrimental. It follows that, selecting the smaller optimal integer in the event of a tie, the optimal number of legs is weakly decreasing in the vigorish. The relationship is weak rather than strict because the optimal number of legs is an integer and may remain unchanged over an interval of vigorishes. In particular, four legs is optimal whenever \(C(4;m)\geq C(3;m)\) and \(C(4;m)\geq C(5;m)\).
Using equation (2),

$$
\begin{aligned}
    C(n+1;m)-C(n;m)
    &=(1-m)^{n+1}-(1-m)^n\\
    &\quad-2^{-(n+1)}+2^{-n}\\
    &=2^{-(n+1)}-m(1-m)^n.
\end{aligned}
$$

The conditions for four legs to be optimal therefore become

$$
\begin{aligned}
    m(1-m)^3&\leq\frac{1}{16},\\
    m(1-m)^4&\geq\frac{1}{32}.
\end{aligned}
$$

Numerically solving these inequalities over \(0<m<1/2\) gives

$$
0.0362190\lesssim m\lesssim 0.0803566.
$$

In other words, four legs is optimal for vigorishes between approximately \(3.62\%\) and \(8.04\%\), with adjacent parlay lengths also optimal at the exact boundaries.

### Decreasing the Vigorish

Suppose the vigorish decreases to \(1\%\). Using equation (4),

$$
\begin{aligned}
    n_c^*
    &=\frac{
    \ln\left(\dfrac{\ln 2}{-\ln(0.99)}\right)}
    {\ln(1.98)}\\
    &\approx 6.1977.
\end{aligned}
$$

Comparing the two adjacent integers,

$$
\begin{aligned}
    C(6;0.01)
    &=(0.99)^6-\frac{1}{64}
    \approx 92.59\%,\\
    C(7;0.01)
    &=(0.99)^7-\frac{1}{128}
    \approx 92.43\%.
\end{aligned}
$$

Six legs is therefore optimal, yielding a conversion rate of approximately \(92.59\%\). Reducing the vigorish further to \(0.5\%\) gives

$$
\begin{aligned}
    n_c^*
    &=\frac{
    \ln\left(\dfrac{\ln 2}{-\ln(0.995)}\right)}
    {\ln(1.99)}\\
    &\approx 7.1633.
\end{aligned}
$$

Comparing seven and eight legs,

$$
\begin{aligned}
    C(7;0.005)
    &=(0.995)^7-\frac{1}{128}
    \approx 95.77\%,\\
    C(8;0.005)
    &=(0.995)^8-\frac{1}{256}
    \approx 95.68\%.
\end{aligned}
$$

Seven legs is now optimal, yielding a conversion rate of approximately \(95.77\%\). As the vigorish decreases, the cost of compounding the vigorish across additional legs becomes smaller. Consequently, longer parlays become more favorable.

### The Zero-Vigorish Case

When \(m=0\), both sides of every event are priced at fair decimal odds of \(D=2\). Equation (2) simplifies to \(C(n;0)=1-2^{-n}\).
The effect of adding another leg is

$$
\begin{aligned}
    C(n+1;0)-C(n;0)
    &=(1-2^{-(n+1)})-(1-2^{-n})\\
    &=2^{-n}-2^{-(n+1)}\\
    &=2^{-(n+1)}>0.
\end{aligned}
$$

Thus, without a vigorish, adding another leg always improves conversion. There is no longer a cost with compounding the vigorish, while the proportion of bonus money withheld as the winning stake continues to decrease. For example,

$$
\begin{aligned}
    C(4;0)
    &=1-\frac{1}{16}
    =93.75\%,\\
    C(5;0)
    &=1-\frac{1}{32}
    \approx 96.88\%,\\
    C(10;0)
    &=1-\frac{1}{1024}
    \approx 99.90\%.
\end{aligned}
$$

Taking the limit as \(n\) approaches infinity,

$$
\begin{aligned}
    \lim_{n\to\infty}C(n;0)
    &=\lim_{n\to\infty}(1-2^{-n})\\
    &=1.
\end{aligned}
$$

With zero vigorish, the conversion rate therefore approaches \(100\%\) asymptotically. There is no finite optimal number of legs: the supremum of the conversion rate is one, but it is never attained for any finite \(n\). We can also examine what happens to the optimal number of legs as a positive vigorish approaches zero. From equation (4),

$$
n_c^*
    =\frac{
    \ln\left(\dfrac{\ln 2}{-\ln(1-m)}\right)}
    {\ln[2(1-m)]}.
$$

As \(m\to 0^+\), we have \(-\ln(1-m)\to 0^+\), so the numerator approaches infinity, while the denominator approaches \(\ln 2>0\). Consequently, \(\lim_{m\to 0^+}n_c^*=\infty\).
Since the optimal integer number of legs is either the floor or ceiling of \(n_c^*\), it follows that \(\lim_{m\to 0^+}n^*=\infty\).

Finally, we can establish that the maximum attainable conversion rate also approaches \(100\%\) as the vigorish approaches zero. By optimality, for every fixed \(n \in \mathbb{Z}^+\), \(C(n^*;m)\geq C(n;m)=(1-m)^n-2^{-n}\). Taking the lower limit as \(m\to 0^+\) gives \(\liminf_{m\to 0^+}C(n^*;m)\geq 1-2^{-n}\).
Since this inequality holds for every positive integer \(n\), and \(1-2^{-n}\to 1\) as \(n\to\infty\), we obtain \(\liminf_{m\to 0^+}C(n^*;m)\geq 1\).
On the other hand, \(C(n^*;m)<1\) for every positive vigorish, so \(\limsup_{m\to 0^+}C(n^*;m)\leq 1\).
Combining these inequalities establishes that

$$
\lim_{m\to 0^+}C(n^*;m)=1.
\tag{5}
$$

Thus, as the vigorish approaches zero, the optimal number of legs grows without bound and the maximum attainable conversion rate approaches \(100\%\).
