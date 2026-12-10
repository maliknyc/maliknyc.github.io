+++
title = 'Bonus Money Study Part 5: Asymmetric Parlay Hedging'
date = '2025-05-29'
math = true
+++

## Constructing the Generalized Parlay Hedge

In Part 4, we constructed \(2^n\) parlays across \(n\) binary events and allocated the same amount of bonus money to each parlay. Since all parlays had identical odds and exactly one would win, the cash payout was the same regardless of which combination occurred. Equal stakes no longer guarantee equal payouts when the two outcomes of an individual leg are priced differently. We can, however, account for differences in parlay odds by adjusting the amount of bonus money allocated to each parlay.

Let \(B>0\) denote the total available bonus balance, \(n\) the number of legs in each parlay, and \(D_{i,A}\) and \(D_{i,B}\) the decimal odds offered on the two outcomes of leg \(i\), where \(i=1,\ldots,n\). We assume that all individual decimal odds are greater than one, that bonus money is divisible, that parlay odds are multiplicative, that all \(2^n\) outcome combinations are possible, and that all bets are accepted and settle normally without pushes or voids. As before, no additional cash wagers are placed. Let \(D_j\) denote the decimal odds of the entire parlay \(j\) (as distinct from the individual leg odds \(D_{i,A}\) and \(D_{i,B}\)) and \(b_j\) the amount of bonus money allocated to it, where \(j=1,\ldots,2^n\). For example, if \(n=2\), the four parlay odds are

$$
\begin{aligned}
    D_1&=D_{1,A}D_{2,A}, & D_2&=D_{1,A}D_{2,B},\\
    D_3&=D_{1,B}D_{2,A}, & D_4&=D_{1,B}D_{2,B}.
\end{aligned}
$$

Since bonus bets do not return the original stake, if parlay \(j\) wins, we receive \(b_j(D_j-1)\) in cash and receive nothing from the other parlays. We want to allocate the bonus money to maximize the minimum possible payout. The guaranteed conversion rate, denoted by \(C\), is the minimum possible cash payout as a proportion of \(B\). We therefore want to solve

$$
    \max_{\substack{b_j\geq 0,\\ \sum_{j=1}^{2^n}b_j=B}}
    \min_{1\leq j\leq 2^n}\frac{b_j(D_j-1)}{B}.
$$

## Deriving the Optimal Allocation

For a given allocation to guarantee a conversion rate of at least \(C\), we must have \(b_j(D_j-1)\geq BC\) for every \(j\). Since \(D_j>1\), this implies \(b_j\geq BC/(D_j-1)\). Summing over all parlays,

$$
\begin{aligned}
    \sum_{j=1}^{2^n}b_j
    &\geq BC\sum_{j=1}^{2^n}\frac{1}{D_j-1},\\
    B&\geq BC\sum_{j=1}^{2^n}\frac{1}{D_j-1},\\
    C&\leq\left(\sum_{j=1}^{2^n}\frac{1}{D_j-1}\right)^{-1}.
\end{aligned}
$$

This is an upper bound on the guaranteed conversion rate attainable through any allocation across these \(2^n\) parlays. We can attain the upper bound by setting \(b_j(D_j-1)=BC^*\) for every \(j\), where \(C^*\) is the upper bound just derived, so all possible outcomes yield the same cash payout. Thus, the maximum guaranteed conversion rate is

$$
    C^*=\left(\sum_{j=1}^{2^n}\frac{1}{D_j-1}\right)^{-1}.
\tag{1}
$$

The corresponding optimal allocation is

$$
\begin{aligned}
    b_j^*&=\frac{BC^*}{D_j-1}\\
    &=\frac{B}{D_j-1}
    \left(\sum_{k=1}^{2^n}\frac{1}{D_k-1}\right)^{-1}.
\end{aligned}
$$

Equivalently,

$$
    b_j^*=B\frac{1/(D_j-1)}{\displaystyle\sum_{k=1}^{2^n}1/(D_k-1)}.
\tag{2}
$$

By construction, these stakes sum to \(B\) and yield \(BC^*\) in cash regardless of which parlay wins. This establishes that the upper bound is attainable and that the allocation is optimal. Moreover, any allocation attaining the upper bound must satisfy \(b_j\geq BC^*/(D_j-1)\) for every \(j\). Since these lower bounds already sum to \(B\), every inequality must hold with equality, establishing that the optimal allocation is unique.

The intuition is fairly straightforward. A parlay with shorter odds returns less cash per dollar of bonus money wagered, so we must allocate more bonus money to it to obtain the same payout. Conversely, parlays with longer odds require smaller stakes. In particular, it is the reciprocal of the net payout multiplier, \(1/(D_j-1)\), rather than the reciprocal of the decimal odds, \(1/D_j\), that determines how we allocate the bonus money.

In the special case where both outcomes of every leg are priced at the same decimal odds \(D\), we have \(D_j=D^n\) for every \(j\). Equations (1) and (2) simplify to

$$
\begin{aligned}
    C^*&=\left(\frac{2^n}{D^n-1}\right)^{-1}
    =\frac{D^n-1}{2^n},\\
    b_j^*&=B\frac{1/(D^n-1)}{2^n/(D^n-1)}
    =\frac{B}{2^n}.
\end{aligned}
$$

These are exactly the results we obtained in the equal-odds case. More generally, equal stakes are optimal iff all parlay odds are identical. If the parlay odds differ, equal stakes yield a guaranteed conversion rate of only

$$
    \min_{1\leq j\leq 2^n}\frac{D_j-1}{2^n},
$$

which is strictly less than \(C^*\) by uniqueness of the optimal allocation.

## A Numerical Example

Suppose we have $100 in bonus money and want to hedge across two events. The first event is priced at symmetric \(-110\) odds, so \(D_{1,A}=D_{1,B}=21/11\). For the second event, suppose the odds are \(D_{2,A}=35/22\) and \(D_{2,B}=105/44\) (approximately \(-169.23\) and \(+138.64\) in American odds). Both events have the same overround, since \(2(11/21)=22/21\) and \(22/35+44/105=22/21\) after summing the raw implied probabilities. The four parlays have decimal odds

$$
\begin{aligned}
    D_1=D_3&=\frac{21}{11}\frac{35}{22}
    =\frac{735}{242},\\
    D_2=D_4&=\frac{21}{11}\frac{105}{44}
    =\frac{2205}{484}.
\end{aligned}
$$

Using equation (1),

$$
\begin{aligned}
    C^*&=\left(\frac{2}{735/242-1}
    +\frac{2}{2205/484-1}\right)^{-1}\\
    &=\left(\frac{484}{493}+\frac{968}{1721}\right)^{-1}\\
    &\approx 64.76\%.
\end{aligned}
$$

Substituting the unrounded value of \(C^*\) into the optimal allocation formula gives

$$
\begin{aligned}
    b_1^*=b_3^*&=\frac{100C^*}{735/242-1}
    \approx 31.79,\\
    b_2^*=b_4^*&=\frac{100C^*}{2205/484-1}
    \approx 18.21.
\end{aligned}
$$

The allocations and corresponding cash payouts are summarized below. Stakes and payouts are in dollars.

| Parlay | Decimal odds | Bonus stake | Cash payout if it wins |
| --- | ---: | ---: | ---: |
| AA | 3.0372 | 31.79 | 64.76 |
| AB | 4.5558 | 18.21 | 64.76 |
| BA | 3.0372 | 31.79 | 64.76 |
| BB | 4.5558 | 18.21 | 64.76 |
| Total |  | 100.00 |  |

*Optimal allocation across four parlays with asymmetric odds. Payouts are computed before rounding the stakes to cents.*

If we instead allocated $25 to each parlay, our minimum possible payout would be

$$
    25\left(\frac{735}{242}-1\right)\approx 50.93.
$$

The other two parlays would each return approximately $88.89 if they won. Equal stakes would therefore yield a guaranteed conversion rate of only \(50.93\%\), as opposed to \(64.76\%\) with the optimal allocation. In practice, rounding the optimal stakes to cents may also cause small differences in payouts; the exact equal-payout result assumes arbitrarily divisible bonus money.

## Are Symmetric Odds Optimal?

We have established that adjusting the stakes is optimal when the parlay odds differ. This does not necessarily mean that choosing events with asymmetric odds is desirable. To compare symmetric and asymmetric odds, we need to hold the vigorish constant. As in the equal-odds case, we define the vigorish in terms of the expected loss per dollar wagered under proportional pricing. For leg \(i\), let \(m_i\) denote the vigorish implied by its overround:

$$
    m_i=1-\left(\frac{1}{D_{i,A}}+\frac{1}{D_{i,B}}\right)^{-1}.
\tag{3}
$$

This is the common expected loss rate on both outcomes if their true probabilities are proportional to their raw implied probabilities. Otherwise, it is a measure of the vigorish derived from the quoted odds, rather than necessarily the actual expected loss rate on either outcome. We assume \(0\leq m_i<1/2\) for each leg. When both outcomes of leg \(i\) have the same odds, equation (3) reduces to \(D_{i,A}=D_{i,B}=2(1-m_i)\).

Let \(q_j=1/D_j\) denote the raw implied probability of parlay \(j\). Since parlay odds are multiplicative and we include every combination of outcomes, we can write the sum of these implied probabilities as

$$
\begin{aligned}
    \sum_{j=1}^{2^n}q_j
    &=\sum_{j=1}^{2^n}\frac{1}{D_j}\\
    &=\prod_{i=1}^{n}\left(\frac{1}{D_{i,A}}+\frac{1}{D_{i,B}}\right)\\
    &=\prod_{i=1}^{n}\frac{1}{1-m_i}.
\end{aligned}
$$

The second equality follows from expanding the product: each term corresponds to one of the \(2^n\) parlays. Thus, holding the vigorish of each leg constant also holds the sum of the implied probabilities of the parlays constant, regardless of how asymmetrically the two outcomes of each leg are priced.

Using \(q_j=1/D_j\), we can rewrite equation (1) as

$$
\begin{aligned}
    \frac{1}{C^*}
    &=\sum_{j=1}^{2^n}\frac{1}{D_j-1}\\
    &=\sum_{j=1}^{2^n}\frac{q_j}{1-q_j}.
\end{aligned}
$$

Maximizing \(C^*\) is equivalent to minimizing this sum. The function \(f(q)=q/(1-q)\) is strictly convex for \(0<q<1\), since

$$
\begin{aligned}
    f'(q)&=\frac{1}{(1-q)^2},\\
    f''(q)&=\frac{2}{(1-q)^3}>0.
\end{aligned}
$$

Let \(\bar q=2^{-n}\sum_{j=1}^{2^n}q_j\) denote the average raw implied probability across all parlays. By Jensen's inequality, the average value of a strictly convex function is at least the value of that function evaluated at the average of its arguments, with equality iff all the arguments are identical. Applying this here,

$$
\begin{aligned}
    \frac{1}{2^n}\sum_{j=1}^{2^n}\frac{q_j}{1-q_j}
    &\geq\frac{\bar q}{1-\bar q},\\
    \frac{1}{C^*}&\geq\frac{2^n\bar q}{1-\bar q},\\
    C^*&\leq\frac{1-\bar q}{2^n\bar q}\\
    &=\frac{1}{\sum_{j=1}^{2^n}q_j}-\frac{1}{2^n}\\
    &=\prod_{i=1}^{n}(1-m_i)-2^{-n}.
\end{aligned}
$$

We therefore have the following upper bound:

$$
    C^*\leq\prod_{i=1}^{n}(1-m_i)-2^{-n}.
\tag{4}
$$

Equality holds iff all \(q_j\) are identical, or equivalently, iff all parlay odds are identical. Under multiplicative pricing, this occurs iff \(D_{i,A}=D_{i,B}\) for every \(i\): if two parlays differ only in their selection on leg \(i\), their odds can be identical only if the odds on both outcomes of that leg are identical. Conversely, if both outcomes of every leg have identical odds, every parlay has the same decimal odds. It is not necessary for the odds to be identical across different legs.

If the vigorish is the same on every leg, so \(m_i=m\) for every \(i\), equation (4) reduces to

$$
    C^*\leq(1-m)^n-2^{-n}.
\tag{5}
$$

The right-hand side is precisely the conversion rate \(C(n;m)\) we derived in the equal-odds case. Thus, for any fixed number of legs and a fixed vigorish, symmetric odds maximize the guaranteed conversion rate. Any asymmetry in the odds within a leg strictly reduces the maximum conversion rate, even when the stakes are allocated optimally. There is, however, a reasonable intuition for why this is the case. To guarantee a fixed positive cash payout \(Y_0\), the bonus stake required on parlay \(j\) is \(Y_0/(D_j-1)\). As the decimal odds of a parlay approach one, this required stake increases without bound. Conversely, as the decimal odds increase without bound, the required stake approaches zero. Relative to any given starting odds, the amount of bonus money that can be saved by moving to longer odds is therefore bounded by the original stake requirement, whereas the increase in the required stake from moving sufficiently close to decimal odds of one is unbounded.

This suggests that the additional bonus money required by shorter-odds parlays may outweigh the savings from longer-odds parlays. The relevant capital here is bonus money, not additional real cash. Moreover, this limiting argument concerns the stake required to guarantee a fixed payout, not the actual amount allocated from a fixed balance \(B\), which is necessarily bounded by \(B\). With other legs held fixed, the odds of a particular parlay may also be bounded away from one. The limiting argument alone does not prove that asymmetry is detrimental at a fixed vigorish. It is the strict convexity of \(q/(1-q)\), together with the fixed sum of the raw implied probabilities, that makes this intuition precise.

In the previous numerical example, the vigorish was \(m=1/22\) on both legs. Had both events been priced at symmetric \(-110\) odds, the conversion rate would have been

$$
    C(2;1/22)=\left(\frac{21}{22}\right)^2-\frac{1}{4}
    \approx 66.12\%.
$$

This is approximately \(1.36\) percentage points more than the \(64.76\%\) obtained from the optimal allocation when one of the two events was asymmetrically priced.

## The Optimal Number of Legs with Asymmetric Odds

In the equal-odds case, the conversion rate depends only on \(n\) and \(m\), so we can derive an expression for the optimal number of legs by treating \(n\) as continuous and differentiating. With arbitrary odds, however, adding a leg changes both the number of parlays and their relative odds. The optimal number of legs therefore depends on which events are available, and cannot in general be determined from the vigorish alone.

Nevertheless, equation (5) establishes that, if we have access to sufficiently many symmetrically priced events with the same vigorish, asymmetrically priced events cannot improve on the best equal-odds hedge. At \(m=1/22\), we previously established that \(C(n;1/22)\) is maximized at \(n=4\). Since \(C^*\leq C(n;1/22)\) for every \(n\), we have

$$
    C^*\leq C(n;1/22)\leq C(4;1/22)\approx 76.77\%.
$$

The upper bound is attained with four symmetrically priced \(-110\) legs. Thus, four legs remain optimal even when we allow asymmetric odds and unequal stakes, provided the vigorish is fixed at \(1/22\) on every leg and four symmetric events are available. This is optimality within the class of exhaustive portfolios using the same set of legs in every parlay.

If symmetric odds are not available, the optimal number of legs may change. For example, suppose every available event has decimal odds \(63/44\) on outcome \(A\) and \(63/22\) on outcome \(B\). The sum of the implied probabilities is \(44/63+22/63=22/21\), so the vigorish is still \(m=1/22\). A parlay containing \(k\) selections of outcome \(A\) and \(n-k\) selections of outcome \(B\) has decimal odds \((63/44)^k(63/22)^{n-k}\). There are \(\binom{n}{k}\) such parlays. Grouping the \(2^n\) parlays by \(k\) in equation (1), we obtain

$$
    C^*=\left[
    \sum_{k=0}^{n}
    \frac{\binom{n}{k}}
    {(63/44)^k(63/22)^{n-k}-1}
    \right]^{-1}.
\tag{6}
$$

For example, with four legs,

$$
\begin{aligned}
    \frac{1}{C^*}
    &=\frac{1}{(63/22)^4-1}
    +\frac{4}{(63/44)(63/22)^3-1}\\
    &\quad+\frac{6}{(63/44)^2(63/22)^2-1}
    +\frac{4}{(63/44)^3(63/22)-1}\\
    &\quad+\frac{1}{(63/44)^4-1},\\
    C^*&\approx 73.02\%.
\end{aligned}
$$

The conversion rates at various parlay lengths, computed using equation (6), are summarized below alongside the conversion rates under symmetric pricing at the same vigorish.

| Number of legs | Number of parlays | Symmetric odds | Asymmetric odds |
| --- | ---: | ---: | ---: |
| 1 | 2 | 45.45% | 35.06% |
| 2 | 4 | 66.12% | 57.59% |
| 3 | 8 | 74.47% | 68.66% |
| 4 | 16 | 76.77% | 73.02% |
| 5 | 32 | 76.12% | 73.77% |
| 6 | 64 | 74.08% | 72.63% |

*Conversion rates with symmetric and asymmetric odds at \(m=1/22\).*

Five legs yields the highest conversion rate among the six parlay lengths shown. To establish that it is also the global optimum in this example, note that for every \(n\geq 7\), equation (5) implies

$$
    C^*\leq\left(\frac{21}{22}\right)^n-2^{-n}
    <\left(\frac{21}{22}\right)^7\approx 72.21\%.
$$

Since this upper bound is below the \(73.77\%\) obtained with five legs, no greater parlay length can improve on that conversion rate. Five legs is therefore optimal in this example, despite the vigorish remaining exactly the same as in the symmetric \(-110\) case.

Finally, if the vigorish varies across events, we cannot conclude that symmetric odds at a higher vigorish are preferable to asymmetric odds at a lower vigorish. For a fixed set of symmetrically priced legs, equal stakes remain optimal and equation (4) holds with equality, giving \(C^*=\prod_{i=1}^{n}(1-m_i)-2^{-n}\). For a fixed number of legs, this expression is maximized by choosing the symmetric events with the lowest vigorishes. For example, combining a symmetric leg at \(m_1=0.02\) with a symmetric \(-110\) leg at \(m_2=1/22\) gives

$$
\begin{aligned}
    C^*&=(1-0.02)\left(1-\frac{1}{22}\right)-\frac{1}{4}\\
    &=0.98\left(\frac{21}{22}\right)-\frac{1}{4}\\
    &\approx 68.55\%.
\end{aligned}
$$

This is greater than the \(66.12\%\) obtainable from two symmetric \(-110\) legs. With asymmetric odds and varying vigorishes, we can evaluate the maximum guaranteed conversion rate for each available set of legs directly using equation (1), then choose the set yielding the highest rate. There is no requirement for the optimal allocation to have equal stakes, and neither the vigorish nor the number of legs alone determines the conversion rate.

These results concern exhaustive parlay hedges in which every parlay contains the same set of events and all wagers are funded with bonus money. They do not establish optimality over portfolios containing mixed parlay lengths or additional cash wagers. All percentage values are rounded to two decimal places unless otherwise indicated.
