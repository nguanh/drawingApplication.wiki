- Create new Project in Gitlab
- Setup git on local machine

```shell
sudo apt-get install git
git config --global user.name "Anh Tuan Nguyen Phu"
git config --global user.email "anhng254@student.liu.se"
```
- Create ssh key

```shell
ssh-keygen -t rsa -C "anhng254@student.liu.se"
cat ~/.ssh/id_rsa.pub
```
-   copy all content even the email
- copy key
- In Gitlab open "Profile Settings"-->"SSH Keys"
- Create new Key and paste Key

- Using Git
Go to Gitlab and choose project
Use SSH link to project, which is git@gitlab.ida.liu.se:anhng254/TDDD272016_project.git
cd to Folder to clone Project
```shell
cd Test
git clone git@gitlab.ida.liu.se:anhng254/TDDD272016_project.git
```