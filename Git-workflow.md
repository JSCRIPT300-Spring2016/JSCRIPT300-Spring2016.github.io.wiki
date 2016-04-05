Workflow for using github to submit homework and final project

  1. Start by navigating to the assignment repository. For example, https://github.com/JSCRIPT300-Spring2016/Module_1
  2. Fork the repository by clicking the "Fork" button in the upper, right-hand corner.
  3. If you're asked where you want to fork the repository to, select your github account.
  4. You should now be in the newly created repository: <your_username>/Module_1, which is an exact copy of the original repo.
  5. Find the url for the repository (should be right next to the HTTPS dropdown). You can either select and copy the url, or you can click the "copy to clipboard" button right next to it. 
  6. Clone the repository to where you want to work on it locally. For example, you can create a folder/directory for git-repos, navigate to the folder, and use the following command:
  git clone https://github.com/JSCRIPT300-Spring2016/Module_1
  7. git clone will create a new directory matching the repository name, git initialize it, add git push and pull remotes named "origin" for your github repository, then do a git pull that will copy the repo files locally. 
  8. make whatever changes you wish to make to the repository locally.
  9. stage your changes by doing a git add:

    `git add .`

     or

    `git add <filename>`

  10. commit your changes:
     git commit filename
     then fill out commit message, type :wq and enter
     or
     git commit -m filename 'commit message'
  11. push your changes to your github repo that you cloned from:
     git push origin master
  12. initiate a pull request by clicking the "New pull request" button from your github repo. The "base" fork should be the original assignment repository, and the "head" fork should be your fork of that repository. 
  13. after verifying the "base" and "head" forks, click the "Create pull request" button.