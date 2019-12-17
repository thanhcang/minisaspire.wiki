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
- Restfull Apis

### Follow
<img src="https://www.plantuml.com/plantuml/img/VP71YiCm34Jl_eevjeVq4qgNlIvxAFG3l8cS618fo0ebVx-ssvHIIYycZ3Hlnl4fcLTRfj6vtIKHR23uUHvZwoqAx-4Joc3lN3uLJTCSxy9NDqL-5XoB4KOA1WceOmSq-5RACExXmNJ5aZcl-YYU4KHlG-8EbOKxKsC_LEXby_v8dyDDaDPaD5NjJBDV9sAhf7AJWdtGNbctqjdtAnR3MgFX_sGnv9zYIofB3yhRFIRgIWajoLjgr0-EG5JtEWf1itbhV8qse1KszQqTdZgVycT-ddy0">]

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

### Loan
Code | Method | URL| Description | Permission | Policy
------------ | -------------|-------------| ------------- | ------------- | -------------
L1 | GET  | loans/{UserUUID} | get all loans of user| admin, user| User only get loans is activation
L2 | GET  | loans/{loanUUID} | get a loan details | admin, user | User only get owner and it is activation
L3 | POST | loans | create a new loan | admin | 
L4 | PUT  | loans/{loanUUID}/activation | activation a loan| admin | 
L5 | DELETE | loans/{loanUUID} | delete a loan | admin | only delete loan have status is draft

### Repayments
Code | Method | URL| Description | Permission | Policy
------------ | -------------|-------------| ------------- | ------------- | -------------
RP1 | PUT | repayments/{repayUUID} | User pay by periodic time  | user | Loan is activation and it is not pay yet