# Smart trolley pilot: pricing and break-even

At **£200 per trolley per month**, a fleet of 25 generates **£1,000 monthly operating profit** under the assumptions in this case. This is the lowest of the three required prices that covers costs. Riverside Malls would need at least **19 paying trolleys** at that price.

[Download the presentation](recommendation.pptx) · [Read the case](case-framing.md) · [Inspect the model](unit_economics.py)

![Monthly operating profit at four monthly prices for a fixed fleet of 25](profit_vs_price.png)

## How the price changes the result

The model assumes £3,000 in fixed monthly costs and £40 in variable costs per active trolley. The £150 comparison tests a lower price against the three required options.

| Monthly price per trolley | Monthly profit at 25 | Minimum paying trolleys to break even |
| ---: | ---: | ---: |
| £150 | −£250 | 28 |
| £200 | £1,000 | 19 |
| £250 | £2,250 | 15 |
| £300 | £3,500 | 12 |

At £200 each trolley contributes £160 towards fixed costs. Dividing £3,000 by £160 gives 18.75, so 18 paying trolleys leave a £120 loss and 19 produce a £40 profit.

## What the pilot should test

The model assumes all 25 units are paid for at each price. It does not measure willingness to pay. A higher price earns more at fixed volume, but the result changes if fewer customers sign up. The pilot should track paid usage and actual support costs before expansion.

## Run the model

```bash
python3 -m pip install matplotlib
python3 unit_economics.py
```

The script prints the four scenarios and saves `profit_vs_price.png` in the working directory.

[Model results](model-results.md) · [Product brief](product-one-pager.md)
