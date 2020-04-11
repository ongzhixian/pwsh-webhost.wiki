# Publishing notes

Notes on publishing a PowerShell module.

## Overview of publishing

To publish to a local repository, you need to register a repository first.
To register a local repository:

    Register-PSRepository -Name 'pwsh-repository' -SourceLocation 'D:\Apps\PwshRepository'

This registers a repository name 'pwsh-repository' that uses 'D:\Apps\PwshRepository' as storage location.

It might be helpful to set that repository as trusted so that PowerShell do not prompt you every time
you install a module from there:

    Set-PSRepository -Name 'pwsh-repository' -InstallationPolicy Trusted

To unregister repository:

    Unregister-PSRepository -Name 'pwsh-repository'

To publish a module to repository (.nupkg):

    Publish-Module -Path 'D:\src\github.com\ongzhixian\pwsh-webhost\WebHost' -Repository 'pwsh-repository'

To install module after its published:

    Install-Module 'WebHost' -Repository 'pwsh-repository'

To import the module for usage:

    Import-Module WebHost