Please join our [slack group](https://cloudberry-uci.slack.com/)
# Prerequisites:
      
 * Install [IntelliJ IDEA](https://www.jetbrains.com/idea/) or [Eclipse](https://www.eclipse.org/downloads/)
 * Install [SBT](http://www.scala-sbt.org/0.13/docs/Setup.html)
 * Install [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
 * Install [`git lsf`](https://help.github.com/articles/installing-git-large-file-storage/) to transfer the large files on github
 * [Scala](http://www.scala-lang.org/)
 * [Akka Actor](http://doc.akka.io/docs/akka/current/scala/actors.html) (middleware requisite)
 * [PlayFramework](https://www.playframework.com) (front-end and JSON request requisite)
 * [AnuglarJS 1](https://docs.angularjs.org/tutorial) (optional)

# Setup the Development Environment
This section introduces how to set up cloudberry in IntelliJ IDEA or Eclipse. You can choose one of them as your development environment.

## Setup IntelliJ IDEA

### Setup JDK
If you do not have JDK 8 installed, add the address of SDK bin to IntelliJ. **File** -> **Project Structure** -> **Project Settings** -> **Project** -> **Project SDK**. You could refer to [official guideline](https://www.jetbrains.com/help/idea/2016.3/configuring-intellij-platform-plugin-sdk.html) for more details. <p align = "center"><img width="800" alt="screen shot 2017-01-22 at 10 58 30 am" src="https://cloud.githubusercontent.com/assets/19794264/22186386/c455b342-e0a9-11e6-8e9c-144f35b60e03.png"></p>

### Load Project: 
* Fork the repository to **your own namespace repository**.

* Clone your own repository into your local disk. <br>
   `git clone https://github.com/YOURACCOUNT/cloudberry.git`

* Import the cloudberry directory by **Import Project** -> `cloudberry/cloudberry`. Choose **Import project from external model** and select **SBT**. Click **Next** and **finish** to import the cloudberry project.

* Import the twittermap directory by **File** -> **New** -> **Module from Existing Sources** -> `cloudberry/examples/twittermap`. Choose **Import module from external model** and select **SBT**. Click **Next** and **finish** to import the twittermap module.

* Install Scala plugin on IntelliJ. **Preference** -> **Plugins** -> **Install JetBrain Plugins** -> **Install** -> **Restart IntelliJ** <p align = "center"><img width="800" alt="screen shot 2017-01-22 at 10 58 30 am" src="https://cloud.githubusercontent.com/assets/19794264/22185280/778bd92c-e097-11e6-89fe-a54d74b46d11.png"></p>
<p align = "center"><img width="800" height = "550" alt="screen shot 2017-01-22 at 10 58 30 am" src="https://cloud.githubusercontent.com/assets/19794264/22185281/779bc580-e097-11e6-9640-1f73437fd6c2.png"></p>
_please make sure the plugin version is on or above 2016.3.8_

* If you do not have SBT toolwindow, click on build.sbt file in IntelliJ and import project. If SBT tool window does not appear automatically, check **View** -> **Tool Windows** -> **SBT**. <p align = "center"><img width="800" alt="screen shot 2017-01-22 at 10 58 30 am" src="https://cloud.githubusercontent.com/assets/19794264/22186219/05488cc4-e0a7-11e6-9152-f7324777b0e1.png"></p>

* Open SBT toolwindow (on the right side of IDE) and press refresh button (left-up corner) to force reload sbt. <p align = "center"><img height = "300" alt="screen shot 2017-01-22 at 10 58 30 am" src="https://cloud.githubusercontent.com/assets/19794264/22186260/b83b083e-e0a7-11e6-8ff6-9834a6fbe116.png"></p>

* Run the project from command line by using `sbt "project neo" "run"`.

## Setup Eclipse
* Install Scala-IDE plugin (http://scala-ide.org/download/current.html). Make sure the version you download supports scala 2.11 (currently the latest version of the plugin is 4.5.0).

* Generate eclipse project files by running command line `sbt eclipse`.

* Go to eclipse and load projects. **File**->**Import**->**Existing Projects into Workspace**, and then set the root directory as the Cloudberry directory, and load the projects listed.
<p align = "center"><img height = "500" alt="load projects" src="https://cloud.githubusercontent.com/assets/2597546/22432886/536c8322-e6cb-11e6-9aaf-c7b0244ef15b.png"></p>


* Now wait eclipse to finish the building process. If errors happens, try to refresh the project and clean/rebuild.

# Add Remote Repository:

* Use the following lines to add remote repository:

   * _git remote add **name_of_your_remote_rep** https://github.com/ISG-ICS/cloudberry.git_
    
   * _git fetch *name_of_your_remote_rep*_
    
   * _git remote -v_
    
* If your remote rep and the origin rep are the same, use _git remote set-url origin *your_SSH*_
    
* Update you local with ISG master branch or get changes from ISG master branch: _git pull *name_of_your_remote_rep* master_

* More information is available [Here](https://help.github.com/articles/adding-a-remote/)

# GitHub workflow

## Fetch the large files from GitHub
```
git lfs pull
```

## Commit changes and pull request on GitHub
     
* Go to git command line
      
* Check modified files: _git status_. Green files are ready to be committed.
      
* Commit added files: _git commit -m "your commit message"_.
      
* Pull from ISG master to update your branch: _git pull *name_of_ISG_repo (step 2)* master_.
      
* Push commit to your branch: _git push origin *branch_name*_. 
      
* Go to your repository and click on "New Pull Request" to ISG repository.

## Handle the conflicts
Conflicts are totally normal. It means someone's previous work touched the same place as you did. Then you will need to understand their logic and decide how to accommodate the new changes.

On your local machine, you should use `git pull isg master` to merge with the most recent ISG master. (assume `isg` is the name of the `ISG/Cloudberry` remote reop).
Then in Intellj, you can use the tool `VCS -> git -> resolve conflicts` to watch the difference and pick the correct one or rewrite the local code.

This [post](https://www.jetbrains.com/help/idea/2016.3/resolving-conflicts.html) shows an example.
And [this one](https://www.git-tower.com/learn/git/ebook/en/command-line/advanced-topics/merge-conflicts).

## Start a new feature branch
Once the PR get closed, the feature branch that you were working on should never be used. To work on a new feature branch, you should checkout a new branch from the **most recent** master by the following commands.

```
git checkout master 
git pull isg master  // assume isg is the upstream repo name
git checkcout -b fix-for-issue-x // choose a good branch name.
```

# Good suggestions about writing a good PR:
https://github.com/blog/1943-how-to-write-the-perfect-pull-request

# Misc
* Install the [`Codecoverage Chrome Plugins`](https://chrome.google.com/webstore/detail/codecov-extension/keefkhehidemnokodkdkejapdgfjmijf?hl=en-US) to identify which lines haven't been tested.
* ## Some good reference:
    * [**Debug Scala in IntelliJ**](https://sebastiancarroll.github.io/2017/02/13/debugging-sbt-tasks-in-intellij.html)
    * **Learn Scala**
        * A good online book: [Programming in Scala](http://www.artima.com/pins1ed/index.html#TOC)
        * [Effective Scala](https://twitter.github.io/effectivescala/)
        * A good blog (`strongly recommend`): [The Neophyte's Guide to Scala](http://danielwestheide.com/scala/neophytes.html)
        * [Official Documentation of Scala](http://docs.scala-lang.org/)
        * [Official Documentation of Akka](http://akka.io/)
        * [Scala by Example](http://www.scala-lang.org/docu/files/ScalaByExample.pdf)
    *  **Learn Akka**
        * [Akka Stream](http://doc.akka.io/docs/akka/2.4/scala/stream/index.html)
        * [Akka Team blog](http://letitcrash.com/)