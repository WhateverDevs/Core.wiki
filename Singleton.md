> In 99% of the cases you won't need to use a Singleton pattern, you will fare better using Extenject's dependency injection.

# Overview

While dependency injection substitutes the Singleton pattern almost completely, there are some corner cases in which
this pattern can be extremely useful. Let's face it, most Singleton implementations on Unity are shit. Our core features
a [proper singleton implementation](https://github.com/WhateverDevs/Core/blob/master/Runtime/Common/Singleton.cs) that
features:

* Lazy autoinstantiation.
* Locking of simultaneous instantiation calls.
* Scene checking previous to instantiation to see if there is already an instance.
* Instantiation from either a new object or a prefab.
* Auto register to don't destroy on load.
* Phantom instantiation prevention on application quitting.

> Still, this implementation has one flaw. It will not prevent a non singleton constructor such as `TSingleton myTSingleton = new TSingleton();`. To prevent that, add `protected TSingleton () {}` to your singleton class.

# Usage

To use this pattern, just inherit from the Singleton class and pass the inheriting class as Generic.

````c#
public class Example : Singleton<Example>
````

The class can then be accessed from anywhere with the Instance property.

````c#
Example.Instance.WhateverYouNeed();
````