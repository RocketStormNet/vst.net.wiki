Because the Jacobi.Vst.Interop assembly (renamed to the name of your plugin) is the first to load, it determines what CLR is loaded into the (unmanaged) host process. Although there is a way to alter the default behavior by specifying a .exe.config file for the host, that situation is not desirable.

The solution and project files of the VST.NET Code folder –containing the main assemblies- define the following build configurations. The projects that target the Clr v4 are postfixed with .Clr4 and are compatible with Visual Studio 2010. Note that the Jacobi.Vst.Interop Clr4 project does not have this extension (to keep the name of the generated assembly consistent). Instead it is identified by the new file extension for C++ projects in VS2010: “.vcxproj”.

(The managed assemblies are Jacobi.Vst.Core and Jacobi.Vst.Framework -and Jacobi.Vst.UnitTest.)

- **Any CPU (RTM)** - This configuration is used during the automated build to produce the ‘Any CPU’ managed assemblies (except the UnitTest assembly).
- **Any CPU (x86)** - This configuration will give you the ‘Any CPU’ managed assemblies and the ‘Win32’ (x86) configuration of the Jacobi.Vst.Interop assembly.
- **Any CPU (x64)** - This configuration will give you the ‘Any CPU’ managed assemblies and the x64 configuration of the Jacobi.Vst.Interop assembly.
- **x86** - This configuration will build all assemblies for x86 (Win32 for Jacobi.Vst.Interop).
- **x64** - This configuration will build all assemblies for x64.

### Build Automation

The _**‘Build’**_ folder contains some scripts that use the _MsBuild.exe_ to build the solution in various configurations. This was built to provide me with an easy way to build all the different configurations with “one click of a button”. The file _**BuildAndPackageRTM.cmd**_ is the entry point for a completely automated build for all configurations (both Clr2 and Clr4, both Debug and Release).

**Note**: that the script depends on a command line version of 7-zip to create a .zip package. The executable is checked-in in the Build folder. The complete archive (and license) can be found in the _**‘Support\External’**_ folder.