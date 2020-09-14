# Windows install with Visual Studio Code

## First Steps

* Install the latest [Visual Studio Code](https://code.visualstudio.com/download) on your device.

* When installed, open the software, and navigate to the extensions tab, search for "Prophet"

[![Image from Gyazo](https://i.gyazo.com/1d0af6043a5381c147fefa72b355ae4a.gif)](https://gyazo.com/1d0af6043a5381c147fefa72b355ae4a)

## Configuring Prophet

* The first thing you will do after installing prophet, is create a new folder inside your project's root directory

* Create a folder named **.vscode** and put these files in it:

```json
// launch.json

{

    "version": "0.1.0",

    "configurations": [

        {

            "type": "prophet",

            "request": "launch",

            "name": "SFCC"

        }

    ]

}
```

***

```

// settings.json

{

   "terminal.integrated.env.osx": {

       "SFDX_SET_CLIENT_IDS": "sfdx-vscode"

   },

   "terminal.integrated.env.linux": {

       "SFDX_SET_CLIENT_IDS": "sfdx-vscode"

   },

   "terminal.integrated.env.windows": {

       "SFDX_SET_CLIENT_IDS": "sfdx-vscode"

   }

}



```

***

* Go back to the root of your project and add this file:

```
// dw.json

{

   "hostname": "dev01-your-host.demandware.net",

   "username": "username",

   "password": "password",

   "code-version": "version1"

 }

```

* Replace the placeholders with your crendentials


## Exploring the cartridges inside Vscode

* First, make sure you followed the instructions on how to compile your project on the Eclipse page of the wiki

* If step 1 is already done, Open up your project's root folder inside vscode, you will find a "Cloud" icon on your sidebar

* Press the cloud and you should see all your cartridges show up 

[![Image from Gyazo](https://i.gyazo.com/b039b6fcddc76b188957215ddca53668.gif)](https://gyazo.com/b039b6fcddc76b188957215ddca53668)
