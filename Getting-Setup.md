# Installing Git

**Mac** users just install Xcode and run the command git from the terminal.
**Windows** users download the installation exe from https://git-scm.com/downloads
**Linux** users (Debian) apt-get install git

# Cloning the Project

open up a terminal

Navigate to the directory you wish to keep the source 
for example /Users/dan/eclipse-workspace

next run the following command
 git clone https://github.com/dfoulkes/libraryManagementSystem.git

lets navigate into the directory created by git:
cd libraryManagementSystem

now that we’ve cloned the repo we will want to create a branch todo our work on:  

**git checkout -b <yourName>**

run **git status** to ensure you’re on the correct branch.

Your now ready to start work.

# Setup in Eclipse

## Step 1.
  First in Eclipse go to **File -> Import**

## Step 2.
  choose Existing Project into Workspace
  ![import to workspace image](https://raw.githubusercontent.com/dfoulkes/libraryManagementSystem/master/wiki/images/importProject.png)

## Step 3.
Choose the project we checked out from GitHub (LibraryManagementSystem)
![select root project](https://raw.githubusercontent.com/dfoulkes/libraryManagementSystem/master/wiki/images/selectProjectRoot.png)

## Step 4.
Click finish to complete the import