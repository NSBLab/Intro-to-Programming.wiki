# Backing Up Your Code using git and GitHub

Git is a version control management system. In short, it helps you avoid this: 

![](https://phdcomics.com/comics/archive/phd101212s.gif)

It helps you keep track of changes to your files and prevents you making files like `script_final.m`, `script_FINAL_2.m`, `script_FINAL_FINAL.m`. This is **super** important as we change files all the time and things break! Git provides you an easy way to travel back in time and revive your code from the grave. For each project that you work on, you can set up git so that it 'tracks changes' within that project. Git is a free protocol for saving file changes, developed by Linus Torvalds (the maker of Linux).

GitHub is a freemium service offered by Microsoft to host your git projects (aka _repositories_ or _repos_) online. Note that the free product is likely to cover all of your (and the lab's) needs. This offers a service for you to back up all your git projects to the cloud. If you spill coffee on your laptop, your code will be saved in the cloud. As an example, you can check out the lab GitHub pages ([newer page](https://github.com/nsblab)) ([older page](https://github.com/bmhlab)), or an example of a personal page [here](https://github.com/stuartJO).

Note the main differences between git and GitHub. They are often used closely together, but they are slightly different. 
```
git is the free, open source protocol that is used to track changes in your code.
GitHub is the freemium service operated by Microsoft for saving your git projects onto the cloud.
``` 

## Getting Set Up and Introduced to git and GitHub
We recommend installing git on your local machine. It will take ~30-60 mins to set up, but provides many advantages.
1. It allows you to download code to run for your own personal uses. 
2. It allows you to run/test code on your local device (e.g. when MASSIVE is down).
3. It familiarises you with coding best practices. 
4. It allows you test your code in multiple runtime environments, making it easier to share code with colleagues and collaborators. 
5. It helps transfer code from MASSIVE to your personal device. 
6. It helps you back up your own personal files. 

# You should complete the excellent course by Monash Data Fluency here: [https://monashdatafluency.github.io/git-tutorial/](https://monashdatafluency.github.io/git-tutorial/).

## Changes to the course
As is often the case, there are a few changes to using git on MASSIVE. You can follow the instructions for Linux, but you do not have to install git. Instead, it can be accessed by opening terminal, and then running `module load git` and pressing `Enter`/`Return` (you can instead press the `tab` key twice to choose a particular version of git, but generally this is not required).

We suggest that you also install git on your local machine. You can also download the [GitHub Desktop GUI](https://desktop.github.com/) on your local machine. 

The other major change we suggest is related to 'Setup SSH Key' in the 'Installation' section. Instead of using that section, you can set up a Personal Access Token as described below.

Other than those few changes mentioned above, you should complete that tutorial. Then you should be ready to start saving and backing up your code with git and GitHub!

## Using Personal Access Tokens for GitHub
The easiest way to use git and GitHub are through the terminal. However, GitHub no longer uses passwords - instead, they use _Personal Access Tokens_. You can read about them [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens). We recommend creating a ['classic' personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic) - generally, fine-grained tokens are not necessary at this stage (in 2023). 

# Further Usage
## Creating new git repos 
- If you have already written code: navigate to the top folder in your project, open terminal, (use `module load git` if needed), and then use `git init` - it's that easy!
- You should also back these up (publicly or privately) on GitHub. Log in to your GitHub page, to to the top right --> your repositories --> new repository. Then follow their instructions for creating a new repo from scratch, or for uploading code you have already written.


## Typical Workflow
A reminder for some of the keys commands that you will often use. Consider using all of theses commands, in this order: 
```
git push
git status
git add .
git commit -m "YOUR MESSAGE HERE"
git push
git status
git log
```

## Cheat Sheet 
Have a look at the different areas of the git workflow here: 
[https://ndpsoftware.com/git-cheatsheet.html#loc=index;](https://ndpsoftware.com/git-cheatsheet.html#loc=index;)

## Advanced techniques 
Once you start using git a few times, you'll start to have more and more questions about it. What do all of those commands above do? How do I manage different branches? Why doesn't someone else's code download properly? You can start by watching this fantastic video: [https://www.youtube.com/watch?v=hZS96dwKvt0](https://www.youtube.com/watch?v=hZS96dwKvt0).
