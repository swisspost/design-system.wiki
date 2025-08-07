# How to set up the Design System Repository on your local device

No matter if you just joined the team or you only need to set up a new computer, the following instructions should guide you trough step by step.

First things first...
We assume that you work as a developer in Swiss Post's IT department and that you have received a Windows device with local administrator privileges.
If this is not the case, you must first order these privileges (and [join the Swiss Post](https://post.ch/jobs) 📯). You can order them trough the Swiss Post's internal IT-Shop. The Link to the shop can be found in the Post-Web (intranet).

To make sure, you can work with our code and access the Swiss Post Design System repository, you need to prepare your local device. Follow the steps below, to set up everything...

If you need help with any of the following steps, ask one of the Design System core team developers for help.<br>
You can find their names in the footer section on our [Design System Documentation](https://design-system.post.ch/) page.

## Set up the Swiss Post proxy server

At Swiss Post we use a proxy server, which needs to be configured before you can start setting up your system.
1. Go to the Swiss Post internal IT-wiki site.
2. Click into the search field in the header.
3. Enter the term `How to set up PX Proxy` and set the filter **Space** to `Development Platform` (if you can't find it, you might have to ask for access to that space).<br>
   The wanted link should now be displayed as first search result.
4. Follow the steps on the page.

## Set up your IDE

1. Install a coding client<br>
   :star: **We recommend [Visual Studio Code](https://code.visualstudio.com/)**

   You are free to install any other coding client, as long as it can follow our [contributing guidelines](https://github.com/swisspost/design-system/blob/main/CONTRIBUTING.md).<br>
   Important tools it must support: `editorconfig`, `prettier`, `eslint`, etc.

2. Install a git client<br>
   :star: **We recommend [Github Desktop](https://desktop.github.com/download/) or [Fork](https://git-fork.com/)**

## Access the Swiss Post Design System repository

The Swiss Post Design System repository lives on [Github](https://github.com/swisspost/design-system), under the Swiss Post Open Source space. It's a public repository, so anybody can see it, fork it, open pull-requests, etc.

To get write access to the repository, you need a Github account. You can either use your private account or create a Swiss Post specific account (using your work e-mail address). Just keep in mind that everyone can see your comments, your commits, how you act and what you do within the repository.

1.  Create or update your Github Account<br>
    :star: **We recommend to use a private account, as you might want to use your post specific account for the Swiss Post Enterprise space (for example to access copilot) and you'll keep your commit history if you move on.**<br>
    :star: **We recommend to use your full name in your profile (instead of a nickname nobody associates with you) and an appropriate profile picture**<br>
2.  As soon as your account exists, let one of your co-workers know about it, so she/he can give you access to the repository.
3.  When your account has been granted access to the repository, you can set up your git client:

    <table><tr><td><details>
     <summary>Set up Github Desktop</summary>

    1.  Open Github Desktop
    2.  Just follow the instructions to login to Github with your account.
    3.  Click on **«Clone a repository form the Internet...»** on the right.

       <img src="https://github.com/user-attachments/assets/0b957067-e839-456a-8348-57e08d4eeef4" alt="Github Desktop - Let's get started!" width="600"/>

    4.  Define the **«Local path»** so it points to `C:\work\swisspost\design-system`.<br>
        You may need to create those folders first.

    5.  Choose `swisspost/design-system` within the **«GitHub.com»** tab.

       <img src="https://github.com/user-attachments/assets/fa58a11f-3338-4d56-9b01-39411f6c5f64" alt="Github Desktop - Clone a repository" width="600"/>

    6.  You should now have a local copy of the repository on your hard drive and can start working with it.
    </details></td></tr></table>
    
    <table><tr><td><details>
     <summary>Set up Fork</summary>

    7.  Open Fork
    8.  Go to **«File»** -> **«Preferences»**
    9.  Go to tab **«General»** and set everything like in the image below.

          <img src="https://github.com/user-attachments/assets/6f44559e-8716-489b-90f8-b5e054be0cd8" alt="Fork - Preferences General" width="500"/>

    10. Go to tab **«Git»** and enter your account data.

        <img src="https://github.com/user-attachments/assets/26c6fd42-5d2e-4a7e-be52-a3b6109e7801" alt="Fork - Preferences Git" width="500"/>

    11. Go to [Swiss Post Design System repository](http://github.com/swisspost/design-system).
    12. Open the **«Code»** dropdown and copy the **«HTTPS»** git url.

        <img src="https://github.com/user-attachments/assets/be22ffcf-6d3b-416c-921d-281d398d1876" alt="Github - Swiss Post Design System repository" width="600"/>

    13. Go back to Fork
    14. Go to **«File»** -> **«Clone»** and set up everything like in the image below and click on **«Clone»**

    <img src="https://github.com/user-attachments/assets/a6abba68-b496-4d61-9731-f2269e3a565a" alt="Fork - Clone" width="500"/>

    15. You should now have a local copy of the repository on your hard drive and can start working with it.
    </details></td></tr></table>

## Install and configure NodeJS and Package Managers

At Swiss Post, we often have to switch between projects that depend on different NodeJs versions and Package Managers. For this reason, it is important that we install NodeJs in such a way that we can switch from one version to another at any time. That's why we need a Node Version Manager.<br>
:star: **We recommend [NVM-Windows](https://github.com/coreybutler/nvm-windows)**

First, however, we need to make sure to clean up your system from existing NodeJs installations and you also need to uninstall all existing Package Managers.

1. Uninstall all your local NodeJS installations and custom Package Managers (pnpm, yarn).
2. Make sure all shells (cmd, bash, powershell, etc.) are closed
3. Go to [NVM Releases](https://github.com/coreybutler/nvm-windows/releases) and download the latest `nvm-setup.zip` file.
4. Open the Zip file and execute the installer.
5. Open a shell, navigate to the Design System repository root folder (e.g. `C:\work\swisspost\design-system`)<br>
   run: `nvm`<br>
   You should see the installed version and a **«how to use it»** message.
6. run: `nvm list`<br>
   You should see a message like **«No installations recognised»**.
7. run: `nvm install lts` to install the latest long-time-support version of NodeJS.
8. run: `nvm use lts` to activate the before installed NodeJS version.
9. run: `node -v`<br>
   You should see the node version.
10. Now we need to enable the experimental tool called [Corepack](https://nodejs.org/api/corepack.html), which is shipped together with NodeJS since version 16 (and was also backported to NodeJS v14). It allows us to install the wanted Package Manager specified within the field `packageManager` in a **«package.json»** file.<br>
    run: `corepack enable`
11. Now you can start installing the dependencies in our repository using `pnpm`.<br>
    Notice: We have not installed `pnpm` so far, but thanks to `Corepack`, this is not necessary.<br>
    run: `pnpm bootstrap`<br>
    You should see a message like:<br>
    **«! Corepack is about to download https://registry.npmjs.org/pnpm/-/pnpm-9.3.0.tgz<br>
    ? Do you want to continue? [Y/n]»**.
12. enter: `y` and hit enter<br>
    This will install all dependencies and build all the packages of the repository once.
13. You're done, congrats!<br>
    You can now start your work on our repository...

## .env files
Some packages need secrets to run, for example the icons pacakge. These secrets are not checked into the repository (otherwise the whole world could see them) but are stored in .env files. There is a [`.template.env`](https://github.com/swisspost/design-system/blob/main/packages/icons/.template.env) file that holds infos about what secrets are necessary. To get the values for these variables, ask a [Design System Maintainer](https://github.com/orgs/swisspost/teams/design-system-maintainers).

## Helpful knowledge

### Working with NVM

| Action                             | command                                                                                                           |
| :--------------------------------- | :---------------------------------------------------------------------------------------------------------------- |
| Get current NodeJS version         | `nvm current`                                                                                                     |
| List installed NodeJS versions     | `nvm list` or `nvm ls`                                                                                            |
| Install a new NodeJS version       | `nvm install <version>`<br>(e.g. `nvm install 20`, `nvm install lts`, `nvm install latest` or `nvm install 20.3`) |
| Activate a different NodeJS verion | `nvm use <version>`                                                                                               |
| Uninstall a specific NodeJS verion | `nvm uninstall <version>`                                                                                         |

Visit [nvm-windows](https://github.com/coreybutler/nvm-windows) for more information.

### Working with NodeJS

| Action                | command                       |
| :-------------------- | :---------------------------- |
| Get installed version | `node --version` or `node -v` |
| Run script file       | `node path/to/script.js`      |

Visit [nodejs.org](https://nodejs.org/) for more information.

### Working with pnpm

| Action                   | command                       |
| :----------------------- | :---------------------------- |
| Get installed version    | `pnpm --version` or `pnpm -v` |
| Install all dependencies | `pnpm install` or `pnpm i`    |

Visit [pnpm.io](https://pnpm.io/) for more information.
