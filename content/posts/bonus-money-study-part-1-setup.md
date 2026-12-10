+++
title = 'Bonus Money Study Part 1: Setup'
date = '2025-01-25'
math = true
+++

## Introduction

When encountering a sportsbook "bonus bet" or "bonus money" promotion, the naïve consumer may feel as though they've stumbled into a windfall. A more thoughtful, skeptical consumer may dismiss it as an attempt to take them for a ride. Both reactions are understandable, but neither is particularly useful. Bonus bets occupy a more interesting position than either camp typically appreciates—they are not cash, but they are not nothing. Bonus bets return winnings but not stake, which means their value is not fixed; it is a function of how they are used. This subtlety is easy to miss, especially when ads dangle offers like "bet $5, get $200 in bonus bets," or promise to refund a losing first wager in promotional credit. Once the mechanics are understood, we can study how much of this "bonus money" can be extracted as cash, and with as little risk as possible.

## Institutional Setup and Notation

For most of these posts, we will focus on a specific class of promotional credits that are commonly referred to as *bonus money*. The key contractual feature of the instrument studied here is: when the promotional credit is used to place a wager and that wager wins, the bettor receives only the *profit* from the wager, not the promotional stake itself. To avoid ambiguity, I will use the term *bonus money* to mean exactly that. Formally, a bonus balance \(B>0\) is a non-withdrawable credit that may be staked on an admissible wager, but which is extinguished after use regardless of the wager's outcome. If the wager loses, the bettor receives nothing. If the wager wins at decimal odds \(D>1\), the bettor receives the profit component \(B(D-1)\) in cash or cash-equivalent withdrawable balance, but does not recover the original bonus stake \(B\).

This definition intentionally abstracts from several institutional details that vary across sportsbooks, such as expiration dates, minimum-odds requirements, playthrough requirements, stake caps, market restrictions, and payout rounding conventions. These frictions may matter in practice, but they are secondary to the central mechanical feature studied here: bonus money pays winnings but not stake. Unless otherwise stated, the analysis below assumes that bonus money is divisible, that the bonus funds may be used on any eligible market, that all bets are accepted and settle normally without pushes or voids, and that any winnings produced by the bonus bet are withdrawable as ordinary cash. Promotions that initially take some other form—for example, a "second-chance" refund on a losing first wager—still fall within this framework once the refund is issued in the form of bonus money.

### Odds, Events, and Payout Conventions

All odds will be written in decimal form. If a wager is placed at decimal odds \(D>1\), then a *cash* stake of size \(W>0\) returns \(WD\) upon winning, which consists of the returned stake \(W\) plus profit \(W(D-1)\). If the wager loses, the bettor receives \(0\), so the net profit from a cash wager is

$$
\pi_{\text{cash}}=
\begin{cases}
    W(D-1), & \text{if the wager wins},\\
    -W, & \text{if the wager loses}.
\end{cases}
$$

By contrast, if a *bonus* stake of face value \(B>0\) is used at the same decimal odds \(D\), the bettor receives only the profit component if the wager wins. Thus the realized cash conversion from a bonus wager is

$$
Y =
\begin{cases}
    B(D-1), & \text{if the wager wins},\\
    0, & \text{if the wager loses}.
\end{cases}
$$

\(Y\) is our main object of interest in most of what follows. It is a measurement of how much real cash is extracted from a face value \(B\) of promotional credit. Let \(E\) denote the event on which the wager is placed, and let \(p=\Pr(E)\) be the bettor's assessed probability that the wager wins. Then the expected cash conversion from a bonus wager is

$$
\mathbb{E}[Y]=pB(D-1).
\tag{1}
$$

If the bettor takes the sportsbook's price as *fair*, then \(p=1/D\), in which case

$$
\mathbb{E}[Y] = \frac{1}{D}B(D-1) = B\frac{D-1}{D}.
$$

Notice that for an ordinary cash wager placed at fair odds, the expected total return equals the stake \(W\), regardless of the odds. For a bonus wager, however, the expected cash conversion \(B(D-1)/D\) depends on \(D\), and increases with the length of the odds. In particular,

$$
\lim_{D\to\infty} B\frac{D-1}{D} = B.
$$

Thus, under fair pricing, a bonus bet used on longer odds converts a larger fraction of its face value into expected cash.

### Implied Probabilities and Vigorish

For a decimal price \(D\), the corresponding implied probability is \(q=1/D\). In a typical two-outcome market with decimal odds \(D_A\) and \(D_B\), the bookmaker's vigorish is reflected in the fact that

$$
\frac{1}{D_A} + \frac{1}{D_B} \geq 1.
$$

For two mutually exclusive and collectively exhaustive outcomes, equality corresponds to a zero-overround market, while strict inequality corresponds to a positive overround. We define the vigorish \(m\) as the expected loss per dollar wagered on an ordinary cash bet, rather than the overround. For a wager with win probability \(p\) and decimal odds \(D\),

$$
\begin{aligned}
    pD &= 1-m,\\
    m &= 1-pD.
\end{aligned}
$$

In particular, for symmetrically priced events with a win probability of \(1/2\), we have \(D=2(1-m)\).

It is useful to distinguish between two separate notions of value: (1) the *face value* \(B\) of the promotional credit, and (2) the *cash conversion value*, meaning the amount of withdrawable money generated by using that credit in a wager or collection of wagers. These two quantities are not the same. The face value \(B\) is fixed by the promotion, but the cash conversion value depends on the odds, the hedging method, the amount of vigorish embedded in the prices, and the bettor's willingness to bear risk.

### Hedging Objective

My objective is not to maximize nominal winnings conditional on a particular bet winning. Instead, I want to study how a bettor can convert bonus money into real cash as efficiently and safely as possible. More precisely, suppose a bettor receives bonus credit of face value \(B\). A *conversion strategy* is any admissible collection of wagers, possibly supplemented by real-money hedges, that uses the bonus credit and produces a random net cash outcome \(Y\), after subtracting any cash stakes used in the strategy. We define the conversion rate as \(C=Y/B\). The problem is then to study the expected cash conversion \(\mathbb{E}[Y]\), the risk of conversion, measured for example by \(\mathrm{Var}(Y)\), or risk-free or nearly risk-free conversion schemes that make \(C\) constant or close to constant across outcomes.

This framing is intentionally broad enough to include a single unhedged bonus wager, a conventional hedge against the opposite side of the same event, or a more elaborate structure built from many wagers spanning a larger outcome space.

## A Single Bonus Bet

The simplest possible use of bonus money is a single wager on a single event. Let \(B>0\) denote the total available bonus balance, and let a wager be placed on an event \(E\) at decimal odds \(D>1\). Let

$$
\mathbf{1}_E =
\begin{cases}
    1, & \text{if } E \text{ occurs},\\
    0, & \text{otherwise}
\end{cases}
$$

be the indicator that the wager wins. Then, the realized cash conversion from the bonus wager is \(Y = B(D-1)\mathbf{1}_E\). Equivalently,

$$
Y =
\begin{cases}
    B(D-1), & \text{with probability } p,\\
    0, & \text{with probability } 1-p,
\end{cases}
$$

where \(p=\Pr(E)\) is the bettor's assessed win probability. Note that this formulation is preferable to treating a losing bonus wager as generating a payoff of \(-B\). The bettor does not lose cash when the bonus bet loses; rather, the opportunity to convert the promotional credit is lost. Since the object of interest is the amount of real money extracted from the bonus, \(Y\) is naturally defined as a nonnegative cash-conversion variable for a single bonus bet.

### Expected Conversion Value

Recall that the expected cash conversion from the single bonus bet is \(\mathbb{E}[Y] = p\,B(D-1)\). Also recall that under fair sportsbook pricing, \(\mathbb{E}[Y]=B(D-1)/D\). This expression has several immediate implications.

First, under fair pricing and for fixed \(B\), the expected conversion value is strictly increasing in \(D\). A short-odds bonus bet converts only a small fraction of its face value in expectation, while a long-odds bonus bet converts a larger fraction.

Second, under fair pricing, the expected conversion value is always strictly less than \(B\) for finite \(D\), but approaches \(B\) as \(D\to\infty\). Thus, under fair pricing, the expected cash conversion of a single bonus bet never quite reaches its face value at finite odds, though long odds can bring it close.

Third, this differs fundamentally from a fair cash wager. A cash stake of size \(W\) at fair odds always has expected total return \(W\), independent of the odds. The dependence of \(\mathbb{E}[Y]\) on \(D\) is therefore not a generic betting phenomenon; it is a direct consequence of the stake-not-returned structure of bonus money.

### Risk of a Single Bonus Bet

Computing the variance of \(Y\) gives us

$$
\begin{aligned}
    \mathrm{Var}(Y)
    &=p\bigl(B(D-1)\bigr)^2-\bigl(pB(D-1)\bigr)^2\\
    &=p(1-p)B^2(D-1)^2.
\end{aligned}
$$

Under fair pricing, this simplifies to

$$
\begin{aligned}
    \mathrm{Var}(Y)
    &=\frac{1}{D}\left(1-\frac{1}{D}\right)B^2(D-1)^2\\
    &=B^2\frac{(D-1)^3}{D^2}.
\end{aligned}
\tag{2}
$$

So, under fair pricing, a single unhedged bonus bet presents a basic tradeoff: longer odds raise the expected amount of cash that can be extracted, but they also raise the variance of the realized conversion. This tradeoff is what motivates the hedging methods studied in the posts that follow.

### Conversion Rate

Recall that the conversion rate of a strategy is the ratio of realized net cash extracted to the face value of the bonus credit, \(C=Y/B\). For a single bonus bet, the expected conversion rate is

$$
\mathbb{E}[C]=\frac{\mathbb{E}[Y]}{B}=p(D-1).
\tag{3}
$$

Under fair pricing, \(\mathbb{E}[C]=(D-1)/D\). For a strategy that guarantees a constant cash payout, \(C\) is itself constant and denotes the guaranteed conversion rate. This gives a convenient normalized measure of how efficiently a bonus wager transforms promotional credit into real cash.

**Our next post will go over the single-event hedge.**
