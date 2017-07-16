I've decided to use Gulp for TS compilation instead of Visual Studio tools.

The module is [`gulp-typescript`](https://www.npmjs.com/package/gulp-typescript).

For definitions I've taken [`tsd`](https://www.npmjs.com/package/tsd) by DefinitelyTyped.

Now to add, say, jquery definitions I can run
`..\node_modules\.bin\tsd install jquery:v1:index -s`
`v1` is because I have v.1.10.2 now and don't see any reason to upgrade.

To look for more definitions use

`tsd query [package name with wildcards like jquery*]`

To get info about definitions pack use

`tsd query [package name] -a browse`