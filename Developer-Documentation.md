This page contains information for development in the initial stages. This document will be updated in subsequent releases.

### Environment
For ease of use, we will use GitHub Codespaces for the development of this project.
* Go to [https://github.com/cwpugh/CS690-StreamTrackerProject](https://github.com/cwpugh/CS690-StreamTrackerProject)
* The main branch is protected. To continue development, create a new branch that will be eventually merged into the main branch. For more information, please see [https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-and-deleting-branches-within-your-repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-and-deleting-branches-within-your-repository)
* Select the new branch and create a new code space using the Code button.

### Running the Application from Codespaces
* Open a new terminal
* Enter `cd StreamTrackerProject/StreamTracker`
* Enter `dotnet run`

### Current Modules in the Program
* Program.cs - Main program code
* ConsoleUI.cs - Code for running the user interface
* FileSaver.cs - Code for saving files so that lists persist
* ProgramsMgt.cs - Code for managing the programs (movies/shows)
* StreamingServiceMgt.cs - Code for managing streaming services
* WhatsNextMgt.cs - Code for managing the next shows to watch
* Helper.cs - Code containing helper functions

### Running Unit Tests from Codespaces
* Open a new terminal
* Enter `cd StreamTrackerProject`
* Enter `dotnet test` 

