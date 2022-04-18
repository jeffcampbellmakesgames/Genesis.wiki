## Overview
With Genesis v2, code generation plugins are written as classes in .Net Core assemblies that are loaded by the `Genesis.CLI` application.
This tutorial walks through how to create a new code generation plugin step by step.

### Steps
* Create a new .Net Core Assembly Project targeting 3.1.X.

<a href="https://imgur.com/I8Tna3X"><img src="https://i.imgur.com/I8Tna3X.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/3XoAyhU"><img src="https://i.imgur.com/3XoAyhU.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/KQWfUlU"><img src="https://i.imgur.com/KQWfUlU.png" title="source: imgur.com" /></a>

* Add the `Genesis.Plugin` Nuget package to your project.

<a href="https://imgur.com/iAKEfhP"><img src="https://i.imgur.com/iAKEfhP.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/OKk8I4f"><img src="https://i.imgur.com/OKk8I4f.png" title="source: imgur.com" /></a>

* Create a new class `ExampleCodeGeneratorPlugin`. Add the following file contents below.

```csharp
using Genesis.Plugin;

namespace HelloWorldPlugin
{
    /// <summary>
    /// An example code generation plugin that creates a single output class file.
    /// </summary>
    public class ExampleCodeGeneratorPlugin : ICodeGenerator
    {
        /// <inheritdoc />
        public string Name => nameof(ExampleCodeGeneratorPlugin);

        /// <inheritdoc />
        public int Priority => 0;

        /// <inheritdoc />
        public bool RunInDryMode => true;

        private string EXAMPLE_FILE_CONTENTS =
@"
public class ExamplePluginOutputClass { }
";

        /// <inheritdoc />
        public CodeGenFile[] Generate(CodeGeneratorData[] data)
        {
            return new CodeGenFile[]
            {
                new CodeGenFile(
                    "ExamplePluginOutputClass.cs",
                    EXAMPLE_FILE_CONTENTS,
                    Name)
            };
        }
    }
}
```

* Build the project and copy the contents of the `bin` folder to a new folder in the `Plugins` folder of your `GenesisCLI` installation.
* Add the new plugin to your genesis config by either:
    * If using Unity, you can update your `GenesisSettings` asset to include your new config by selecting the `Auto Import` button on the inspector OR.
    * Generate a new Genesis config by opening the command line to the `GenesisCLI` installation folder and entering `dotnet genesis.cli.dll config create` OR.
    * Opening an existing genesis config and add the full type name (including namespace) of your `HelloWorldPlugin` to the `value` entry of the key-value-pairs with keys `Genesis.PreProcessors` and `Genesis.AllPreProcessors`.

**Redacted Example Json**
```
{
  "keyValuePairs": [
    {
      "key": "Genesis.CodeGenerators",
      "value": "HelloWorldPlugin.ExampleCodeGeneratorPlugin"
    },
    {
      "key": "Genesis.CodeGenerators",
      "value": "HelloWorldPlugin.ExampleCodeGeneratorPlugin"
    }
  ]
}
```

Done! From this point on when running code generation your new `ExampleCodeGeneratorPlugin ` should also execute.
