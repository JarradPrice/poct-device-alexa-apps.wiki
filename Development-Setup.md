VSCode is the recommended IDE for this project. For basic development setup simply open the cloned project folder with Visual Studio Code.
  
## Recommended extensions
These extensions are recommended for VSCode.
* [Thunder Client](https://marketplace.visualstudio.com/items?itemName=rangav.vscode-thunder-client) - for easily making HTTP calls to your Function endpoints
* [ngrok](https://marketplace.visualstudio.com/items?itemName=philnash.ngrok-for-vscode) - for opening the local port to remote connections, enables remote calls to your locally running Function endpoints
  
## Debugging Alexa app
To run and test the Alexa skill locally follow this guide:
* https://developer.amazon.com/en-US/docs/alexa/ask-toolkit/vs-code-testing-simulator.html
  
## Debugging Function app
To debug the Function app the [Azure Functions](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions) extension is required. You can then press F5 and it will prompt to install Azure Functions Core Tools, after this the Function will run locally.
  
### Local settings file
As the Functions code makes use of application settings, for local development these must be reproduced in the local.settings.json file.  
Insert the following into the file at this path `\azure-endpoint\local.settings.json`, these values are all obtained from the Deployment steps:  
```
{
  "Values": {
    "COSMOS_DATABASE_ID": "<database-id-string>",
    "COSMOS_CONTAINER_ID": "<container-id-string>",
    "COSMOS_URI": "<uri-string>",
    "COSMOS_PRIMARY_KEY": "<primary-key-string>",
    "ALEXA_SKILL_ID": "<skill-id-string>"
  }
}
```
  
## Debugging GAS app
There is no support for locally debugging the GAS code. Instead a quick way to test changes is to implement them in the Apps Script console which provides debugging options. This can be accessed by going to the Google Sheet and then Tools > Script editor (can also be Extensions > Apps Script) in the toolbar.
  
## Static quality tests
Static quality tests using the ESLint library is setup to be easily performed on the `\spreadsheet-gas\` directory. This will analyse the JavaScript code.  
To run these tests and generate a HTML report: 
1. Open the terminal in the `\tests\quality-test\` directory
2. Run  
`npm install`
3. Next run  
`npm run lint`
4. Next  
`npm run lint-html`
5. This will create a report.html file in the `\reports\eslint\` subdirectory