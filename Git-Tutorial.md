## So you want to learn Git?
This page will walk through a high level tutorial of how to use Git and Github, with particular attention to specific basic commands relevant to most projects.

### What is Git?
Git is a widely used version control system, which enables collaboration locally, but can be scaled up across collaborators.

### Downloading Git
This tutorial will focus on downloading Git for Windows, though most MacOSX already have Git pre-installed. To start navigate to [Git for Windows](https://gitforwindows.org/), and install the latest version of Git. Note that while there are user interfaces we will focus on using a terminal based approach for Git, namely Git Bash.

### Creating a Github Account
Github is a central place to store code, which can be easily access by all members of the project. If you have not done so create a Github Account [here](https://github.com/). The main storage unit associated with Git is what's called a repository, which can be thought of as a centralized folder for a project. Repositories are considered a link between a local system and the cloud, such that local changes to the repository can be synced with the global project on Github.

### Global Git settings
Commands pushed through Git Bash will need have a username and email associated with them to push changes to Github. Open Git Bash which was installed earlier, and type the following commands:
```
git config --global user.name "FirstName LastName"
git config --global user.email "type your email for github here"
```
### Git Workflow
At a high level Git is all about maintaining the integrity of a collaborative project. That is, mistakes can easily be reversed and changes to code can be reviewed and managed. In general, workflow using Git can be described in the following steps:
1. Create or clone a repository containing the material relevant to the project
2. Make changes to code or other materials
3. Add/queue the code to be pushed to Github
4. Commit changes with a message describing the changes at a high level
5. Push changes to via individual branches to Github
6. Review changes and merge branches to the master branch
7. Repeat

### Git Commands
To operate Git you will enter commands like the one above through the Git Bash terminal. The following commands form the basics to effectively using Git:
* **git init** - This command initializes a repository. If you are starting a new project you can create an empty repository in whatever folder you are currently in by typing `git init`. Note that this should fall in the root directory. 
* **git clone**  - This command will clone an existing repository and copy it locally onto your device. For instance, if you want to copy all files from some Github page, you can simply clone the repository and it will be copied into the current directory.
* **git add** - Once you've made changes to code, using `git add` you can add/queue the changes to be pushed to Github so that others can review or use the changes. 
* **git commit** - After adding changes, `git commit` stages changes to be pushed to Github. Upon committing you will be prompted to include a short description describing the changes. This gives us a snapshot of the changes which can be reviewed later.
* **git status** - If you want to view what files are staged to be pushed, and how your current files relate to the master branch, you can use `git status` to view this.
* **git pull** - Once a repository has been created and updates are made, you can update your current local repository using the remote repository on Github.
* **git branch** - This command allows users to move between different branches/versions of the code so that changes are made separate from the master code.
* **git merge** - After the members of the group are collectively ok with changes that have been made, you can merge individual branches to the master branch using `git merge`.

#### Other helpful commands
Navigating through the terminal is often daunting, however, to use Git there's really on a few commands you need to know!
* **cd** - Displays the current directory.
* **cd FILENAME** - Entering `cd` followed by the file/folder you're trying to navigate to will move you to that file.
* **cd ..** - This will move you up a level in the directory. That is if you're in `Users/Documents/project`, entering `cd ..` will move the current directory to `Users/Documents`.
* **rm** - If you wish to delete a file, which might be hidden or not, you can delete it by entering `rm FILENAME` or if that doesn't work `rm -rf FILENAME` will force it to be deleted.
* **ls** - This command will list the files in the current working directory.

---

## Your turn!
1. Once you've setup your Github account and are ready to experiment with Git, open Git Bash and navigate to a folder you don't mind deleting stuff from later.
2. Clone the COVID project by running the following command (this step might get tricky and may require trouble shooting SSH keys, see this [link](https://help.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh) for help):
```
git clone git@github.com:ColeCampbell003/consumption-covid.git
```
3. Once you've cloned the repository, open up README.md in the text editor of your choice. Then in a new line write out something and save the file.
4. Next, in Git Bash go into the repository, then create and checkout a new branch using the following lines:
```
git branch your-name-test
git checkout your-name-test
```
or 
```
git checkout -b your-name-test
```
5. Now that you're on your own branch, add your changes to be staged:
```
git add README.md
```
6. Let's see what is ready to be pushed. Use `git status` to see what changes are added.
7. Stage the changes by committing and writing a message about what you did:
```
git commit -m "Made changes to README.md"
```
8. Now we're ready to push. 
```
git push -u origin your-name-test
```
9. If the push is successful navigate to the [project repository](https://github.com/ColeCampbell003/consumption-covid) and click on the README.md to see your changes!