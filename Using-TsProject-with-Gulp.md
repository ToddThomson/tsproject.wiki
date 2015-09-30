# API

```
    tsproject.src( projectConfigPath: string, settings: any )
```
Where:

**projectConfigPath** is a relative directory path to the default Typescript project file named "tsconfig.json".

**projectConfigPath** is a relative path to a named Typescript project file.

# Usage
TsProject on github contains a [sample](https://github.com/ToddThomson/tsproject/tree/master/sample) to help you get started.

Here is the sample gulpfile.js from the sample:

```
var tsproject = require( 'tsproject' );
var gulp = require( 'gulp' );
gulp.task( 'build', function() {

    // path to directory of tsconfig.json provided
    tsproject.src( './src/project' )
        .pipe(gulp.dest('./build'));
    
    // path to named configuration file provided and optional settings added
    return tsproject.src( './src/project_a/myconfig.json',
               {
                   logLevel: 1,
                   compilerOptions: {
                       "target": "es5",
                       "module": "commonjs"
                   }
               } )
        .pipe( gulp.dest( './mybuild' ) );

});
```