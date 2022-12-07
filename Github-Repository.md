# Interact with Github
## Globe Settings
```
git config --global user.name "samuelwusong"
git config --global user.email "samuelwusong@gmail.com"
```
## Create a new repository on the command line
```
echo "# wiki-notes" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/samuelwusong/wiki-notes.git
git push -u origin main
```
## Clone a new repository on the command line
```
git clone https://github.com/samuelwusong/json-scrubber-go.git
git add go.mod
git add README.md
git add main.go
git add service/
git commit -m "initial check in"
git push origin main
```
## Mirror a repository
```
git clone --bare https://github.com/form3tech-oss/interview-accountapi.git
cd interview-accountapi.git
git lfs fetch --all
git push --mirror git@github.com:samuelwusong/Account-Mananagement.git
```
## Mirror a repository with a Github token
1. [Create a personal access token](https://docs.github.com/en/enterprise-server@3.4/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token#creating-a-personal-access-token)
2. Run the following clone command with user name and token
```
git clone --bare https://swu_mcloud:personal-access-token@github.com/MI-CAF/whi-caf-didh-services.git
cd whi-caf-didh-services.git
git lfs fetch --all
git push --mirror https://github.com/samuelwusong/caf-didh-services.git
```
3. Use the HTTPS link of the repository to clone it in Eclipse. Use the user name and personal token to access it as well
