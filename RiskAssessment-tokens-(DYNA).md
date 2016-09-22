# What is DYNA token?
There are two types of tokens: **immature** and **mature**.

### Immature
TODO
Immature tokens is used by RiskAssessors to bet.

### Mature
TODO
Mature token have a redemption rate of 0.125 Eth.

# How to get tokens?
RiskAssessors can buy immature tokens. 1 immature token costs 0.1 Eth.
For every immature token purchased (by Admin/Non-Admin accounts) 0.1 Eth purchasing cost is paid to the mature token account and .025 Eth is taken from an admin account and is paid to the mature token account.

# Min/max bets
1. RiskAssessor allowed to use minimum 1 token on ClaimStart and 1 token on ClaimLength.
2. RiskAssessor allowed to use maximum 2 tokens on ClaimStart and 2 tokens on ClaimLength.
3. Admin is allowed to use minimum 1 token on ClaimStart and 1 token on ClaimLength.
4. Admin is allowed to use maximum 4 tokens on ClaimStart and 4 tokens on ClaimLength.


TODO...
4. 


Present smart deposit information to risk assessors
Instruct risk assessors that they must use a minimum of 2 tokens to make 2 predictions:
The first prediction is “How many months of premiums will this policyholder pay before opening a claim?”  The available range is between 6 months and 36 months.  This prediction is known as Claim_Start and evaluates to the PreM1 variable.
The second prediction is “How many weeks will be paid out to this policyholder for their first claim?”  The available range is between 0 months and 22 months.  This prediction is known as Claim_Length and evaluates to the CWeeks variable.
If risk assessors do not believe that the policyholder will open a claim in the next 36 months then they should select a claim start of 36 months and a claim length of 0 weeks.
Risk assessors make predictions
All Predictions are hashed followed by a reveal phase.
