+++
title = 'Bonus Money Part 3: Diversification'
date = '2026-04-06'
math = true
+++

## Diversifying Bonus Wagers

The single-event hedge studied in the previous post produces an exact risk-free conversion by supplementing the bonus wager with a real-money hedge. A different benchmark is obtained if the bettor instead spreads the bonus funds across many independent bonus wagers. This does not, by itself, create a risk-free payoff for any finite number of wagers, but it can reduce volatility and clarifies the sense in which bonus money can become more cash-like under diversification.

Let the total available bonus balance \(B>0\) be allocated across \(N\) independent bonus wagers. Write \(b_i\geq 0\) for the face value allocated to wager \(i\), where \(\sum_{i=1}^N b_i=B\). Let wager \(i\) be placed at decimal odds \(D_i>1\), and let \(E_i\) denote the event that wager \(i\) wins. As before, the cash conversion from wager \(i\) is \(Y_i=b_i(D_i-1)\mathbf{1}_{E_i}\). The total cash conversion across all \(N\) wagers is therefore \(S_N=\sum_{i=1}^N Y_i\). As in the previous posts, we assume that bonus money is divisible and that all wagers are accepted and settle normally without pushes or voids.

Assuming the wagers are fairly priced, so that \(\Pr(E_i)=1/D_i\), we have \(\mathbb{E}[Y_i]=b_i(D_i-1)/D_i\) and \(\mathrm{Var}(Y_i)=b_i^2(D_i-1)^3/D_i^2\), as derived in Part 1. By linearity of expectation and independence of the wagers, respectively,

$$
\begin{aligned}
    \mathbb{E}[S_N]
    &=\sum_{i=1}^N\mathbb{E}[Y_i]\\
    &=\sum_{i=1}^N b_i\frac{D_i-1}{D_i},\\[4pt]
    \mathrm{Var}(S_N)
    &=\sum_{i=1}^N\mathrm{Var}(Y_i)\\
    &=\sum_{i=1}^N b_i^2\frac{(D_i-1)^3}{D_i^2}.
\end{aligned}
\tag{1}
$$

Thus, diversification does not generate additional expected conversion on its own. Recall that the conversion rate is the ratio of total cash extracted to the original bonus balance. Let \(C_N=S_N/B\) denote the realized conversion rate across the \(N\) wagers. The expected conversion rate is simply

$$
\mathbb{E}[C_N]=\frac{\mathbb{E}[S_N]}{B}
=\sum_{i=1}^N\frac{b_i}{B}\frac{D_i-1}{D_i},
\tag{2}
$$

which is a weighted average of the individual fair conversion rates. In particular, if all wagers are placed at the same fair odds \(D\), then \(\mathbb{E}[S_N]=B(D-1)/D\), regardless of how the bonus money is split. At fixed common odds, diversification simply changes the risk.

## Equal-Odds Benchmark

Suppose now that all \(N\) independent wagers are placed at the same fair decimal odds \(D>1\). From equation (1), \(\mathbb{E}[S_N]=B(D-1)/D\) and

$$
\mathrm{Var}(S_N)
=\frac{(D-1)^3}{D^2}\sum_{i=1}^N b_i^2.
$$

We can establish that among all allocations \((b_1,\dots,b_N)\) satisfying \(\sum_{i=1}^N b_i=B\) and \(b_i\geq 0\), the variance of total cash conversion is minimized by equal splitting.

Since \((D-1)^3/D^2>0\), minimizing \(\mathrm{Var}(S_N)\) is equivalent to minimizing \(\sum_{i=1}^N b_i^2\) subject to \(\sum_{i=1}^N b_i=B\) and \(b_i\geq 0\). By the Cauchy-Schwarz inequality,

$$
\begin{aligned}
    \left(\sum_{i=1}^N b_i\right)^2
    &\leq N\sum_{i=1}^N b_i^2,\\
    B^2&\leq N\sum_{i=1}^N b_i^2,\\
    \sum_{i=1}^N b_i^2&\geq\frac{B^2}{N}.
\end{aligned}
$$

Equality holds if and only if \(b_1=\cdots=b_N=B/N\), establishing that equal splitting uniquely minimizes the variance of total cash conversion.

Under this equal-split allocation, \(b_i=B/N\) for every \(i\), we obtain

$$
\begin{aligned}
    \mathbb{E}[S_N]
    &=B\frac{D-1}{D},\\
    \mathrm{Var}(S_N)
    &=\frac{(D-1)^3}{D^2}\sum_{i=1}^N\left(\frac{B}{N}\right)^2\\
    &=\frac{(D-1)^3}{D^2}\cdot\frac{B^2}{N}\\
    &=B^2\frac{(D-1)^3}{ND^2}.
\end{aligned}
\tag{3}
$$

Thus, for fixed common odds, diversification reduces variance at a rate of \(1/N\) while leaving expected conversion unchanged. Equivalently, the standard deviation falls at a rate of \(N^{-1/2}\).

## Concentration Under Diversification

The preceding formulas imply that, under equal splitting and fixed common odds \(D\), the realized conversion becomes increasingly concentrated around its mean as the number of independent wagers grows.

More formally, if \(b_i=B/N\) for all \(i\) and all wagers are placed at the same fair odds \(D>1\), we want to establish that

$$
S_N\xrightarrow{p} B\frac{D-1}{D}
\qquad\text{as }N\to\infty,
\tag{4}
$$

where \(\xrightarrow{p}\) denotes convergence in probability.

By Chebyshev's inequality and equation (3), for every \(\varepsilon>0\),

$$
\begin{aligned}
    \Pr\left(\left|S_N-B\frac{D-1}{D}\right|>\varepsilon\right)
    &\leq\frac{\mathrm{Var}(S_N)}{\varepsilon^2}\\
    &=\frac{B^2(D-1)^3}{ND^2\varepsilon^2}.
\end{aligned}
$$

The right-hand side converges to zero as \(N\to\infty\), establishing equation (4). Equivalently, the realized conversion rate satisfies \(C_N\xrightarrow{p}(D-1)/D\).

This result gives a precise sense in which diversification makes bonus money more cash-like: with enough independent wagers, the realized conversion becomes nearly deterministic. But it is important to be clear about what it converges to. For fixed \(D\), the limit is \(B(D-1)/D\), not \(B\). Thus, diversification alone makes bonus money approach a certain discounted cash value, not full face value.

## Approaching Full Cash Value

To make diversified bonus money approach full cash value in this equal-odds setting, the odds themselves must also increase. Suppose the odds are allowed to depend on \(N\), so that each of the \(N\) independent equal-split wagers is placed at fair decimal odds \(D_N>1\). From equation (3),

$$
\begin{aligned}
    \mathbb{E}[S_N]&=B\frac{D_N-1}{D_N},\\
    \mathrm{Var}(S_N)&=B^2\frac{(D_N-1)^3}{ND_N^2}.
\end{aligned}
$$

Suppose \(D_N\to\infty\) and \(D_N/N\to 0\) as \(N\to\infty\). The first condition implies that \(\mathbb{E}[S_N]=B(1-1/D_N)\to B\). Rewriting the variance,

$$
\begin{aligned}
    \mathrm{Var}(S_N)
    &=B^2\frac{D_N}{N}\left(1-\frac{1}{D_N}\right)^3\\
    &\to 0.
\end{aligned}
$$

The second condition ensures that the variance approaches zero even as the odds increase. Consequently,

$$
\begin{aligned}
    \mathbb{E}\left[(S_N-B)^2\right]
    &=\mathrm{Var}(S_N)
    +\left(\mathbb{E}[S_N]-B\right)^2\\
    &\to 0.
\end{aligned}
$$

Thus, for every \(\varepsilon>0\), Markov's inequality gives \(\Pr(|S_N-B|>\varepsilon)\leq \mathbb{E}[(S_N-B)^2]/\varepsilon^2\to 0\). Hence,

$$
S_N\xrightarrow{p}B,
\qquad C_N\xrightarrow{p}1.
\tag{5}
$$

So, in an idealized setting with fair pricing, sufficiently divisible bonus credit, and sufficiently many independent opportunities, bonus money can be made arbitrarily close to cash in both mean and risk. Still, this is just a theoretical benchmark. For any finite \(N\), diversification alone does not produce an exact risk-free conversion, since \(\mathrm{Var}(S_N)>0\) whenever the wagers are independent, at least one has a positive stake, and each wager retains positive win and loss probability.
