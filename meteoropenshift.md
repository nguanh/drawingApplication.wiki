**Setting up Meteor on Openshift** 

Change to the location where the openshift git should be created.
The gear requires the gears: DIY, MongoDB and Cron 
```shell
rhc app-create <appName> diy-0.1 mongodb-2.4 cron-1.4
clone git repo 
```
There will be a  \<appName\> folder on the location where the command was executed.
The application is available at: 
	\<appName\>-anhtuan.openshift.ida.liu.se 
Delete all the files in the <appName> folder, even hidden folders, except for the .git folder
```shell
cd ../
git clone https://github.com/tutaslabs/openshift-meteor.git pushscripts
cd pushscripts
```
copy all files from pushscripts except for .git to the \<appName> folder
Now openshift should be ready for meteor, the only thing left to do is add a meteor project. 
 
See setup.sh script in repo for automatic setup
