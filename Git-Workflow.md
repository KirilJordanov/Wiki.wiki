### Basic Git Workflow   

## Forking existing project
To be able to contribute to existing projects, you have to the existing project to which you should have access. Forking in GitHub happens by using the Fork button on that is shown on top of the screen when project is selected. After forking is complete, you will have forked copy of the project on your account. The original project version is usually located at http://github.com/clouway/xxxproject.git or http://github.com/clouway_incubator/xxxproject.git where the url of the forked repository will be to your account: http://github.com/yourusername/xxxproject.git.  

## Contributing to existing repository
  ```
  // checkout code from the origin 
  git clone git@github.com:yourusername/xxxproject.git 
  // add remote for pushing to the upstream 
  git remote add upstream git@github.com:clouway/xxxproject.git
 
  // create feature branch from local master
  git checkout -b feature_branch 
 
  //rebase with upstream to get latest changes 
  git fetch upstream
  git rebase upstream/master 
 
  // push local branch to origin (PR)
  git push origin feature_branch 
  
  // after changes are pushed, you can create pull request from GitHub UI by opening 
  // http://github.com/clouway/xxxproject.com
  // Note: In the future we could use tools to make it happen directly from the console
  
  // after pull request is accepted you can push your changes to upstream/master
  git push upstream feature_branch:master 
  ```
  **Remarks:** Don't forget to be up to date with the master of upstream. To sync it you can use git fetch upstream && git rebase upstream/master