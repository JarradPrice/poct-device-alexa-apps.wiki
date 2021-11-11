# Introduction
This Alexa Skill is developed using an external Google Sheet with the aid of Google Apps Script. The endpoint for the skill is hosted using Microsoft's severless functions, Azure Functions with a Cosmos DB also utilized.

## System Architecture
The design makes use of four platforms:
* GitHub
* Amazon
* Azure
* Google

[[/images/system-architecture.png]]

### GitHub
This platform is responsible for storing the codebase. Each of the other platforms' code is contained within one GitHub repository. Having one repository makes it easier to manage each 
platform's code and provides a central location for updating documentation and monitoring updates. The foremost leading advantage that GitHub provides is its relatively new auto 
deployment solution, GitHub Actions. This tool automates the software workflows for deployment of the system components, whenever any of a platform's code is updated by a Git 
commit the Actions workflow runs and deploys the new code.  

### Amazon
Amazon’s voice assistant was chosen as the platform of choice and as such Amazon hosts the Alexa skill which parses user questions. Amazon provides helpful tools for managing a skill outside of the online developer console, these have proved essential for the GitHub CI/CD management of the skill.  

### Azure
Microsoft’s Azure platform serves as the host for the endpoint and database solutions. The Azure platform features strong scalability and a subscription model that charges based on how  much it is used, ideal for this project.  

### Google
Google Sheets acts as the user-friendly interface for end users to update the questions and responses easily without having to touch any actual code. This sheet is dependent on Google's scripting tool, Google Apps Script which provides the necessary functionality to export questions to the Azure skill code and responses to the Cosmos DB. It also has features for creating skill betas and creating merge requests for the GitHub repository.  
