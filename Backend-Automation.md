# **Backend API Automation**


[Source Code](https://sourceAPIlabs.io/mobile/ca-api-tests)

## **Information:**

The API tests are for validating the backend flows for **platform** including its interaction with other services over HTTP calls.

Tests have two suits **smoke suite** and **regression suite**

## **Smoke suite:** 

This suite covers e2e runs for all service types which platform supports.The smoke suite is part of the pipeline in [ca-api-tests](https://sourceAPIlabs.io/mobile/ca-api-tests) and can be triggered manually for every push to master on [ca-api-tests](https://sourceAPIlabs.io/mobile/ca-api-tests).

## **Regression Suite:** 

The regression suite runs nightly on the [ca-api-tests](https://sourceAPIlabs.io/mobile/ca-api-tests) repo. It runs at roughly around 01:00 IST. 

This suite's focus is on each api which platform team is supporting.The tests are packaged under the relevant **service API names** and contain scenarios which cover negative tests amongst other checks.
The reports are published as artifacts and can be downloaded in HTML format from the job page in gitlab. Also, the reports are integrated to **Slack channel** named **#ci_platforms_tests**.
 
## **Service Test Runs:**

Each smoke and regression tests are tagged based on **service-tags** (ex: for chat service, the tag is GOCORE_CHAT), and are part of the pipeline in gitlab and triggered on every push to master for individual service. For every run, reports are published as artifacts and can be downloaded in HTML format from the job page in gitlab. Also the reports are integrated to **Slack channel** named **#ci_platforms_tests**.
 
## **Services Automated:**

[Authentication Service](https://docs.google.com/document/d/1g26ZQHGp-0WrLrHgZ_iY-AYyGjUV804RCOFhSBWOQ0c/edit)
 
[Customer Owner Service](https://docs.google.com/document/d/1_NN6pA3IeOhunyQsXFRm0iJbSrjlEPZm5ZH4yAUT3DM/edit) 

[Active Booking Service](https://paper.dropbox.com/doc/Active-Booking-Service-YRDuI8kQtrZu4hxX9iPZL)
 
[Booking History Service](https://docs.google.com/document/d/1_pxhAL7Zrb2Dmh3WJY3Pba1LWBoB_boNN0l3wYqWQU4/edit#) 

[SMS Notification Service](https://docs.google.com/document/d/1nFLMgnAZQGP3RSt78W6POfUTOWtr0wrOimjDBolSE80/edit)

[Chat Service](https://docs.google.com/document/d/1jN23DTUaCU2Uyn8iw_ZIw7eW4kQRG0Z9TAWlpnwSCz8/edit) 

[Driver Feedback Service](https://docs.google.com/document/d/1U4dISfratk7IM5dN4Hs3dSM2_jVhWMBat7qzq3FTKtU/edit)

[Notification Inbox Service](https://paper.dropbox.com/doc/Notifications-Inbox-FNMqyMCyXYAbLUFLOc1wM) 

[OTP Service](https://paper.dropbox.com/doc/OTP-Service-81lqDOuxDt4bQnXQSCqYs)

[Push Notification Service](https://docs.google.com/document/d/1MxejgBBDjc3D9jGNLaqQ1aQW6m11Qtq-Vba-RvgyEkw/edit#) 

[Segmentation Service](https://docs.google.com/document/d/16haAOPyOrhqbZwIslTVH2OomIvcT_b4DbyCU1SJcKyc/edit#) 

[Shuffle Service](https://docs.google.com/document/d/1NH3sxlFxp8Stx7H-V8ylhyZVpj_thEvUE56WrIE8BKQ/edit#) 

## **Pending Services:**

Conversation Service

Driver History Service 

## **FeatureSign upmated:**

Login

Signup

Facebook Connect

Access Tokens

POI on History/onGoing Orders

Edit Profile

Device Registration

User Details

 
 
 
 
 

