# Welcome to the Drupal-GovCon-2016 wiki!

Master branch will only contain merge branches that have been tagged Master. Should always work and "be pristine".

# Git process overview and rules
Create develop branch, and then a feature branch to do the work
Pull requests are made against develop
When develop gets to a state we want to commit, we tag and push to master

no commits directly to master or develop - all done as pull requests
develop gets updated via pull requests
master gets it updates from develop

# How to setup your local environment
* Fork the canonical repo from https://github.com/Drupal4Gov/Drupal-GovCon-2016
* Git clone **your fork**
* [Configure the canonical repo as an upstream remote](https://help.github.com/articles/configuring-a-remote-for-a-fork/)
* Configure Acquia as another remote -- **only used for push**

# Git development steps
* Each time you are starting work, pull from the canonical drupal-gov-con develop branch to your local develop branch(git fetch upstream; git checkout develop; git merge upstream/develop)
* Create a feature branch to work in ([git flow is an excellent set of extensions/commands for managing branches](https://github.com/nvie/gitflow)), each feature branch should be titled "issue-n-feature-name"
* Do your work in Drupal and export anything to code
* When finished with your feature:
 * push your feature branch to your forked repo
 * create a pull request against drupal-gov-con develop branch
 * review - and then merge to develop

**Remember**, each time you create a feature branch, make it from a fresh pull of develop

Download and install vagrant and ansible 
http://docs.ansible.com/ansible/intro_installation.html#latest-releases-via-pip
