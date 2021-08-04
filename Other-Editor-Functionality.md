This page covers some more random editor only functionality the Core has.

# Defining scripting defines from code

You can activate or deactivate scripting defines from code via a static class like so:

````c#
ScriptingDefines.SetDefine("DEFINE_TO_SET", true);
````