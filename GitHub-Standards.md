When working with others through Github it is very important to pay attention to these standards to reduce the potential of merge conflicts and keep repos clean.

### Branch Breakdowns:
---
#### Main:
A non development branch where the current final project will be built from. Should only be pushed to by designated people and only from Pre-main.

#### Pre-main: 
The final stage of development branch where all development branches will merge into after testing has been done and approved.

#### Development Branches:
These are any branches where new features are being developed. They are branched off of pre-main and will always merge back into pre-main.

##### Note: 
*Main and Pre-Main are branches where no actual development should occur. If something is wrong in those branches, make a new branch to fix it.*

Example:

<img width="684" alt="BranchBreakdown" src="https://github.com/user-attachments/assets/e7afcd97-dc7c-4de6-900c-0f8f8e56c0b0" />

### Creating a Branch
---
Branches will be created as needed to resolve issues in the Github projects board. When creating a branch follow this structure for the best readability and understanding going forward.

##### Branch Name:
Branch name needs to relate to the issue you are fixing and should have the issue number at the end for easy matching.

##### Issue Linking:
Once the branch is created you will need to link the the issue:
1. Go to the project in the github repo
2. Click on the issue and look at its details
3. On the right side there will be a development section, select it
4. Find your branch and click the checkbox

With that the branch will be linked to the issue.

### Creating Commits
---
Having strong descriptive language when creating commits is very important for others to be able to jump into your projects and identify where an error might be occurring. 

A descriptive commit follows these rules:
1. A commits summary must explain what is inside the commit
2. If a commits content is too large to explain in a summary, paraphrase and write bullet points in the description

Example: 

<img width="180" alt="CommitExample1" src="https://github.com/user-attachments/assets/22c3f3b8-5be0-45b9-92cd-b282708c322c" />


### Pushing Changes
---

When getting ready to push your changes to pre-main you need to follow these steps to ensure that features stay intact.

Once the things below are completed. Create a pull request and determine a reviewer.
##### Squash from target branch
In your current devops branch squash and merge pre-main into your branch. Handle any merge conflicts and ensure that the features you were working on and the game overall are still working properly. 

Doing this makes sure that all changes are handled outside of the primary branch and if issues occur while trying to merge your changes it does not affect the current dev ops branch.

##### Create a pull request
Pull requests should link to the current issue the branch is focusing on while also having descriptive summaries of what the branch was working on.

###### Title:
The title will include "Closes #*Issue number*"
As long as that is included in the title of the pull request, it will be linked to the issue and will automatically move the issue to the closed tab when done.

###### Description:
The description should be a short summary of the issue to clue the reviewer into what the pull request is about and for organization purposes.

Example:

<img width="680" alt="PullRequestDescription" src="https://github.com/user-attachments/assets/32adf89d-6fb5-474e-9c13-6a2dbe4c685f" />

### Reviewing Pull Requests:
---
When reviewing a pull request you will want to confirm this list of things before approving the request. If there is an issue with this list based on the specifications of the project, feel free to adjust. At the end of the day the goal of reviewing pull requests is to ensure that broken code is not pushed into development and live branches by testing and looking over code.

Reviewing a pull request includes:
1. Testing the feature in editor/product environment
2. Looking over the new code to ensure it follows code standards and is efficient

Testing Checklist:
1. Does the new feature work as intended?
2. Does the rest of the product still work?
3. Does the product still run smoothly?

Code Standards Checklist:
1. Does it follow proper syntax?
2. Are variables descriptive?
3. Do functions have summaries?
4. Are fields labeled properly?
5. Does the code avoid redundancies?


If a pull request does not achieve one of these items select review and make it a request changes comment and alert the programmer so they can update the project.

If you have to request changes please go through the entire checklist again to ensure that something else isn't missing.

### Healthy Github Repo Practices
---
To ensure the repo stays healthy and to reduce the chance of merge conflicts communication and frequent pulling from the main development branch is important. In addition creating backups and being ready to rebuild scenes if merge conflicts could arise is important as well.

##### Pulling Frequently:
As features are added to the pre-main branch it is important for all development teams to be alert so that they can pull the changes into their dev branches. If you complete a feature, alert your team and make sure that it gets pulled.

##### Creating Prefabs:
If you and another member of your team are working in the same, script, scene, game object etc...there are much higher chances of merge conflicts occurring and you may not be able to avoid them. Communicate with those working on the same objects and scripts as you to learn what is important for their features functioning and yours to ensure that when pull requests are made you know what to keep and what to ignore while resolving requests.

If this becomes an issue, have one member of the team create prefabs and take note of what they might need to redo before pulling requests. Merge your branches and then readd your work in before pushing. This will create a version with both of your features are available.

This is not the best solution but one to keep in mind.