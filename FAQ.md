## Is it possible to use the reflection-based v1 Genesis?

Yes, this is still available for package use by referencing the `git` tag as part of the URL. `v1.3.0` was the last release for this version of **Genesis**. See the instructions below.

### Install via GIT URL
Using the native Unity Package Manager introduced in 2017.2, you can add this library as a package by modifying your `manifest.json` file found at `/ProjectName/Packages/manifest.json` to include it as a dependency. See the example below on how to reference it.

```
{
	"dependencies": {
		...
		"com.jeffcampbellmakesgames.genesis" : "https://github.com/jeffcampbellmakesgames/genesis.git#upm/v1.3.0",
		...
	}
}
```