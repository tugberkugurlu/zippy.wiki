## Command Line Interface

#### install \<package-name\> -v|--version \<sem-ver\> -out|--outputDirectory \<output-directory\> -s|--source \<zippy-endpoint\>

```
zippy install my-foo --version 1.0.0
```

Install latest:

```
zippy install my-foo
```

#### push \<package-name\>.zip --version \<semver\> --source \<source\>

```
zippy push my-foo.zip --version 1.0.2-rc2--source http://example.com/zippy
```

Pushes to default source (whatever that is):

```
zippy push my-foo.zip --version 1.0.2-rc2
```

#### pack \<manifest-file-name\>.zippy --out|--outputDirectory \<output-path\>

```
zippy push my-foo.zippy --out ./packages
```

Out to current directory:

```
zippy push my-foo.zippy
```

## Manifest Example

```json
{
	"includedFiles": [
		"./artifacts/product/**",
		"./artifacts/licenses/*.txt"
	],
	
	"properties": [
		{ "author": "Tugberk Ugurlu" },
		{ "description": "Lorem ipsum foo bar" }
	]
}
```

## HTTP Endpoints Reference

Zippy server communicates through HTTP and exposes some endpoints for the client to be able to handle install and push functionality. The below are the available endpoints:

#### GET /packages?lookupTerm={lookupTerm}&skip={skip}&take={take}
Searches for the public packages.

#### GET /packages/{packageName}?skip={skip}&take={take}
List the versions of the specified packages.

#### GET /packages/{packageName}/{semVer}
Gets the package representation for the specified package and version in a format which is defined through `Accept` header.

#### POST /packages
Creates a package resource on the server for the content which is being sent through the request body.
