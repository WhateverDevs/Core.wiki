We provide the bare bones for implementing serializers and easily injecting them where needed. This usually, but not
necessarily works very tightly with the persistence system.

# Overview

All you need to do to implement a serializer is implementing the [ISerializer](https://github.com/WhateverDevs/Core/blob/master/Runtime/Serialization/ISerializer.cs) interface for a specific generic type the
serializer will translate to and from. Once you are done, you are good to go. That serializer can be injected anywhere
where a ISerializer for that type is used, no matter if it is within the WhateverDev's systems or your own.

There is a small catch. This ISerializer implementation is easy to be injected, but you may want to use them on editor
time in some cases. We provide the [SerializerScriptable](https://github.com/WhateverDevs/Core/blob/master/Runtime/Serialization/SerializerScriptable.cs) class for that purpose. Inherit from it with an scriptable and
you can reference it in your editor time logic.

# Practical example

The Core already has an ISerializer implementation for json strings, which we use both as an example and as a serializer
for other systems.

As you can see, the [JsonSerializer](https://github.com/WhateverDevs/Core/blob/master/Runtime/Serialization/JsonSerializer.cs) class is an implementation of ISerializer for strings that just wraps Unity's json
parser.

We then have the [JsonSerializerScriptable](https://github.com/WhateverDevs/Core/blob/master/Runtime/Serialization/JsonSerializerScriptable.cs), that we can use for editor referencing.

## Using the json serializer

To use the json serializer on editor, just create one with Create/WhateverDevs/Serializers/Json and reference it where
needed.

To use the json serializer on runtime. Add a reference to ISerializer<string> where you need it and tell Extenject to
inject it.

````c#
[Inject]
public ISerializer<string> Serializer;
````

Then create an installer that tells Extenject to inject it into that class from cache in lazy mode.

````c#
Container.Bind<ISerializer<string>>()
                     .To<JsonSerializer>()
                     .AsCached()
                     .WhenInjectedInto<YourClass>()
                     .Lazy();
````

> We inject it as cached instead of as singleton since we will probably will need to create several installers for it to inject it in the classes we need and we can't use the singleton for that.

That's it, you can now use the Json Serializer anywhere in your project.