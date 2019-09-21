This tutorial shows how to contribute to Pharo using [Iceberg](https://github.com/pharo-vcs/iceberg.git).
For more information about Iceberg, check its wiki [in here](https://github.com/pharo-vcs/iceberg/wiki).

## Video Tutorials
A Pharo TechTalk shows the whole process for two simple issues: [TechTalk Recording](https://www.youtube.com/watch?v=90T0OSb_Fuo).

## Initial Preparation: Setting up the development environment
### Download and launch latest 8.0 pharo
The recommended way to download Pharo is to use the Pharo launcher, which you can get from http://pharo.org/web/download<p>
See [Install Pharo](Pharo-Installation)

### Fork the Pharo repository
All changes you'll do will be versioned in your own fork of the [pharo repository](https://github.com/pharo-project/pharo). Then, from your fork you'll be able to issue pull requests to pharo, where they will be reviewed, and luckily, integrated.

Go to [pharo github's repository](https://github.com/pharo-project/pharo) and click on the fork button on the top right. Yes, this means that you'll need a github account to contribute to pharo, yes.
</details>

### Initialize Iceberg - Github settings

To be able to access github from Iceberg you need to adjust some settings in your image<p>
[See Iceberg Initialization](Initialize-Iceberg---Github-communication)

## Step 1. Setting up your repository

A Pharo image comes with a pre-configured Pharo repository.
This repository will most be in state "Local Repository Missing". This means that the image does not find a pharo clone in your disk. You can have more details of it in the [Glossary](https://github.com/pharo-vcs/iceberg/wiki/Iceberg-glossary).

## Step 2: Opening an issue

The process of contributing to pharo starts by opening an issue. Please, address yourself to the [issue tracker](https://github.com/pharo-project/pharo/issues).

![](figures/issue-tracker-home.png)

Click on **New issue** and:
 - Put a title to it
 - Write a description
 - And finally click on **Submit new isue**
 
## Step 3: Work on your image and push your change

Once you have modifications in your image, it's time to push those changes to your fork and make a pull request. To do that, we enforce the following process:

 - you create a local branch for the issue
 - you issue a pull request of that issue to the main pharo development branch

### Solving the Detached Working Copy

**Detached Working Copy** means that the image commit does not correspond with the repository commit (more details of it in the [Glossary](Iceberg-glossary)). At this point, we need to synchronize both to be able to work.

![](figures/7.detached-working-copy.png)

Most of the times, the easier thing to do in this case is to just create a new branch.
If you already know which issue you'll be working on, you can create a branch using the "New branch from issue" option.
Otherwise, a nice alternative is to create a temporary branch like **temp/synch** that you can later on remove.

![](figures/8.create-new-branch.png)

## Step 4: Issue a pull request

Once you have done and commited all your work, you need to push it and create a pull request. Right click on the repository and go to the **Github plugin**.

![](figures/iceberg-github-plugin.png)

Select the option **Create pull request** and select as target branch pharo's _development_ branch.

![](figures/iceberg-pull-request.png)

And issue the pull request!

> _Pro Tip:_ If your PR fixes the issue, you can put a keyword "fixes #IssueNumber" in the description to automatically close the issue on merge.

## Step 4: Follow your pull request

If you go to github, you'll see your pull request open and that some checks are running.

![](figures/pr-checks.png)

You can click in details to go see the jenkins job validating the pull request.

## Step 5: Once your pull request is integrated

Some cleanups are required:

 - remove your branch from your fork
 - close the issue (this is done automatically if your PR contained "fixes #numberOfIssue")