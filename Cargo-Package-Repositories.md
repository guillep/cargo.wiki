A cargo package repository provides access to a concrete package storage. It lists the packages and versions it stores and provides some other high level accesses like getting the latest version or the version that satisfies certain criteria. Next sections explain the kind of repositories that Cargo proposes and what are their API.

> Note: This is internal developer's documentation

## Repository Kinds

- Directory Repository.

    This kind of repository is meant to be used as a local repository in the current machine. Useful for caches or testing.

    `CGODirectoryPackageRepository newInDirectory: path`

    It accepts both strings and file references as argument.
    If the given path does not exist it will create it.
    If the given path is an already existing file it will fail with a `FileExists` exception.

    Directory repositories store versions as follows:
    - packages are represented as subdirectories of the package directory.
    - versions are represented as files containing the serialized version information, and stored inside the corresponding package subdirectory.
 
## Repositories' main API

- Get all versions of a package

    `repository versionsOf: packageName`
    It expects strings as package name.
    It returns a list of the version numbers for the specified package inside the repository. 
    If the given package does not exist in the repository it returns an empty collection.


- Get a specific version of a package

    `repository fetch: packageName version: version`
    
    It expects strings as package name and version.
    If the given package does not exist in the repository it fails with a `CGOPackageVersionNotFoundError` exception.
    If the given version does not exist in the repository it fails with a `CGOPackageVersionNotFoundError` exception.
  
    Example

    `repository fetch: 'Grease-Core' version: '1.1.13'`

- Save a package version

    `repository savePackageVersion: aPackageVersion`

    It expects a [[package version|package-version]] object as argument.
    If the stored version is a development version (see [[versions and semantic versionning|versions]]) it will be overwritten.
    Otherwise, if the version already exists and is not a development one, it will fail with a CGOPackageVersionAlreadyExistsError.