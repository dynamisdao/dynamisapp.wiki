# What is DYNA token?
There are two types of tokens:

### Immature tokens
Immature tokens is used by RiskAssessors to make bets. These tokens can ONLY be used to risk asses policies with no opportunity to redeem them for Ether unless they mature.
**Immature tokens cannot be transferred to other risk assesors!**

### Mature tokens
Mature Tokens are redeemable by Risk Assesors to provide them with an award.

> In the future these tokens will pay some sort of dividend representing the total premiums held by Dynamis. The hope is that in 4 years no one will want to redeem Dynamis tokens because the value of the dividends that Dynamis is expected to pay out over 4 or 5 years is greater than the redemption value of the token.  BUT this is very important: Many risk assesors may not care about this dividend value and redeem them anyways. This gives admins the future rights to a greater share of dividends as well as greater governance power over the future of the platform. At this time there is no dividends awarded to holders of Risk Assesment tokens but there is a promise for some future dividends.

Mature token have a redemption rate of 0.125 Eth.
Dynamis Admin Account returns Ether in exchange for Risk Assesor tokens.  Tokens are not destroyed upon redemption, instead they belong to the admin account. 

Risk assesors can not transfer immature/mature tokens outside of Dynamis in the MVP.


# How to get immature tokens?
RiskAssessors can buy **immature** tokens. 1 immature token costs 0.1 Eth.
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