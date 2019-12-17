## Requirements
## MiniAspire - Laravel Project
The project focuses on creating a mini version of Aspire so that the candidate can think about the systems and architecture the real project would have. The task is defined below:
Build a simple API that allows to handle user loans. Necessary entities will have to be (but not limited to):
### Entities
 1. Users
 2. Loans,
 3. Repayments.
### The API should allow simple use cases, which include (but are not limited to): 
 1. Creating a new user
 2. Creating a new loan for a user, with different attributes (e.g. duration, repayment frequency, interest rate, arrangement fee, etc.), 
 3. Allowing a user to make repayments for the loan.

### The app logic should figure out and not allow obvious errors. For example a user cannot make a repayment for a loan that’s already been repaid.

### Technical
- PHP 7.2
- Laravel (6.x)
- Doctrine
- Mysql
- Restfull Apis.

### Follow
<img src="https://www.plantuml.com/plantuml/img/VP51QiGm34NtFiLVTXRf4SgKRaiNXJc0ciY9mR62hJ3azfNToH26eHjZlgJtl-npKSgwpj6vbqjXwCIWPOcX9msIJg22MZWvPsT6rtLlD-5zc4Cw2Yw9CY9xXNYqiWCwV6GsM1f1I7p5Qfn7FGebUCbFYihp4id0ngpfMglZDA3PuMQRmpWrtyjE-9JHygcWRCKWJVlcXRQPapQpEwvmNxUzKn-PV_lP_9Tey5jB2VgHLM7lfsivXdlUbvY76YRN1BjxoFzCUERMDx3tsORtvDUW4tf9cgdNrqFcirtj9ty1">

### Structures
<img src="https://www.plantuml.com/plantuml/img/TP91JyCm38NFpQ_miJqWxgs4XWO8RcEQk4UfnoAIE3YfK8Nstt7QRHIXvL0fpv_wdksiKjQS1-yKjC-xtQPJS7C7M_mSC6N813f6qQ90DbiAS1yZVAkgtTAGaJjGrM_Dsxvt-AKP2m80TW-rEQ3vW8ZiRKf2DG3vW07g4LCpKGfE1rt2Ug_bsrmqW9IfH3WpeRTxLHrLjNJUaBDc5DU2L0lRIVzhEI5Bs-lM_-slHrXJo4pE8I-QVzFEzdggluGuvDISaa1lKzGc7ygC3NclGm_487FdSHvBYGJrqvof2D1kCKKA8YCpSGAFAUbtxERodBGw9-oaHGbPAhAlzUnn-reCX98j6-qSC4PADXEF4DcG_10aiExAYYybkQcZKijc6H_8Qnkcn_0OH1TAc9LuotFw0G00">

### Entities
<img src="https://www.plantuml.com/plantuml/img/jLRRRk8m47tdA_m8k_03UIfI5ssbgaMzV82R311jOYDVYb2r_xuUZvtOIQ2hhVO9SsPyvdB60pVQS6LisyncPSErPgyQb6OVCyPMhAvOmMfXO0_A0zRMLS6qKRNOUm1QNZSPSdGa9wboDy5Ro01UcleTdDERb8r7IWNSGBKs1QlSmTGjKCWZVXt1fHH6sT98DITQ7sCPOb1U2nSIcftp_-vAcI_y0Tt2qJk5isk3gKicu3H_W1CsuVRbaLL6afcocB_wZv6rF72nXsseF7Z5hvtdxzZYUyb5t-Bf3jSgTCgwO7SEyhfGxrff1VP3shU6kb5PvTAN8kV2im9jdbmscJjN2XDkGPWDv2RiWzM5p_7PdqddtGv8iesIxL2BgzADSQUTZk9XMQ76PSWZ5BYCjNJLTGvfOVsjh2YMoThoNu29lq1xR518fp5M6B5CJGrcxMkTJsYFjoue6id_Ljd_gkC_Q18b-KhRqoUNzFvhd7sVd-38pmX_kg7YeccSClXyl4ANskva4nkfjlnCNOahol8jHxeEAsMBqRDLbdHkCBzupNC_xXprQ20_Sy-cYzvYg3e-qhJm2G79ZU9cAaH35o5PUHWXNUnXNCTBt97kmVoW7Jh27_oQxU0kKhv1Fwum4yFmPhfLm-s9Nno77hW-T1jvqR4cK5hzS1a4QfmUX8hyXPCHjnRjvOxzFlWd0T4-BYEkaH1dwjrVVlZNNZu5lGryIHvt2LS2hpCYIfH-d-Hg5VuC5Emdrsw2n7cMF42qasTYJqRrMsAlHTdO2cR4XvPaugRC-PXSzaZ7eVSA5OGu0srxjzuh4oNXkG5HkVz6Vm00">

### APIS
### 1. Authentication
Code | Method | URL| Description | Policy
------------ | -------------| -------------| -------------| -------------
auth1| Post| /auth/signin | User login to system | User was created by admin
auth2| PUT| /auth/signout | User logout to system |

### 2. In-app notification
Code | Method | URL| Description| Policy
------------ | -------------| -------------| ------------- | -------------
inapp1 | GET | notifies | get all notification of user 
inapp2 | GET | notifies/{notifyUUID}| get a notify | user owner
inapp2 | PUT | notifies/{notifyUUID}| mark read a notify | user owner

### 3. User
Code | Method | URL| Description | Policy
------------ | -------------|-------------| ------------- | -------------
user1 | GET | user | get user details | 
user2 | PUT | user | update user details | user owner
user3 | GET | user/loan | get all loans of users | 

### Loan
Code | Method | URL| Description | Permission | Policy
------------ | -------------|-------------| ------------- | ------------- | -------------
L1 | GET  | loans/{UserUUID} | get all loans of user| admin|
L2 | GET  | loans/{loanUUID} | get a loan details | admin, user | User only get owner and it is activation
L3 | POST | loans/{UserUUID} | create a new loan | admin | 
L4 | PUT  | loans/{loanUUID}/activation | activation a loan| admin | 
L5 | DELETE | loans/{loanUUID} | delete a loan | admin | only delete loan have status is draft

### Loan Template
Code | Method | URL| Description | Permission
------------ | -------------|-------------| ------------- | -------------
LT1 | POST | templates | create a template for loan | admin
LT2 | PUT | templates/{templateUUID}| update a template of loan | admin
LT3 | GET | templates| Get all template Loans| admin

### Repayments
Code | Method | URL| Description | Permission | Policy
------------ | -------------|-------------| ------------- | ------------- | -------------
RP1 | PUT | repayments/{repayUUID} | User pay by period time  | user | Loan is activation and it is not pay yet

## Events
Code | Name | Description
------------ | -------------|-------------
EV1 | created_user | send email to user when admin create account
EV2 | created_loan | send email, push notification to user
EV3 | activation_loan| send email, push notification to user
EV3 | repayment_loan_section| push notification to user, send email to admin.
EV4 | paid_loan | push notification to user, send email to admin about user paid their loan

## Crons
Code | Name | Description
------------ | -------------|-------------
CT1 | request_user_pay | send email, notify in app to user warning they are in payments period