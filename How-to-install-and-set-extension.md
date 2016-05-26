#This wiki helps you to install the extension step by step.

##Install

###Marketplace
You could install it by MS Marketplace directly. Follow steps:

1. Open the command window(Ctrl+P)
2. Input **ext install poshi** and wait until **The POSHI Support ** entry displays(depends on your network quality).
3. Click the **Install Extension** button on the right site of entry.
4. Wait several seconds, when Extension installs successfully, vs code will prompt you to restart.

###Local
You could also install it by the local way, as long as you have .vsix file. You could find it in repo root directory or download it from the local store mirror, eg: nas-1/temp/lyon.wu/POSHI(only for CNQA).

1. Drag it to the vs code directly.
2. Wait several seconds, when Extension installs successfully, vs code will prompt you to restart.

## Set Property

When you finish installing, you need to set some properties before you start using it. Here are some scenarios:
### only one repo
It means you only have one Liferay portal repo, you need to process ``checkout`` first to get the source code of different branches

In this scenario, you only need to set the global property. The settings overwrite all settings in default.

1. File > Preferences > User settings
2. Add setting code block to the settings.json and save it.
3. Restart vs code.

### multiple repos
It means you have multiple Liferay portal repos, you don't need to process ``checkout`` fisrt, you only need to enter directory directly to get the source code.

In this scenario, you need to set multiple properties according to the different directory. The settings overwrite all settings in default and in global level.

1. File > Preferences > Workspace settings
2. All setting code block to the settings.json and save it.
3. Restart vs code.

### setting code block
For Win
```
{
    // The absolute project path of Liferay Portal.
    "poshi.liferay.home": "C:\\liferay\\portal\\portal-6210",

    // The relative project path of POSHI.
    "poshi.project.home": "\\portal-web\\test\\functional\\com\\liferay\\portalweb"
}
```

For Mac/Linux
```
{
    // The absolute project path of Liferay Portal.
    "poshi.liferay.home": "/home/lyon/liferay/portal/portal-6210",

    // The relative project path of POSHI.
    "poshi.project.home": "/portal-web/test/functional/com/liferay/portalweb"
}
```

Then you could enjoy it when you open the file with poshi ext(.testcase, .macro, .function and .path).