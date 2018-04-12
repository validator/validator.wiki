**Backend API Automation**


[Source Code](https://sourceAPIlabs.io/mobile/ca-api-tests)

**Information:**

The API tests are for validating the backend flows for **platform** including its interaction with other services over HTTP calls.

Tests have two suits **smoke suite** and **regression suite**

**Smoke suite:** 

This suite covers e2e runs for all service types which platform supports.The smoke suite is part of the pipeline in [ca-api-tests](https://sourceAPIlabs.io/mobile/ca-api-tests) and can be triggered manually for every push to master on [ca-api-tests](https://sourceAPIlabs.io/mobile/ca-api-tests).

**Regression Suite:** 

The regression suite runs nightly on the [ca-api-tests](https://sourceAPIlabs.io/mobile/ca-api-tests) repo. It runs at roughly around 01:00 IST. 
This suite's focus is on each api which platform team is supporting.The tests are packaged under the relevant **service API names** and contain scenarios which cover negative tests amongst other checks.
The reports are published as artifacts and can be downloaded in HTML format from the job page in gitlab. Also, the reports are integrated to **Slack channel** named **#ci_platforms_tests**.
 
**Service Test Runs:**

Each smoke and regression tests are tagged based on **service-tags** (ex: for chat service, the tag is GOCORE_CHAT), and are part of the pipeline in gitlab and triggered on every push to master for individual service. For every run, reports are published as artifacts and can be downloaded in HTML format from the job page in gitlab. Also the reports are integrated to **Slack channel** named **#ci_platforms_tests**.
 
**Services Automated:**

Authentication Service
 
Customer Owner Service 

Active Booking Service
 
Booking History Service 

SMS Notification Service

Chat Service 

Driver Feedback Service

Notification Inbox Service 

OTP Service

Push Notification Service 

Segmentation Service 

Shuffle Service 

**Pending Services:**

Conversation Service

Driver History Service 

**Features automated:**

Login

Signup

Facebook Connect

Access Tokens

POI on History/onGoing Orders

Edit Profile

Device Registration

User Details

 
 
 
 
 

