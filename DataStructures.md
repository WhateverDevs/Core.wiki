# Overview

Our Core implements several data structures that are mostly focused in easing data management in the Unity inspector.

# Serializable dictionary

[This class](https://github.com/WhateverDevs/Core/blob/master/Runtime/DataStructures/SerializableDictionary.cs) does
exactly as it sounds. It's a dictionary that you can access on the inspector and Unity serializes. It can accept any
serializable class as parameters.

# Object pair

[This class](https://github.com/WhateverDevs/Core/blob/master/Runtime/DataStructures/ObjectPair.cs) is used internally
by the Serializable dictionary, but it may be a useful fallback in some cases Odin doesn't paint correctly the
references inside this kind of dictionaries. You can implement a `List<ObjectPair<K,V>>` as an alternative to the
dictionary.

# Data library

[This class](https://github.com/WhateverDevs/Core/blob/master/Runtime/DataStructures/DataLibrary.cs) is an abstract base
to easily create scriptable objects to store lists of items within the assets folder. The structures
at [Rendering](https://github.com/WhateverDevs/Core/wiki/Rendering) are an example usage.

# Tag

This is [a struct](https://github.com/WhateverDevs/Core/blob/master/Runtime/DataStructures/Tag.cs) to the used to
reference a tag in the inspector without having to
use [Unity's attribute](https://docs.unity3d.com/ScriptReference/EditorGUILayout.TagField.html). This is useful when the
tag is inside a list of a dictionary, where the attribute doesn't work. It gets implicitly casted to a string, so you
won't have any issues working with it.

# Position data

[A struct](https://github.com/WhateverDevs/Core/blob/master/Runtime/DataStructures/PositionData.cs) to store a position
and a rotation. It features a custom drawer that first asks you to select a mesh and a material to display that position
and rotation on the scene.

![](Images/DataStructure/PositionMesh.png)

Afterwards, you can use the handles and the mesh to correctly setup the position and rotation you want.

![](Images/DataStructure/Position.png)

This structure is extremely useful, for example, to store a position and rotation in a scriptable object.

