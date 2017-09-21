# Basic Project Workflow
All projects should start off from delegation of tasks. For example, if you're working on code for NIRV, you might have been delegated a task to complete the drive code module. You should follow the next steps in the process to work on the project. Please note that this tutorial will be using the drive code task for the NIRV project as an example. Actual tasks and projects could vary, so just apply it to your specific project or task.
1. Open up the Github Desktop Application

[[Images/GithubDesktopApp.JPG]]

2. Navigate to the repository where your project is kept and click the "Sync" button to sync your repository. Syncing is a good habit to get into every time you open up your Github Desktop Application so you know you're working off of the most recent version of the code.

[[Images/WorkOnRepo.JPG]]

3. Create a branch by clicking in the top left hand corner next to the word "master". This allows you to create a branch that contains a copy of everything that was in the "master" branch. This way if something there's always a complete "working" version of the code kept safely in the "master" branch. 

[[Images/CreateBranch.JPG]]

4. After creating the branch, you can start working on the code. You can pull up the code by clicking on the settings symbol (looks like a gear) below the close button on the top right corner.

[[Images/Settings.JPG]]

5. When you're done working on the code, save your work and go back to the Github Desktop Application. Navigate over to your project repository (Ex: NIRVSoftware if you're working on NIRV code) and click on the "Changes" tab which will bring up a list of changes you've made to each code file. For this example, changes were made to the TankDrive Module.

6. Provide a summary name and description of what has been done in the respective text boxes as indicated above.

7. Click the "Commit to [insert branch name here]" button where you will save your changes to the branch you're working on (This example shows the master branch, never work off of master unless authorized).

[[Images/Commit.JPG]]

8. After committing your work, make sure to sync your branch by clicking the "Sync" button on the right hand corner (hopefully at this point you know where to find it and understand you will be using it a lot).

9. Now that you've completed the syncing process, you will want to test your code possibly with the programming lead around to make sure that it works.

10. After the testing step, you should make a "Pull Request" (located at the top left to the left of the "Settings" button. It will ask you to add in a description for the pull request, but this is optional depending on the situation (i.e the programming lead knows what the request is for or there aren't a lot of ongoing requests). Pull requests allow you to ask the Programming Lead for permission to merge your branch into the master branch to make your changes permanent in the current working version of the code. This is typically where the lead will check the changes that you made and either merge the branch into the master branch or delete the request.

[[Images/PullRequest.JPG]]

Congratulations! You have now gone through how to properly work on code for the NIU Robotics Club. For more information about general Github usage, functions, and concepts, please refer to the list of links under the [Github Tutorials section](https://github.com/NIURobotics/libraries/wiki#github-tutorials) on the home page. If you have any questions or concerns, please talk with Jayson Shiau, creator of these Github Tutorials.