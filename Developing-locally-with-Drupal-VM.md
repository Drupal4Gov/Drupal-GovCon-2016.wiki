# Mac
## 1 - Download and install vagrant
1. [Install Vagrant](https://github.com/geerlingguy/drupal-vm#1---install-vagrant)

## 2 - Build the Virtual Machine
1. [Follow steps to get the latest code of our repo](https://github.com/Drupal4Gov/Drupal-GovCon-2016/wiki#how-to-setup-your-local-environment)
1. Inside box/ folder, make copies of both of the `example.*` files, and modify for any local changes required. We've already changed some items in the example config for our project.<br>`cd box/; cp example.drupal.make.yml drupal.make.yml; cp example.config.yml config.yml`
1. (If you have Ansible installed on Mac/Linux) Run:<br>`sudo ansible-galaxy install -r provisioning/requirements.yml --force`
1. Run vagrant up and watch the magic (the first time you run this it may take a while to download the Ubuntu 14.04 box)<br>`vagrant up`

# Windows
TODO (in the meantime: http://docs.drupalvm.com/en/latest/other/windows/ )

# Linux
TODO

# References
[1](#ref1) - [DrupalVM Documentation](http://docs.drupalvm.com/en/latest/)

[2](#ref2) - [DrupalVM Quick Start Guide](https://github.com/geerlingguy/drupal-vm#quick-start-guide)
