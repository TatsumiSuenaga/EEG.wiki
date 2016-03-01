# Android Studio and git

Here are some instructions as to how to use git version control with Android Studio. This assumes that you have Android Studio set up and have git installed on your computer somehow. As far as I know you don't have to do anything special with regards to the Windows GitHub application. If you're working on a Mac or Linux, you just need to have git installed.

## Cloning and importing this repository

### Cloning the repository
1. Start Android Studio, close out of any open projects (you want to have the window up that says "Welcome to Android Studio"), and click on "Check out version from version control" and then click GitHub
2. Enter your GitHub login information if you haven't already
3. Enter your master password if prompted
4. In the "clone repository" window, in the dropdown box labeled "Git Reposotory URL" select "https://github.com/urgedduke/EMG-Android-App.git". n this project it is likely you will have to rebase at some point. That article I linked to is worth a read.Pay attention to where it's being cloned to.
5. Press "Clone."

Android Studio will then clone the repository to your computer. Note that Android Studio uses HTTPS for GitHub instead of SSH, so you don't need to mess with SSH keys. 

Now the project must be imported.

### Importing the repository
1. A window will ask you if you want to import an Android Studio from the sources you just cloned. **Press no.**
2. From the "quick start" menu that you cloned the repository from, click on "Import project (Eclipse ADT, Gradle, etc.)"
3. Navigate to where the repository was just cloned, and navigate to "Bluetooth_Elicited_Brain_Simulation". Your path should look something like: .../AndroidStudioProjects/EMG-Android-App/Bluetooth_Elicited_Brain_Stimulation
4. Select "Bluetooth_Elicited_Brain_Simulation" and press OK.
5. Android Studio will complain about paths not matching up. This isn't a problem. Click OK.
6. When Android Studio opens, in the upper right it will say something about an unregistered VCS root. Press "add root." Otherwise VCS within Android Studio will not work.
7. On the left click "Project". You will see the project directory under "app". Make sure you are in the "Android" view.

All the code that we will write will go under app/java/com.example.grant.bluetooth_elicited_brain_simulation.main.

### Build the project 
Make sure that you imported the project correctly.

1. Go to Build -> Make Project.
2. Wait for Gradle to finish. It shouldn't take more than a few seconds.
3. If you did everything correctly, you should see no errors and the words "Gradle build finished" at the bottom of your screen. If you had any problems, the best thing to do is to start this whole process over again.

## Using VCS in Android Studio
Everything you could ever need for version control is under the VCS tab on the top of the screen. When you create a new file Android will ask if you want to automatically add it to version control. Click "yes" to make your life easier.

### GitHub workflow and Android Studio
[The GitHub workflow](https://guides.github.com/introduction/flow/index.html), generally, is 1. create a branch from master, 2. commit a bunch of changes to that branch, 3. open a pull request, 4. review code, 5. deploy, 6. merge. To do that in Android Studio:

1. To create a branch, go to VCS -> git -> Branches, or click on the little area in the bottom right part of your screen that says "Git: master" and click New Branch. Name that branch.
2.  Make some changes and commit those changes. To commit a change, go to VCS -> Commit Changes. Press "Commit" once you have typed a message. Optionally, if this is the last commit you want to make before pushing, select "Commit and Push". To push separately, go to VCS -> Git -> Push.

Since you can't open a pull request in Android Studio, that has to be done on this site. In fact, the rest of those steps can and should be done on this site.

### Misc

To get the latest version of a branch, master or otherwise, go to VCS -> Update Project. That will fetch the latest version of a branch. Note that to get the latest version of that branch you have to be on that branch. To see what branch you're on, look in the lower right corner where it says "Git: <branch>". This is also where you can switch between branches.

Note that branches are "checked out." Android Studio keeps track of local branches and remote branches. You always work on local branches, and to work on a remote branch, it must be checked out as a local branch.

To [rebase](https://www.atlassian.com/git/tutorials/merging-vs-rebasing/conceptual-overview) your branch, go to VCS -> Git -> Rebase and select the commit you wish to rebase to. Given how many people are working on this project it is likely you will have to rebase at some point. That article I linked to is worth a read.