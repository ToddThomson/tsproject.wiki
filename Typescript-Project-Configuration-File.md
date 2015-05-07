# tsconfig.json

Starting with Typescript 1.5, the tsconfig.json file specifies the root files and the compiler options required to compile a Typescript project. Please see the Typescript [tsconfig.json](https://github.com/Microsoft/TypeScript/wiki/tsconfig.json) wiki for addition details.

TsProject extends the tsconfig.json configuration file to by adding a "bundles" property which specifies how to bundle external module source files into single components.

## Example

```
{
    "compilerOptions": {
        "module": "amd",
        "target": "es5",
        "noResolve": false,
        "declaration": true,
        "diagnostics": true
    },

    "files": [
        "index.ts",
        "page.ts",
        "common.ts",
    ],
    
    "bundles": {
        "app": {
            "files": [ "index.ts" ]
        },
        "components": {
            "files": [
                "page.ts",
                "plugin.ts"
            ],
            "config": { 
                "outDir": "./bundles"  
            }
        }
    }
}
```

## Details

```
"Bundles"": {
      "type": "object",
      "description": "Instructs the TsProject bundle compiler how to compile .ts files into bundles",
      "properties": {
        "charset": {
          "type": "string"
        },

```