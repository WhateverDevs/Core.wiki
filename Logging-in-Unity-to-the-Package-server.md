## This information is only relevant to WhateverDevs members.


***

Most of the packages are public, but we use some third party paid packages that we keep in a private server, you'll need to login to the server for Unity to be able to access them.

# Download Node

The first step ins installing node on your computer from [http://nodejs.org/en/](https://nodejs.org/en/).

# Log in to the server

_If you don't have an account on the sever or don't have access to the packages contact @varguiniano_

Next, you need to open a terminal anywhere and login to the server using npm with the following command:

`npm login --registry=http://upm.rodrigovarga.com`

You will be asked for your username, password and email on the server.

# Get the auth token

Logging in to the server will have created an auth token. Copy it from the file `C:\Users\YourUser\.npmrc`.

![](Images/AuthToken.png)

# Save the token for Unity

Create or edit the file `C:\Users\YourUser\.upmconfig.toml` and add the following:

```
[npmAuth."http://upm.rodrigovarga.com"]
 
 token = "YourToken"
 
 email = "YourEmail"
 
 alwaysAuth = true
```

It should look like this:

![](Images/TomlFile.png)

# Add the server to your project manifest

For Unity to find the server, you'll need to add it to custom scopes of the package manifest of the project. You can find it on Packages/Manifest.json. Here is an example of a package manifest using this server, note the custom scopes at the end:

```json
{
  "dependencies": {
    "com.unity.collab-proxy": "1.2.16",
    "com.unity.ext.nunit": "1.0.0",
    "com.unity.ide.rider": "1.1.4",
    "com.unity.ide.vscode": "1.1.4",
    "com.unity.test-framework": "1.1.11",
    "com.unity.textmeshpro": "2.0.1",
    "com.unity.timeline": "1.2.12",
    "com.unity.ugui": "1.0.0",
    "varguiniano.extendededitor": "1.0.0",
    "varguiniano.private.consolepro": "1.0.0",
    "varguiniano.private.enhancedhierarchy": "2.0.1",
    "com.unity.modules.ai": "1.0.0",
    "com.unity.modules.androidjni": "1.0.0",
    "com.unity.modules.animation": "1.0.0",
    "com.unity.modules.assetbundle": "1.0.0",
    "com.unity.modules.audio": "1.0.0",
    "com.unity.modules.cloth": "1.0.0",
    "com.unity.modules.director": "1.0.0",
    "com.unity.modules.imageconversion": "1.0.0",
    "com.unity.modules.imgui": "1.0.0",
    "com.unity.modules.jsonserialize": "1.0.0",
    "com.unity.modules.particlesystem": "1.0.0",
    "com.unity.modules.physics": "1.0.0",
    "com.unity.modules.physics2d": "1.0.0",
    "com.unity.modules.screencapture": "1.0.0",
    "com.unity.modules.terrain": "1.0.0",
    "com.unity.modules.terrainphysics": "1.0.0",
    "com.unity.modules.tilemap": "1.0.0",
    "com.unity.modules.ui": "1.0.0",
    "com.unity.modules.uielements": "1.0.0",
    "com.unity.modules.umbra": "1.0.0",
    "com.unity.modules.unityanalytics": "1.0.0",
    "com.unity.modules.unitywebrequest": "1.0.0",
    "com.unity.modules.unitywebrequestassetbundle": "1.0.0",
    "com.unity.modules.unitywebrequestaudio": "1.0.0",
    "com.unity.modules.unitywebrequesttexture": "1.0.0",
    "com.unity.modules.unitywebrequestwww": "1.0.0",
    "com.unity.modules.vehicles": "1.0.0",
    "com.unity.modules.video": "1.0.0",
    "com.unity.modules.vr": "1.0.0",
    "com.unity.modules.wind": "1.0.0",
    "com.unity.modules.xr": "1.0.0"
  },
  "scopedRegistries": [
    {
      "name": "Whatever Devs",
      "url": "http://upm.rodrigovarga.com",
      "scopes": [
        "whateverdevs",
        "varguiniano",
        "com.yasirkula"
      ]
    }
  ]
}
```