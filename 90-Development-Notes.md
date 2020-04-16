# Development Notes

To develop and publish a PowerShell module that can be published to a PowerShell repository and imported from elsewhere for reuse.

Using PowerShell Core 7.0 as development platform.

Target PowerShell repository is [PowerShell Gallery](https://www.powershellgallery.com/)

## Module components

A module is made up of four basic components:

1. Some sort of code file - usually either a PowerShell script or a managed cmdlet assembly.

2. Anything else that the above code file may need, such as additional assemblies, help files, or scripts.

3. A manifest file that describes the above files, as well as stores metadata such as author and versioning information.

4. A directory that contains all of the above content, and is located where PowerShell can reasonably find it.

All of these components are optional.  
You can mix-and-match different components to compose a module.

So a module can be:

1. (technically) only a script stored in a .psm1 file.
2. a manifest file (which is used mainly for organizational purposes).
3. a script that dynamically creates a module, and as such doesn't actually need a directory to store anything in.

## Module types

1. Script modules  

    1. a file (.psm1) that contains any valid Windows PowerShell code
    2. (optional) use a manifest file to include other resources in your module
    3. needs to be saved in a folder that PowerShell can discover (PowerShell module path)

2. Binary modules

    1. a .NET Framework assembly (.dll) that contains compiled code
    2. for sharing cmdlets, providers, snap-ins
    3. faster than script modules in general
    4. (optional) use a manifest file to include other resources in your module
    5. needs to be saved in a folder that PowerShell can discover (PowerShell module path)

3. Manifest modules

    1. uses a manifest file to describe all of its components
    2. doesn't have any sort of core assembly or script  
    (Formally, a manifest module leaves the ModuleToProcess or RootModule element of the manifest empty.)
    3. can be use as a convenient way to package up resources that other modules will use

4. Dynamic modules

    1. A dynamic module is a module that is not loaded from, or saved to, a file.
    2. created dynamically by a script, using the New-Module cmdlet
    3.  intended to be short-lived
    4. cannot be accessed by the Get-Module cmdlet.

## Module manifest

A module manifest is a .psd1 file that contains a hash table.
The keys and values in the hash table do the following things:

1. Describe the contents and attributes of the module.
2. Define the prerequisites.
3. Determine how the components are processed.

Manifests are not required for a module. 
Modules can reference:

1. script files (.ps1), 
2. script module files (.psm1), 
3. manifest files (.psd1), 
4. formatting and type files (.ps1xml), 
5. cmdlet and provider assemblies (.dll), 
6. resource files, 
7. Help files, 
8. localization files, 
9. or any other type of file or resource that is bundled as part of the module. 

For an internationalized script, the module folder also contains a set of message catalog files. 
If you add a manifest file to the module folder, you can reference the multiple files as a single unit by referencing the manifest.

The manifest itself describes the following categories of information:

1. Metadata about the module, such as the module version number, the author, and the description.

2. Prerequisites needed to import the module, such as the Windows PowerShell version, the common language runtime (CLR) version, and the required modules.

3. Processing directives, such as the scripts, formats, and types to process.

4. Restrictions on the members of the module to export, such as the aliases, functions, variables, and cmdlets to export.
