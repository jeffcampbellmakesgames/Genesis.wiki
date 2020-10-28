# What is Genesis?
Genesis is a general-purpose, plugin-extensible code generation framework and application. It is composed of two principal components:
* A .Net Core console application `Genesis.CLI`: This acts as the code-generation runner.
* .Net Core assemblies that contain code-generation plugin classes. These assemblies reference the `Genesis.Plugin` Nuget package. 

While not tied directly to any engine, it has a first-class integration into Unity.

## Requirements
* **Min Unity Version**: 2019.4
* **Scripting Runtime**: .Net 4.X