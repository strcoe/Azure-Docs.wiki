## Get your code - Visual Studio 2017 
1. In Team Explorer, open up the Connect page by choosing **Projects and My Teams** then **Manage Connections**.
2. Select **Manage Connections**, then select **Connect to Project**.
3. **Note** - if you are not signed into your @microsoft.com account sign in.
4. Select "**Wipster**" in the **Connect to a Project** dialog. This will set the git repo as your master branch.
5. **Important** - set the path to your C:\Solutions\ you will need to create the Solutions folder.
6. Click clone - done.

## Setting up NPM and Components
1. Once you have cloned the repo open a CMD or Git Bash shell in administrator mode. 
2. CD into the directory where the **package.json** file is located e.g. C:\Solutions\Wip\Wip.Web.
3. Go into the **Wip.Web** folder and **shift** + **delete** the **node_modules** and **bower_components** folders.
4. Next type in the following commands "**bower cache clean**" and "**npm cache clean**".
5. Once these commands have completed type in the following "**npm install**".

## Upgrading the NPM Packages for the Emulator 
1. Open Powershell in administrator mode. 
2. Type in the following: 

* Set-ExecutionPolicy Unrestricted -Scope CurrentUser -Force 
* npm install -g npm-windows-upgrade 
* npm-windows-upgrade 

