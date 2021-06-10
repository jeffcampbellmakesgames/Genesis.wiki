## Best Practices

### Filtering Types

The types a `DataProvider` can inspect can be limited to a subset by taking advantage of the `AssembliesConfig`. This enables a plugin to limit types inspected to only those from certain assemblies.

This feature can be used by implementing `IConfigurable` and use `AssembliesConfig` to acquire the config settings for which assemblies should be searched if enabled.

**Example Implementation**
```csharp
/// <inheritdoc />
public CodeGeneratorData[] GetData()
{
	var codeGenData = new List<CodeGeneratorData>();
	var filteredTypeSymbols =
		_assembliesConfig.FilterTypeSymbols(_memoryCache.GetNamedTypeSymbols());
	codeGenData.AddRange(GetFactoryCodeGeneratorData(filteredTypeSymbols));
	codeGenData.AddRange(GetFactoryEnumCodeGeneratorData(filteredTypeSymbols));

	return codeGenData.ToArray();
}
```