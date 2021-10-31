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
For Azure we are to setup a Cosmos database and a Function app.  
### Cosmos DB  
1. Create a new database in the Azure portal https://portal.azure.com/#create/Microsoft.DocumentDB  
2. Click 'Create' for the 'Core (SQL) - Recommended' API
3. Step through the creation process, these options are up to you  
4. Once the deployment is complete go to the new database page    
5. Next click the 'Data Explorer' tab  
6. Click 'New Container'  
7. Add the needed information  
* Set database id as alexa-response-database
* Set container id as responses
* set partition key as /id
* Other options are up to you
8. Next go to the 'Keys' tab
9. Copy these values  
* URI
* PRIMARY KEY
  
### Function
1. Create a new function app in the Azure portal https://portal.azure.com/#create/Microsoft.FunctionApp  
* Runtime Stack: .NET  
* Version: 3.1  
* Other options are up to you  
  
Next we need to setup some application settings for the Function app.
1. Once the deployment is complete go to the new Function page  
2. Go to the 'Configuration' tab  
3. Add these as new application settings  
* COSMOS_DATABASE_ID with value alexa-response-database  
* COSMOS_CONTAINER_ID with value responses  
* COSMOS_URI with value of the copied URI before  
* COSMOS_PRIMARY_KEY with value of the copied PRIMARY KEY before
  
Lastly we need to add the publish profile as a GitHub secret.  
1. Go to the 'Deployment Center' tab  
2. Click 'Manage publish profile'
3. Click 'Download publish profile'  
4. Open this file in a text editor and copy its contents  
5. Add this as a secret to GitHub with the name AZURE_PUBLISH_PROFILE
  
## Google 
The Google technology used for this project is their spreadsheet service Google Sheets and their scripting platform Google Apps Script for providing the extra functionality in the Sheet.
### Google Sheet
These steps are to get the Google Sheet for easily managing the Alexa Skill.
1. Open [this](https://docs.google.com/spreadsheets/d/1-el-S50zTPPoS5H0NTstLvtrbgpkdUm7r8N9_8uhlu8/edit?usp=sharing) link which will take you to the already formatted Sheet
2. Click File > Make a copy  
  
Completing setup of the sheet involves filling the fields in the 'CONFIG' page as shown in the image below.  
[[/images/config-sheet-page-screenshot.png]]
1. Open [this](https://github.com/settings/tokens/new?scopes=repo) page to create a new personal access token  
**NOTE: You can set the expiration date to whatever you want but note down the date as when the token expires the Google Sheet will stop functioning correctly**  
2. Copy the created token and paste it into the 'Token" field in the Configuration Sheet
3. Now to fill the other GitHub variables:
* Owner is the GitHub username of the account hosting the repository
* Repo is the name of the repository
* Username is the GitHub username of the account which generated the access token
* Token was created in step 1.
* Branch is the name of the branch to commit to (by default 'dev')
* Commit email is the email of the GitHub account which generated the access token  

The final step is to enable the Google Apps Script and export answers. This is required as database entries are not included in the repository template.
1. Click EXPORT TOOLS > Export Answers
2. Click Continue, Google will say that it hasn't verified the app, click Advanced > Go to SheetsManagementServices (unsafe)
3. Google will display the required permissions click "Allow"  
**NOTE: The code that the Apps Script is running can be verified at any time by going to Tools > Script editor in the Sheet**   
4. Again click EXPORT TOOLS > Export Answers and a sidebar will pop up. Use the Answers sheet to add entries to the database

### Google Apps Script
These steps are not neccessary for the functioning of the system but enable automatic deployment workflow for developing the Sheet behind code scripts. For Google Apps Script we need 6 secrets.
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
8. To get the script ID navigate to the Google Sheet and click Tools > Script editor then in the sidebar click Project Settings > Script ID > Copy, this becomes GAS_SCRIPT_ID  

##
At the end your secrets list should look like this:
[[/images/secrets-screenshot.png]]

## Final Steps
Navigate to the Actions screen for the repository. 
1. Click "Build and deploy dotnet core app to Azure Function App - azure-endpoint" in the list of workflows. Click "Run workflow", "Run workflow"
2. Click "Push Google Apps Script code to script ID - spreadsheet-gas" in the list of workflows. Click "Run workflow", "Run workflow"
3. Click "Alexa Skill Beta - create, start, update, and invite emails" in the list of workflows. Click "Run workflow", enter the email to send link to in "Tester email" input field then "Run workflow"
4. Optionally click "Alexa Skill Submit - test, deploy, and submit Skill" in the list of workflows. Click "Run workflow", "Run workflow"
  
If any of these workflow runs fail, click on it to see if you can discern the reason in the error logs. When in doubt re-insert relevant repositroy secrets and redo steps for workflow targeted platform.