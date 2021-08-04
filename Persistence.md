Similar to the [serialization](https://github.com/WhateverDevs/Core/wiki/Serialization), we have the bar bones of a
persistence system to save data to a persistent storage. This is generic so it could be a local file, a cloud or others.

# Overview

A persister is just an implementation
of [IPersister](https://github.com/WhateverDevs/Core/blob/master/Runtime/Persistence/IPersister.cs), which just has two
methods to save and load the data. Just as with [serialization](https://github.com/WhateverDevs/Core/wiki/Serialization)
, we need a way to also use this on editor time, so
the [PersisterScriptable](https://github.com/WhateverDevs/Core/blob/master/Runtime/Persistence/PersisterScriptable.cs)
class provides the abstract functionality for creating an scriptable that can be referenced on editor.

# Practical example

We already have implemented a persister that saves the data as a json to a local file.
The [JsonFilePersister](https://github.com/WhateverDevs/Core/blob/master/Runtime/Persistence/JsonFilePersister.cs) receives
an injection of
the [JsonSerializer](https://github.com/WhateverDevs/Core/blob/master/Runtime/Serialization/JsonSerializer.cs) and saves
and loads the data as json files.

## Using the json local file persister

The [JsonFilePersisterScriptable](https://github.com/WhateverDevs/Core/blob/master/Runtime/Persistence/JsonFilePersisterScriptable.cs)
that can be created with Create/WhateverDevs/Persistence/JsonFile can be used for referencing the persister on editor
time. It needs a reference to
a [JsonSerializerScriptable](https://github.com/WhateverDevs/Core/blob/master/Runtime/Serialization/JsonSerializerScriptable.cs)
.

To use it on runtime, you can reference the JsonPersisterInstaller asset on your ProjectContext, which will inject the
json serializer into the persister. You can then use other installers to inject the persister where needed like the following example.

````c#
Container.Bind<IPersister>()
                     .To<JsonFilePersister>()
                     .AsCached()
                     .WhenInjectedInto<YourClass>()
                     .Lazy();
````