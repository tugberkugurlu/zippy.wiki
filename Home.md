## Command Line Interface

### install \<package-name\> -v|--version \<sem-ver\> -out|--outputDirectory \<output-directory\> -s|--source \<zippy-endpoint\>

```
zippy install my-foo --version 1.0.0
```

Install latest:

```
zippy install my-foo
```

### push \<package-name\>.zip --version \<semver\> --source \<source\>

```
zippy push my-foo.zip --version 1.0.2-rc2--source http://example.com/zippy
```

Pushes to default source (whatever that is):

```
zippy push my-foo.zip --version 1.0.2-rc2
```

### pack \<manifest-file-name\>.zippy --out|--outputDirectory \<output-path\>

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