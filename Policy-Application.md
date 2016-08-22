## Policy Application State diagram

[![policy_state_diagram.png](https://s4.postimg.org/gxwbjyxv1/policy_state_diagram.png)](https://postimg.org/image/u21vwnpwp/)

### Initial state
User started the Application process. He enters all information and clicks on 'Submit' button.

### Submitted 
User has clicked the 'Submit' button. The Application is ready to be reviewed. User can click on 'Verify My Policy' button.

### Under Review (Risk Assessment)
*RiskAssesors* verify an Application. 

### Approved state
Once an application has been "approved", it can be accepted which does the following:
Deploys the contract representing the policy.
Takes the user to an informational page about their policy (Policy Details)
Shows the user how to pay their first premium.

### Rejected state
TODO  
