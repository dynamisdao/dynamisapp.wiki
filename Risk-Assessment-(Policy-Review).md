*WARNING: This is for discussion. That is my vision of the flow. Current process flow is different...*

When Policy is in **Under Review** state:

[![risk_assessment2.png](https://s21.postimg.org/58c4qeazb/risk_assessment2.png)](https://postimg.org/image/szbi8ib6b/)

### P2P Unverified

> Peers (other Users) verify the applicant's **identity** (1 to 5 stars) and **employment-claims** (verify/falsify/can't tell).

- As a Peer i want to be able to verify Users's **identity** and **emplyment-claims**.
- As a User i want to cancel the verification process (if it takes too long or i entered wrong information).

### P2P Verified

- As an Admin i want to be able to check the completeness of Policy Application.
- As a User i want to cancel the verification process (if it takes too long or i entered wrong information).

### Ready for Risk Assessment

> Once a policy has been peer reviewed the RiskAssessor uses their tokens to make 2 bets: 
 1. Duration of time a claim will not be opened (how long a person will not open a claim (aka stay employed))
 2. Duration of time that a claim will stay opened once it has been opened.
* Note: Under the 2nd possibility - It may never resolve if someone works at his/her company forever -OR- that they never open a claim. 

- As a RiskAssesor i want to be able to make 2 bets.
- As a User i want to cancel the verification process (if it takes too long or i entered wrong information).

### All bets are made

The state transitions automatically to **Approved** or **Rejected** based on what is the calculated values (risk or estimated premium) are.

### Approved
This is a final state of 'Risk Assessment'.

### Rejected
This is a final state of 'Risk Assessment'.