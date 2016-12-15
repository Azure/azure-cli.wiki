**(Draft / Work In Progress)**

# Pip & Curl/Wget Script
Install with `pip` or `curl`/`wget`.
+ Supports components and add/remove/update of components.
+ Each component is versioned independently.
+ For each release of any component, there will be an associated git tag.
    - e.g. `release-azure-cli-vm-0.1.0`, `release-azure-cli-storage-0.1.2`, etc.
+ When a component update is published to PyPI, it will be available immediately.
+ A *version* of the CLI has little meaning here as the CLI is componentized and each component has a version.
    - Therefore, the following will **not** work as expected ~~`pip install azure-cli==0.1.0`~~. Version 0.1.0 of the azure-cli component will be downloaded but the latest version of all other components will be installed.
+ We recommend always installing and upgrading to the latest.
+ It is still *possible* to install a specific version with pip if required:
```
# Install the CLI
pip install azure-cli
# Save the dependencies and their versions for later use
pip freeze > azure_cli_dependencies.txt
# At a future point in time, install the saved versions of all packages
pip install -r azure_cli_dependencies.txt
```

# Packaged Releases - apt-get/brew/docker

+ No support for components (i.e. what you get at install time is what you have).
+ For each packaged release, there will be an associated git tag.
    - e.g. `release-packaged-0.2.0`
+ All packaged releases for each package manager have the same release cadence and matching version numbers (example illustrated below).

| Package manager | Jan 1 release | Feb 1 release | Mar 1 release |     |
|-----------------|---------------|---------------|---------------|-----|
| apt-get         | 0.1.0         | 0.2.0         | 0.3.0         | ... |
| brew            | 0.1.0         | 0.2.0         | 0.3.0         | ... |
| docker          | 0.1.0         | 0.2.0         | 0.3.0         | ... |

+ In each packaged release, the versions of components in each package manager will match (example illustrated below).

| Package manager | azure-cli-vm | azure-cli-storage | azure-cli-network |     |
|-----------------|--------------|-------------------|-------------------|-----|
| apt-get         | 0.1.0        | 0.1.2             | 0.1.5             | ... |
| brew            | 0.1.0        | 0.1.2             | 0.1.5             | ... |
| docker          | 0.1.0        | 0.1.2             | 0.1.5             | ... |

So running `$az --version` will show the same component versions for each package manager and each packaged release.

---

# Other acquisition methods

## Windows MSI
+ An MSI will be available later for Windows.
+ This will be part of the packaged releases.
+ Currently on Windows CMD, use `pip` to install.

## pip (nightly)
+ Nightly versions of components.
+ Component support available so optional nightly components can be installed.

## Docker (automated)
+ Automatically updated each time there is a commit to master branch.
+ There is no component support as all components in the repo are included in the install.

## Developer set up
+ The very latest from the repo.
+ No component support as the CLI is in dev mode.