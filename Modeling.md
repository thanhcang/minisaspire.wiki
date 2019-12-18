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
<img src="https://www.plantuml.com/plantuml/img/jLPBRjim4Dtx55pQhNq1hMBK3HeWI8iqEG0ZqJPHYJH8AaPWzEwTuP0oAScAsw0RcHxE_yqywSOwRbpRrBDPMNDhsRCLnhBJZB4LanKhc5HEx8JnWhQLLS6iCrBjl40qNDQPv01EZjhaQeet8XFmqibN0KelMjTUKXh1dQZMhc0L79ni18KyuD-1kDJAcRPqsip9hO-n334ehmM45FKMz3z3AVE5Fw1QE7gbS8OsE5ao9Oxp1t749coUlhFAQRgcBERF_cTmM-wvseaVeVAW5VzschzZY-yrL-SMZtTOcj2f5eBTWSZZGhrhTAkm7xfzgQaRLMiWVQroNtWsmhf7o2PJvyPWmerGxbRaLzY7rXO-nv_-J3Xlju8WkpMwwMCn2TrG3jZP21wM5MfSXZn2WSjOIrTTfv0MThRAYc8Ph0t_9J3n9z4SQWGICCOAeon3qmgtzhNEHx17gmk8HkVN8ljVSVm7J28a7sbxkd99xp_cyzpdHt7WRoX-bw4YqTI03AwFH-XIsm4sjQ7cmZCILCjxib8t63iZigHllUb5iyxpO1glq3vm82ryZCyRRMVeGrpRj1KZa98QkSzmYHTTX8G4CK9AzM60XxGEJdV2VILM7SWVFF5suYvIpgcd2S_aeM-Pycom7da7WNJFxRxZw4NdDH6brVVf8RZ6UK9HaUyyNIAF4LDttk-3VX8GxuTbH689SSQOu38LJ7411Tq4VqaUTuclHBpE7AM9nbaydJUaVdT5o6Ud6pWLP5z8bGBGAr6lLk7xes3Vk8KHLM-pPEVndZIJ-sGNFYNtKfLrMy62gOgzybhw1OC7dr44r4s6_3g3V5R_nYQTqYcxq8cGNMy8fmpFTjayJSPAMek60Tz9ankXAlXQ_0C0">

### APIS
### Authentication
Code | Method | URL| Description | Policy
------------ | -------------| -------------| -------------| -------------
auth_1 | Post| /auth/signin | User login to system | account was created by admin
auth_2 | PUT | /auth/first-login?token=xxxxx | account need change password when first login |
auth_3 | PUT | /auth/paswword-reset | account request reset password | 
auth_4 | PUT | /auth/password-change?token=xxxx | Change password for account|

### Users
Code | Method | URL| Description | Policy
------------ | -------------|-------------| ------------- | -------------
user1 | GET | /user/ | get user details | 
user2 | PUT | /user/ | update user details | user owner

### Customers
Code | Method | URL| Description | Policy
------------ | -------------|-------------| ------------- | -------------
CUS1 | GET | customers/loans | get all loans of customer |

### Loans
Code | Method | URL| Description | Permission | Policy
------------ | -------------|-------------| ------------- | ------------- | -------------
L1 | GET  | loans/{customerUUID} | get all loans of customer| admin|
L2 | GET  | loans/{loanUUID} | get a loan details | admin, customer | customer only get their loans and those is activation.
L3 | POST | loans/{customerUUID} | create a new loan for customer | admin | 
L4 | PUT  | loans/{loanUUID}/activation | activation a loan| admin | 
L5 | DELETE | loans/{loanUUID} | delete a loan | admin | only delete loan have status is draft

### Loan Template
Code | Method | URL| Description | Permission
------------ | -------------|-------------| ------------- | -------------
LT1 | POST | templates | create a template for loan | admin
LT2 | PUT | templates/{templateUUID}| update a loan template| admin
LT3 | GET | templates| Get all template Loans| admin

### Repayments
Code | Method | URL| Description | Permission | Policy
------------ | -------------|-------------| ------------- | ------------- | -------------
RP1 | PUT | repayments/{repayUUID} | Customer pay by period time  | Customer | Loan is activation and it is not pay yet

### In-app notification
Code | Method | URL| Description| Policy
------------ | -------------| -------------| ------------- | -------------
inapp1 | GET | notifies | get all notification of customer 
inapp2 | GET | notifies/{notifyUUID}| get a notify | customer owner
inapp2 | PUT | notifies/{notifyUUID}| mark read a notify | customer owner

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