Cargo uses the semantics of [semantic versioning](http://semver.org/) to choose version numbers. That is, a version number is made of three numbers (MAJOR.MINOR.PATCH) where only the major number is mandatory. For example, the following are version numbers following this convention:
  * 1
  * 1.2.0
  * 1.1

This convention is called **semantic versioning** because each of these numbers have different semantics.
* The Major version indicates when the main API of the artifact has changed. In other words, a change in Major means that the new package is not backwards compatible. For example, version 2.0 is not backwards compatible with 1.4.
* The Minor version number indicates that new functionalities or features where added but backwards compatibility is preserved. For example, version 2.1 adds new features on 2.0 and is still backwards compatible. However, someone depending on the new feature added in 2.1 may not be able to use 2.0.
* The Patch version number denotes backwards-compatible bug fixes.

While the Major number is the only mandatory, not specifying a Minor or Patch number is equivalent as a 0 (zero) value. In other words, version 2 = 2.0 = 2.0.0.

Additionally, a version can attach a label or suffix in the form MAJOR.MINOR.PATCH-SUFFIX. Suffixes add metadata to the version number to indicate an attributes that is not evident with just the numbering. Common suffixes are for example:
* RC to indicate that a version is a release candidate
* SNAPSHOT or dev to indicate that this is a development version and is subject to change
* beta to indicate that the particular version is under beta testing

And so on...

## Semantic Versioning in Cargo

Cargo uses internally the class ''SemanticVersion'' to represent a semantic version. Semantic version objects are handy to do comparisons and see if two different versions are compatible or equals.

* Get a SemanticVersion from a version String. If the semantic version is not in a correct format, a ''SemanticVersionFormatError'' is thrown.

`SemanticVersion fromString: '2.0'`

* Check if two SemanticVersion are equal

`(SemanticVersion fromString: '2.0') = (SemanticVersion fromString: '2.0')`

* Check if a SemanticVersion is bigger (newer) than another

`(SemanticVersion fromString: '2.0') > (SemanticVersion fromString: '1.9.7')`

### Development Versions
Cargo by convention identifies development versions with the 'dev' suffix. This is an important distinction because development versions can be **overwritten** in cargo. This means that somebody can release several times the same version number, even with different code, making the latest one replace the former one. This feature is meant for in-midst-of-development releases only.

* Testing if a version is development or not

`(SemanticVersion fromString: '2.0') isDevelopment ==> false`

`(SemanticVersion fromString: '2-dev') isDevelopment ==> true`