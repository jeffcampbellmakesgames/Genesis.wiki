## Overview
With Genesis v2, code generation plugins are written as classes implementing plugin interfaces in .Net Core assemblies. The `Genesis.Plugin` nuget packages exists to give easy access to these interfaces and other related types to extend Genesis functionality enable these assemblies to be loaded by the `Genesis.CLI` application. 

### For Unity Users
If custom configuration or parameters need be supplied to these plugins from Unity, this can be done by creating a .Net Standard Assembly using the `Genesis.Shared` Nuget package.

## Required Nuget Packages
* `Genesis.Plugin` => A .Net Core Assembly that offers access to types for implementing Genesis Plugins
* `Genesis.Shared` => A .Net 2.0 Standard Assembly that offers access to configuration types and functionality that can be used in Unity to create custom `GenesisSettings` configuration.

See this tutorial [[here|Hello World Plugin]] for practical instructions on creating custom plugins.

