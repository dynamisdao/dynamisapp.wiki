Internally the **Policy** and the **Policy Application** is one single entity.

[![policy_state_diagram.png](https://s13.postimg.org/73ynafe13/policy_state_diagram.png)](https://postimg.org/image/mcoko77pf/)

### Initial

- As a User i want to be able to edit the policy details.
- As a User i want to be able to delete the policy. 
- As a User i want to be able to submit the policy.

### Submitted 

- As a User i want to be able to go back and edit the policy details in order to fix something.
- As a User i want to send the policy to RiskAssessors so that they will accept it. 

### Under Review (Risk Assessment)

> "Undefined Functionality: How does an application that has been p2p verified transition into being a policy that can be accepted by the applicant?
Some user role will probably need to look at a policy application that has been peer reviewed and then make the final "Human" decision on assessing risk and offering the policy".

- As a User i want to be able to stop the policy verification process because i entered something wrong.
- As a RiskAssesor i want to be able to approve the policy.
- As a RiskAssesor i want to be able to reject the policy.
- ? As a RiskAssesor i want to be able to skip the verification of the policy.

### Approved
> "Once an application has been "approved", it can be accepted which does the following:
Deploys the contract representing the policy.
Takes the user to an informational page about their policy (Policy Details)
Shows the user how to pay their first premium".

### Rejected

- As a User i want to be able to read the details why my policy was closed.
- As a User i want to be able go back and edit some policy details.  

### Waiting for Premium Payment

- As a User i want to be able to make a monthly payment (premium).
- As a User i want to be able to Close the policy.

### Active

- As a User i want to be able to Close the policy and get the Refund.

**WARNING: no Edit Policy functionality here!!!** 

### Removed (but keep in DB)
- As an Admin i want to be able to view all closed policies.