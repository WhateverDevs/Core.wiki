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

You can see how to add the registry to your project on the [Setup page](https://github.com/WhateverDevs/Core/wiki#setup).