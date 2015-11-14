Welcome to the Drupal-GovCon-2016 wiki!

Master branch will only contain merge branches that have been tagged
Master should always work and "be pristine"

Create develop branch, and then a feature branch to do the work
Pull requests are made against develop
When develop gets to a state we want to commit, we tag and push to master

no commits directly to master or develop - all done as pull requests
develop gets updated via pull requests
master gets it updates from develop

Local repo, 
add your fork as a remote, 
the primary drupal-gov-con github as a remote, 
and acquia as a remote

you pull from the drupal-gov-con develop branch to your local develop branch
create a feature branch to work on
when finished with your feature
you push your feature branch to your forked repo
then create a pull request against drupal-gov-con develop branch
review - and then merge to develop

each time you create a feature branch, make it from a fresh pull of develop

each feature branch should be titled "issue-n-feature-name"

Download and install vagrant and ansible 
http://docs.ansible.com/ansible/intro_installation.html#latest-releases-via-pip

