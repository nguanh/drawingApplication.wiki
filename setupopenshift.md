Install Openshift on Ubuntu:
Get all required packages
```shell
-  sudo apt-get install git
-  sudo apt-get install ruby-full
-  sudo apt-get install rubygems
```
Install the openshift CLI to access the LIU openshift server
from the Terminal
```shell
sudo gem install rhc
```

Setup rhc for liu Server.
Choose a domain name so that the gear/app can be accesses with
**\<Gear Name>-\<Domain Name>.openshift.ida.liu.se**
```shell
rhc setup --server openshift.ida.liu.se
```
Login with LIU Id
Follow instructions of Setup Wizard