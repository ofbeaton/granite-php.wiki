_Granite currently is not meant to enforce Javascript coding style._

_After proper consideration of the options available, we will arrive at a standard. The document bellow describes some ideas we have gathered from elsewhere, and will likely change._

## Choosing a linter
We have yet to chose a JS linting tool. Key considerations should be:
* the amount of existing community rules we can leverage.
* the amount of rule violations that can be automatically fixed.
* IDE integrations with popular choices (VS Code, Eclipse, JetBrains)

Some known options include: 
* [ESLint](https://github.com/eslint/eslint), active as of feb 2019
* [JSHint](https://github.com/jshint/jshint), used by Squizz, active as of feb 2019
* [Douglas Crockford's JSLint](https://github.com/douglascrockford/JSLint), active as of feb 2019
* [Typescript's TSLint](https://github.com/palantir/tslint), [migrating to ESLint](https://medium.com/palantir/tslint-in-2019-1a144c2317a9) as of feb 2019
* [PHP Code Sniffer](https://github.com/squizlabs/PHP_CodeSniffer) can be used on JS files, small amount of existing sniffs from Squiz.

## Ideas from PHP Code Sniffer
Some Javascript rules exist that we could enforce. Individual sniffs usually specify if they can be run against JS files as well as PHP files.

## Ideas from Phabricator &ndash; Overview
This is a near verbatim copy of the [same document](https://secure.phabricator.com/book/phabcontrib/article/js_coding_standards/) from Phabricator. 