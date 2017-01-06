0. Prerequisites:
       * Install [IntelliJ IDEA](https://www.jetbrains.com/idea/)

       * Install [SBT](http://www.scala-sbt.org/0.13/docs/Setup.html)

       * Install [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) if you do not have it, add the address of SDK bin to IntelliJ Project Settings-> Modules-> Dependencies-> New-> JDK

1. Load Project: 

       * Fork the repository to your own namespace repository

       * Import the project from GitHub using your branch url

       * Install Scala plugin on IntelliJ: File-> Settings -> Plugins -> Search for Scala then install it and restart IntelliJ
       * If you do not have SBT toolwindow, click on build.sbt file 

       * Open SBT toolwindow (on the right side of IDE) and press refresh button to force reload sbt.

       * Run from command line as instructed in the main page OR Run from IntelliJ and if it requires arguments, you can click on the class next to "Run button" -> "Edit configurations" -> "Program Arguments"

2. Add Remote Repository:

    * _git remote add *name_of_your_remote_rep* https://github.com/ISG-ICS/cloudberry.git_
    * _git fetch *name_of_your_remote_rep*_
    * _git remote -v_
    * if your remote rep and the origin rep are the same, use _git remote set-url origin *your_SSH*_
    * update you local with ISG master branch or get changes from ISG master branch: _git pull *name_of_your_remote_rep* master_
         
3. Commit changes and pull request on GitHub
      * Go to git command line
      * check modified files: _git status_   
      * Green files are ready to be committed
      * commit added files: _git commit -m "your commit message"_
      * pull from ISG master to update your branch: _git pull * name_of_ISG_repo (step 2) * master_
      * push commit to your branch: _git push origin * branch_name *_     
      * go to your repository and click on "New Pull Request" to ISG repository

