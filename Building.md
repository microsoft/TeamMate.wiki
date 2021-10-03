Open a Visual Studio Developer Command Prompt and run:

```bash
git clone https://github.com/microsoft/TeamMate.git
cd Sources
msbuild /restore:true /p:Platform=x64 /p:Configuration=Debug
```

The TeamMate executable can be found under Sources\TeamMate\bin.

MSI installers can be found under Sources\Setup\bin.