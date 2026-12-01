---
id: kt:pecking-order-theory
type: Theory
title: "Pecking Order Theory: Myers and Majluf's Financing Hierarchy"
aliases: [pecking order theory, pecking order hypothesis, pecking order model of capital structure, financing hierarchy]
domain: corporate-finance
summary: >-
  A theory of corporate financing, introduced by Stewart Myers and Nicholas Majluf in 1984, holding that
  because managers know more than outside investors, firms fund investment first from internal cash, then
  from safe debt, and issue new equity only as a last resort, so leverage reflects accumulated financing
  needs rather than a target ratio.
broader: [kt:capital-structure, kt:corporate-finance]
related: [kt:modigliani-miller-theorem, kt:dividend-policy, kt:agency-costs, kt:signaling-theory]
relations:
  - {predicate: createdBy, object: kt:stewart-myers}
  - {predicate: createdBy, object: kt:nicholas-majluf}
  - {predicate: introducedIn, object: kt:corporate-financing-and-investment-decisions-1984}
  - {predicate: dependsOn, object: kt:information-asymmetry}
  - {predicate: influencedBy, object: kt:adverse-selection}
  - {predicate: contrastsWith, object: kt:trade-off-theory-of-capital-structure}
sources:
  - id: s1
    title: "Corporate Financing and Investment Decisions When Firms Have Information That Investors Do Not Have (NBER Working Paper 1396)"
    publisher: National Bureau of Economic Research
    url: https://www.nber.org/papers/w1396
    type: primary
    accessed: 2026-12-01
  - id: s2
    title: "Corporate Financing and Investment Decisions When Firms Have Information That Investors Do Not Have (full text, July 1984)"
    publisher: National Bureau of Economic Research
    url: https://www.nber.org/papers/w1396.pdf
    type: primary
    accessed: 2026-12-01
  - id: s3
    title: "Testing Static Trade-off against Pecking Order Models of Capital Structure (NBER Working Paper 4722)"
    publisher: National Bureau of Economic Research
    url: https://www.nber.org/papers/w4722.pdf
    type: academic
    accessed: 2026-12-01
  - id: s4
    title: "Testing the Pecking Order Theory of Capital Structure"
    publisher: SSRN (working paper; published in Journal of Financial Economics 67(2), 2003)
    url: https://papers.ssrn.com/abstract=243138
    type: academic
    accessed: 2026-12-01
  - id: s5
    title: "The pecking order, debt capacity, and information asymmetry"
    publisher: "Journal of Financial Economics 95, 2010 (author copy, Wharton)"
    url: https://finance.wharton.upenn.edu/~mrrobert/resources/Publications/PeckingOrderJFE2010.pdf
    type: peer-reviewed
    accessed: 2026-12-01
created: 2026-12-01
---

# Pecking Order Theory: Myers and Majluf's Financing Hierarchy

**Pecking order theory** explains corporate financing choices as a ranking driven by information gaps between managers and investors. Firms prefer to fund investment from internal cash; if they need outside money they prefer debt, especially safe debt; and they issue new shares only as a last resort. The theory grew out of a model by Stewart C. Myers and Nicholas S. Majluf, circulated as NBER Working Paper 1396 in July 1984 and published the same year in the *Journal of Financial Economics* (vol. 13, no. 2, pp. 187–221).[^s1] Their abstract presents the model as an explanation for firms' reliance on internal funds and their preference for debt over equity when they must raise external capital.[^s1]

## Origin and mechanism

Myers and Majluf model a firm that has assets in place and a positive-NPV project that can only be funded by selling stock. Managers know the true values of both; outside investors know only their probability distributions and interpret the firm's actions rationally.[^s2] Under the assumption that managers act for existing (passive) shareholders, the firm issues and invests only when the value the project adds to old shareholders exceeds the value transferred to new ones through underpriced shares.[^s2] The key result is that the firm "may refuse to issue stock," and so may pass up valuable investment opportunities.[^s1]

Because investors know that managers are more willing to sell shares when they think the shares are overvalued, an equity issue is read as bad news and lowers the stock price, while a decision not to issue signals good news. The authors note that this fits the evidence that share prices fall on average when firms announce equity issues and react less to debt issues.[^s2] Financial slack, meaning cash and securities the firm already holds or safe borrowing capacity, is valuable because it lets the firm avoid external equity and take projects it would otherwise forgo.[^s2] This is the source of the hierarchy: internal funds carry no information penalty, safe debt carries little, and equity carries the most.

## A worked example

The paper illustrates the logic with two equally likely states and a project costing 100. In state 1 the assets in place are worth 150 and the project's NPV is 20; in state 2 the assets are worth 50 and the NPV is 10.[^s2] If investors assumed the firm always issued, new shares would be priced on a post-issue value of 115, but at that price the firm would issue only in the bad state. Investors anticipate this, the price drops to 60, and in the good state the firm skips a project worth 20, leaving ex ante value at 105 instead of 115.[^s2] Holding 100 of slack in the bank removes the problem, which the authors describe as having an ex ante NPV of 10.[^s2]

## Evidence and critiques

Early tests were favourable. Shyam-Sunder and Myers (NBER Working Paper 4722, April 1994; later published in the *Journal of Financial Economics* in 1999) regressed debt issues on each firm's funds-flow deficit, defined as dividends, capital spending, working-capital increases and maturing debt minus operating cash flow, for 157 industrial firms over 1971–1989.[^s3] The coefficient on gross debt issues was 0.85 with an R² of 0.86, close to though statistically below the simple prediction of 1.0, and the authors concluded that the pecking order explained far more than a static trade-off model.[^s3] They also argued that standard target-adjustment tests have little power, because lumpy investment and sticky dividends make debt ratios look mean-reverting even when firms follow a pecking order.[^s3]

Later work was more critical. Frank and Goyal studied a broad cross-section of US firms over 1980–1998 and reported, in their working-paper abstract, that the pecking order's predictions did not hold in their data, while leverage showed robust mean reversion consistent with the trade-off view.[^s4] Leary and Roberts (2010) found that, however strictly it is interpreted, the pecking order never correctly classifies more than half of observed financing decisions; adding debt capacity and other factors pushes accuracy above 80% of debt and equity issues.[^s5] Under the strict version, 77% of their sample firms followed the internal-before-external rule but only 17% followed debt-before-equity, and pecking-order behaviour was linked more to agency conflicts than to information asymmetry.[^s5] The theory survives best as a description of why firms value internal funds and slack, rather than as a complete account of leverage.

## Connections

Pecking order theory is one of the main explanations within **capital structure** and, more broadly, **corporate finance** (`broader`). It was created by **Stewart Myers** and **Nicholas Majluf** in their 1984 paper (`createdBy`, `introducedIn`).[^s1] It depends on **information asymmetry** between managers and investors and applies the logic of **adverse selection** to securities issuance (`dependsOn`, `influencedBy`).[^s2] It contrasts with the **trade-off theory**, which predicts reversion toward a target debt ratio, and the empirical contest between the two is the core of the literature (`contrastsWith`).[^s3][^s4] It departs from the frictionless **Modigliani-Miller theorem**, links to **dividend policy** because retained earnings are the preferred funding source, overlaps with **signaling theory** through the price reaction to issues, and, per Leary and Roberts, may owe more to **agency costs** than to information problems.[^s2][^s5]

## Sources

[^s1]: Stewart C. Myers and Nicholas S. Majluf, "Corporate Financing and Investment Decisions When Firms Have Information That Investors Do Not Have", NBER Working Paper 1396, July 1984; published in *Journal of Financial Economics* 13(2): 187–221, 1984. https://www.nber.org/papers/w1396 (accessed 2026-12-01)
[^s2]: Stewart C. Myers and Nicholas S. Majluf, full text of NBER Working Paper 1396, July 1984. https://www.nber.org/papers/w1396.pdf (accessed 2026-12-01)
[^s3]: Lakshmi Shyam-Sunder and Stewart C. Myers, "Testing Static Trade-off against Pecking Order Models of Capital Structure", NBER Working Paper 4722, April 1994. https://www.nber.org/papers/w4722.pdf (accessed 2026-12-01)
[^s4]: Murray Z. Frank and Vidhan K. Goyal, "Testing the Pecking Order Theory of Capital Structure", SSRN working paper, December 2000; published in *Journal of Financial Economics* 67(2): 217–248, 2003. https://papers.ssrn.com/abstract=243138 (accessed 2026-12-01)
[^s5]: Mark T. Leary and Michael R. Roberts, "The pecking order, debt capacity, and information asymmetry", *Journal of Financial Economics* 95: 332–355, 2010 (author copy). https://finance.wharton.upenn.edu/~mrrobert/resources/Publications/PeckingOrderJFE2010.pdf (accessed 2026-12-01)
