# Behavioural Finance: Options, Prospect Theory, and Market Anomalies

An applied behavioural finance project covering three linked areas: extracting risk-neutral probabilities from option prices, correcting and applying a Prospect Theory value function to a real decision problem, and reviewing the evidence on Bayesian biases in financial decision-making.

## Project Overview

Standard finance assumes investors are rational expected-utility maximisers. This project works through three places where that assumption breaks down, and quantifies each one rather than just describing it: how option prices reveal the market's implied probability distribution (and why that distribution isn't a clean forecast), how a mis-specified Prospect Theory value function can be diagnosed and corrected against the published parameters, and what the experimental evidence says about how people actually apply (and misapply) Bayes' Law.

## Key Findings

### 1. Extracting implied probabilities from option prices

A butterfly spread (long 1 call at K₁=$49, short 2 calls at K₂=$50, long 1 call at K₃=$51, same maturity) isolates a bet on the underlying finishing near $50. Because a risk-neutral investor prices that bet at exactly its expected payoff, the spread's market price divided by (K₂−K₁) recovers the market-implied probability of that outcome. Repeating this across strikes traces out the full risk-neutral density.

Two limitations worth being upfront about: the resulting density is a **risk-neutral**, not real-world, distribution, it embeds a risk premium that inflates the apparent probability of bad outcomes; and in practice the method is sensitive to illiquid, wide-bid-ask strikes, which can produce noisy or even negative implied probabilities that have to be smoothed rather than taken at face value.

### 2. Diagnosing and correcting a Prospect Theory value function

Given a value function with a gains exponent of 1.6 and a loss-aversion coefficient of 0.5, I checked it against the three qualitative properties Prospect Theory requires (reference dependence, diminishing sensitivity, loss aversion) and found it violated two of them: an exponent above 1 implies **risk-seeking** behaviour in the gains domain (Prospect Theory requires concavity, i.e. an exponent below 1), and a loss-aversion coefficient below 1 means losses are weighted *less* than equivalent gains, the opposite of the empirical finding that losses loom larger (Kahneman and Tversky, 1979).

Corrected function, using standard estimated parameters (al-Nowaihi, Bradley and Dhami, 2006):

```
V(z) =  z^0.88            if z ≥ 0
V(z) = −2.25 × (−z)^0.88   if z < 0
```

![Corrected Prospect Theory value function](outputs/value_function.png)

**Applying it to a real choice.** Using the Tversky and Kahneman (1992) probability weighting function with the decision weights implied for this problem (w(0.6) = 0.4975, w(0.4) = 0.3822), I evaluated two lotteries: L₁ = a certain $1,000, and L₂ = 60% chance of $2,000, 40% chance of losing $600.

| Lottery | Calculation | Value |
|---|---|---|
| L₁ (certain $1,000) | 1 × 1000^0.88 | **≈ 437** |
| L₂ (60% $2,000 / 40% −$600) | 0.4975 × 2000^0.88 + 0.3822 × (−2.25 × 600^0.88) | **≈ 160** |

The certain gain is preferred by a wide margin, driven almost entirely by loss aversion: the 40% chance of a $600 loss is penalised more than twice as heavily as its face value under the corrected value function. I also worked through how this preference shifts under different loss-aversion and probability-weighting parameters, stronger loss aversion (λ=3.5) widens the gap further in favour of the certain outcome; weaker probability weighting (γ→0.90, closer to linear) narrows it, but L₁ remains preferred either way.

### 3. Bayesian biases: what the evidence actually shows

Reviewed the two dominant, opposing biases in how people update beliefs: **base-rate neglect** (over-weighting case-specific evidence, under-weighting priors), illustrated by Kahneman and Tversky's (1972) taxicab problem, where the correct Bayesian answer is ~41% but most respondents answer ~80%, and **conservatism** (under-updating relative to strong new evidence). The literature does offer a practical fix: Gigerenzer and Hoffrage (1995) found that reframing the same taxicab problem using natural frequencies instead of probabilities raised correct responses from roughly 10-15% to 46-50%. That fix is partial, not complete, Cosmides and Tooby (1996) found the improvement breaks down again once problems involve nested or ambiguous groupings.

### Concept map: how the biases connect

![Behavioural biases concept map](outputs/mind_map.png)

The diagram organises the module's core concepts into three linked domains: heuristics (representativeness, anchoring, availability) that drive individual decision errors, overconfidence (over-precision, overestimation, over-placement) that drives excess trading and under-diversification (Barber and Odean, 2000), and the market anomalies (momentum, herding, calendar effects) that emerge when these individual biases aggregate. Prospect Theory is the mathematical link between the heuristics side and outcomes like the disposition effect (Shefrin and Statman, 1985).

## Methodology

- **Options**: Butterfly spread construction and risk-neutral density extraction from European call prices
- **Prospect Theory**: Value function diagnosis against Kahneman and Tversky (1979) axioms; application of the Tversky and Kahneman (1992) probability weighting function to a two-outcome lottery
- **Behavioural evidence review**: Synthesis of experimental literature on Bayesian reasoning biases (base-rate neglect, conservatism) and the effect of natural-frequency framing

## Technologies Used

Quantitative reasoning and closed-form calculation (option payoff diagrams, value function evaluation); literature synthesis grounded in the primary sources cited above.

## Limitations and Further Work

The risk-neutral density from option prices is not a real-world probability forecast, and the loss-aversion/weighting parameters used here (λ=2.25, γ implicit in the quoted weights) are standard literature estimates rather than parameters fitted to a specific individual, real elicited preferences vary substantially around these averages. A natural extension would be fitting these parameters to actual choice data rather than applying published estimates.

## Author

**Amba Sharma** — BSc Mathematics (Applied Mathematics emphasis), University of Leicester. Individual coursework; also drew on my placement in Behavioural Science at Swiss Re.
