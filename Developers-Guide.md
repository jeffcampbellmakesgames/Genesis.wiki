## For Developers

Adding code generation capabilities to your game or library can help to:
* Automate creation of boilerplate, repetitive code files.
* Reduce creation of bugs from manually writing or copying and pasting repetitive scripts.
* Add to or extend APIs based on user code-base.

Genesis enables you to add code-generation to any game or library by offering:
* A multi-stage code-generation process with a fine degree of control
* Exposing several plugin types for integrating customized logic

## Genesis Architecture
The process for generating code in Genesis is pretty straightforward. Starting a code generation run will walk through the following stages:

![Genesis Architecture Flow](https://github.com/jeffcampbellmakesgames/Genesis/blob/develop/Images/GenesisArchitecture.png)

* **Setup** 
	* All plugin types are discovered via reflection and:
		* If they implement `ICacheable` are assigned a shared cache between all other `ICacheable` plugins
		* If they implement `IConfigurable` they are assigned the `GenesisSettings` instance for this run.
* **Code Generation**
	* All `IPreProcessor` plugins execute.
	* All `IDataProvider` plugins are executed and return a set of zero or more `CodeGeneratorData` instances. 
	* All `ICodeGenerator` plugins are passed the superset of `CodeGeneratorData` derives instances and return a set of zero or more `CodeGenFile` instances representing a code-generated file.
	* All `IPostProcessor` plugins are passed the superset of all `CodeGenFile` instances and execute their logic.

## Best Practices

### Filtering Types for Reflection

The types a `DataProvider` can inspect can be limited to a subset by taking advantage of the `AssembliesConfig`. This enables a plugin to limit types inspected to only those from certain assemblies.

This feature can be used by implementing `IConfigurable` and use `AssembliesConfig` to acquire these user settings for which assemblies should be searched via reflection if enabled. `ReflectionTools` is a great example of a utility class that can then be used in a `IDataProvider` to limit reflection search scope to only the assemblies the user has specified.