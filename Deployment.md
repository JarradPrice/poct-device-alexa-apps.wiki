To successfully deploy this project and enable its DevOps CICD pipeline each platform has to be set up and the correct repository secrets added. This pipeline makes use of **14!** secrets, these values are stored as repositroy secrets as to not leak potentially sensitive information from being a public repo.

We will setup the platforms in this order:
1. GitHub
2. Alexa
3. Azure
4. Google Apps Script/Sheet

## Prerequisite Accounts
These accounts are required.
* GitHub
* Amazon Developer
* Microsoft Azure
* Google

# Setup

## Github
The first step for everything is to create your own repository from this repository https://github.com/JarradPrice/poct-device-alexa-apps/generate.
As we go through each following step there will be secrets to add to your new repository. To add a secret go to the repository page in GitHub, select Settings > Secrets > Add a new secret.

## Alexa
For Alexa we need 7 secrets.
1. First we must add some "dummy" secrets, add ALEXA_ACCESS_KEY_ID and ALEXA_SECRET_ACCESS_KEY with the values of "dummy"

These two secrets would normally be retrieved from AWS when hosting using Amazon, but since this is a self-hosted skill we do not have these but we must include something as there is a bug in the current ASK CLI where they must be passed even if not used.

2. Create a new custom skill https://developer.amazon.com/alexa/console/ask/create-new-skill
* Skill name - can be anything
* Primary locale – English (AU)
* Choose a model to add to your skill – Custom
* Choose a method to host your skill's backend resources – Provision your own
* Choose a template to add to your skill – Start from scratch
3. Leave the skill and in your skills list select Copy Skill ID, copy this and it becomes the ALEXA_SKILL_ID secret

The next steps require that node be installed https://nodejs.org/en/  
4. Open cmd and run the following command  
`npm install -g ask-cli`  
5. Next run  
`ask configure`  
6. This will open a new tab on your browser where you are to sign in using the same account that the Alexa skill is hosted with
7. Now we need to navigate to the cli_config in your file explorer, it should be something like:  
`C:\Users\<username>\.ask\cli_config`  
8. Navigate to that path and open with a text editor, copy the values from these keys into repo secrets:  
* access_token becomes ALEXA_ACCESS_TOKEN
* refresh_token becomes ALEXA_REFRESH_TOKEN
* vendor_id becomes ALEXA_VENDOR_ID

## Azure

## Google Apps Script/Sheet
For Google Apps Script we need 6 secrets.
1. Open [this](https://script.google.com/home/usersettings) page and enable "Google Apps Script API"
2. Open cmd and run the following command  
`npm install -g @google/clasp`  
3. Then run  
`clasp login`  
4. This will open a new tab on your browser where you are to sign in using the same account that the Google sheet is hosted with
5. Clasp will ask for Account permissions, click "Allow"
6. Next after signing in the console should output the location of the clasprc file, it should be something like:  
`C:\Users\<username>\.clasprc.json`  
7. Navigate to that path and open with a text editor, copy the values from these keys into repo secrets:  
* access_token becomes GAS_ACCESS_TOKEN
* refresh_token becomes GAS_REFRESH_TOKEN
* id_token becomes GAS_ID_TOKEN
* clientId becomes GAS_CLIENT_ID
* clientSecret becomes GAS_CLIENT_SECRET
8. To get the script ID navigate to the online Apps Script Console > Project Settings > Script ID, this becomes GAS_SCRIPT_ID

##
At the end your secrets list should look like this:
[[/images/secrets-screenshot.png]]