## Command Line Interface

### install \<package-name\> --version  \<sem-ver\>

```
zippy install my-foo --version 1.0.0
```

Install latest:

```
zippy install my-foo
```

### push \<package-name\>.zip --source \<source\>

```
zippy push my-foo.zip --source http://example.com/zippy
```

Pushes to default source (whatever that is):

```
zippy push my-foo.zip
```

### pack \<manifest-file-name\>.zippy --out \<output-path\>

```
zippy push my-foo.zippy
```

## Manifest Example

```json
{
	"includedFiles": [
		"./artifacts/product/**",
		"./artifacts/licenses/*.txt"
	]
}
```