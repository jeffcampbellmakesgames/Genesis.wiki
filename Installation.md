## Installing Genesis

### Import Package
Using this library in your project can be done in three ways:

#### Install via OpenUPM
The package is available on the [openupm registry](https://openupm.com/). It's recommended to install it via [openupm-cli](https://github.com/openupm/openupm-cli).

```
openupm add com.jeffcampbellmakesgames.Genesis
```

#### Install via GIT URL
Using the native Unity Package Manager introduced in 2017.2, you can add this library as a package by modifying your `manifest.json` file found at `/ProjectName/Packages/manifest.json` to include it as a dependency. See the example below on how to reference it.

```
{
	"dependencies": {
		...
		"com.jeffcampbellmakesgames.genesis" : "https://github.com/jeffcampbellmakesgames/genesis.git#release/stable",
		...
	}
}
```


You will need to have Git installed and available in your system's PATH.

#### Install via classic `.UnityPackage`
The latest release can be found [here](https://github.com/jeffcampbellmakesgames/Genesis/releases) as a UnityPackage file that can be downloaded and imported directly into your project's Assets folder.

### Configure Genesis Project Settings

In order for Unity to find the `Genesis.CLI` CLI executable for code-generation, we need to configure the Genesis project settings. Open up the project settings at `Edit -> Project Settings`.

<a href="https://imgur.com/FguJWVI"><img src="https://i.imgur.com/FguJWVI.png" title="source: imgur.com" /></a>

1. Set the `Installation Folder` to the path of the extracted `Genesis.CLI` executable. Once this is done, Click the `Update Genesis CLI` button. This will extract the `Genesis.CLI` executable and dependencies to that folder.
2. If any `PluginInstallerConfigs` are present, click the `Install or Update All Plugins` button.

#### Genesis.CLI application
Code generation is executed by a .Net Core console app `Genesis.CLI`. Each Genesis release contains the most up-to-date version of this application in a zip file named `Genesis.CLI.zip` located in the `External` folder. The contents of this zip file are extracted to your installation directory specified in the Project Settings for Genesis when clicking the `Update Genesis.CLI` button. This enables the Unity project to locate and execute code generation using this console app.

On subsequent updates of the Genesis package, a new version of this CLI will be included in that zip and whenever scripts are reloaded if the existing installation is out of date with the package version a prompt will request to perform this update step. If code generation is attempted with an out of date installation, this will be halted and  a console warning about this issue will be sent to the console instead until the installation is updated.

### Next Steps
To continue with Genesis usage, see [here](https://github.com/jeffcampbellmakesgames/Genesis/wiki/Usage).