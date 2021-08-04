This page covers some more random functionality the Core has.

# App events listener

A [singleton class](https://github.com/WhateverDevs/Core/blob/master/Runtime/Common/AppEventsListener.cs) that other
non-monobehaviour classes can subscribe to to receive events like update or fixed update.

# Coroutine runner

A [singleton class](https://github.com/WhateverDevs/Core/blob/master/Runtime/Common/CoroutineRunner.cs) that other
non-monobehaviour classes can use to run coroutines.

# Initializable

A [base class](https://github.com/WhateverDevs/Core/blob/master/Runtime/Common/Initializable.cs) for systems that need a
complex initialization process. We, for example, use it for
the [Configuration Manager](https://github.com/WhateverDevs/Core/blob/master/Runtime/Configuration/ConfigurationManager.cs)
.

# Utils

This is a [static class](https://github.com/WhateverDevs/Core/blob/master/Runtime/Common/Utils.cs) with some random
methods for specific tasks.

## Extension methods

Some of the methods of the Utils class are extension methods that are called from their respective classes.

### GameObject

#### IsDontDestroyOnLoad()

Checks if a game object has the DontDestroyOnLoadFlag.

### Transform

#### SetPositionAndRotation(PositionData data)

Similar to the transform's SetPositionAndRotation method, but this one uses our own PositionData structure.

#### SetPosition(PositionData data)

Similar to the previous one but only for position.

#### SetRotation(PositionData data)

Similar to the previous one but only for rotation.

### string

#### IsNullEmptyOrWhiteSpace()

Determines if a string is null, empty or whitespace.

### List< T >

#### ShallowClone()

Shallow clones a list.

### List< Vector3 >

#### ToVector2List()

Converts a Vector3 list to a Vector2 list.

### List< Vector2 >

#### ToVector3List()

Converts a Vector2 list to a Vector3 list.

### Arrays

#### ResizeArray(int rows, int cols)

Resize an array with the given rows and columns.

## Static Methods

Non-extension methods that are called directly from this class.

### CopyFilesRecursively(DirectoryInfo source, DirectoryInfo target)

Copy the content of a directory to another.

### DeleteDirectory(string targetDir)

Wrapper for recursively deleting a directory that (almost) works around permissions and system delays.

### CloseGame()

Closes the game in a more elegant way than Alt+F4. Also works on editor.