# Install Node.js 
### Download Node.js 11.15.0 from the box https://ibm.ent.box.com/folder/162245898863 and install it. It can also be got from https://nodejs.org/download/release/v11.15.0/
After installation, run the following command from a command window and it should show Node and NPM at version 11.15.0 and 6.7.0
```
node -v
v11.15.0
npm -v
6.7.0
```
# Install GIT client if not yet
### GIT client can be found in the box https://ibm.ent.box.com/folder/162245898863
### Check ...\Users\your.id\.ssh\id_rsa and generate a RSA key pair if not exist. The key can not be locked by a password
The detailed set up instruction can be found at the following page https://github.com/MI-Merge-Global/whi-hybrid-framework#generate-the-ssh-keys-in-eclipse-for-git
### Upload the RSA public key to Githus so that SSH can be used by Git client 
# Create .nmprc file
### Check UI project out of Github
### Copy file `.npmrc_jenkins` to create a new file `.npmrc`
### Go to the [CR UI Jenkins build page](https://whijenkins.products.network.internal:31930/job/WHI/job/WH-Imaging_Github_Org_Scanner/job/whi-cr-ui/job/master/) and open the latest build log.
Look for the string `token_var` and use its value to replace the string `REPLACE_ME` in the file `.npmrc`.
# Update UI web server configuration
Local UI web server is configured to connect to the backend development environment by default. The `host` and `port` need to be set so that it can find the correct UI services pods. 
### Update file proxy.devcluster.json` to point to the right running UI services pod. The following one is an example.
```
    "host": "cr-ui-services-cruitest.whi-openshift-dev1-0b75760e30a12a6a5f686044987e00a0-0000.upi.containers.appdomain.cloud",
    "port": "80",
``` 
The `Authorization` contains a JWT token which may need to be refreshed if there is a UAI change. Reach out to UAI team for a new JWT.
### UI project can also connects to a mock backend server. To use the mock backend server, update file `serverConfig.json` and change the `proxyFile` to `proxy.mock.json` as shown in the following example.
```
    "proxyFile": "proxy.mock.json"
```
The mock server itself can be started in another command window by running the following command in `...\test\mock` folder
```
node mock
```
# Install common Node modules 
### In a command window and run the following command
```
npm install
```
The command should complete successfully without error.
### Check the UI project on the file system it should now contain two new folders called `node_modules` and `uif_modules`
# Install UIF modules and start UI web server
### In a command window and run the following command
```
npx gulp pull
```
The command should complete successfully without error.
### When the message `webpack is watching for changes` is displayed, open a browser with the following URL 
```
http://localhost:8500/cr/
```
The UI should come up with the worklist populated.
### Don't rerun `npx gulp pull` since it may download some modules and break the local environment. Run `npx gulp` is restarting server is needed. 
# Pick up a new UIF
The UIF version is controlled by configuration file `uif.config.json`. For instance, the following configuration points to UIF 2.0.99 and Utils 1.6.0
```
    "Version": "2.0.99",
    "Repository": "default",
    "Utils": {
        "Version": "1.6.0"
    },
```
### Update the version number to the proper ones.
### Delete the folder `build`, `uif_modules` and `node_modules`
### Reinstall Node modules as instructed in https://github.com/MI-Clinical-Review/clinical_review/wiki/Set-UI-project-local-environment#install-common-node-modules
### Reinstall UIF modules and start web server as instructed in https://github.com/MI-Clinical-Review/clinical_review/wiki/Set-UI-project-local-environment#install-uif-modules-and-start-ui-web-server
# Shut down and restart without changing UIF
When local change is made, the UI web server sometimes needs to be restarted to pick up the change. 
### Press `CTL + c` to stop the running web server
### Run the following command to pick up the local change and restart server
```
npx gulp
```


# UIF repository
https://github.com/UIF-Modules/devlopment
https://github.com/wh-t4/ui-framework
### Additional information on `.npmrc` can be found at https://github.com/Watson-Health/Watson-Health.github.ibm.com/blob/master/docs/getting-started/developers/npm-module.html



