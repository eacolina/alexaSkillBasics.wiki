### Alexa Skills 101:
---


## Introduction:

Amazon Alexa is a voice recognition service that allows easy the integration of voice control to your app or device. In this repo you will learn how to develop an deploy your own Alexa Skill.


## Table of contents:

* How Alexa works
* Getting ready for development
* Creating a skill in the Developer Portal
* Creating the interaction model
* Create the AWS Lambda function (backed to process the requests made from Alexa)
* Taking it further:
  * Connecting your skill with an external API.
  * Publishing your skill to the Amazon dev portal


## Setup :
As you probably already know the Alexa engine is powered by Amazon.So in order to develop a skill you will first need to create an Amazon developer account.To do this go to the <a href = "https://developer.amazon.com"> Amazon Developer Portal </a> and sign in with your account or create a new one. You will also need an Amazon Web Service (AWS) account in order to host the Lambda function that will process the requests from Alexa.

## How Alexa works:

In order to develop an Alexa Skill we should first understand how it works:

![](https://developer.amazon.com/public/binaries/content/gallery/developerportalpublic/alexa_smart_home_ecosystem.png)

The connection between steps 1 and 2 are internally made by Amazon's API. Hence we will be working on how use data from step 2 to connected it with steps 3 and 4.


## Creating a skill in the developer portal
The first step towards creating our app is to create a Skill in the dev portal.

## Creating the interaction model

As we said before Alexa's apps are called skills.And in order to use those skills you can either open them by saying : "Alexa open _skill_" and then calling the respective functions of such skill. Or you can say "Alexa ask _skill_ _command_".
