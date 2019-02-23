_Granite currently is not meant to enforce CSS coding style._

_After proper consideration of the options available, we will arrive at a standard. The document bellow describes some ideas we have gathered from elsewhere, and will likely change._

## Choosing a linter
We have yet to chose a CSS linting tool. Key considerations should be:
* the amount of existing community rules we can leverage.
* the amount of rule violations that can be automatically fixed.
* IDE integrations with popular choices (VS Code, Eclipse, JetBrains)

Some known options include: 
* [stylelint](https://github.com/stylelint/stylelint), active as of feb 2019
* [PHP Code Sniffer](https://github.com/squizlabs/PHP_CodeSniffer) can be used on CSS files, small amount of existing sniffs from Squiz.
* [CSS Lint](https://github.com/CSSLint/csslint), last release dec 2016

## Ideas from PHP Code Sniffer
Some CSS rules exist that we could enforce. Individual php sniffs usually specify if they can be run against CSS files as well as PHP files. The following exclusive CSS rules are also currently in our standard but are not meant to be enforced at this time as we do not know which CSS lint tool we will use.
```xml
    <rule ref="Squiz.CSS.ClassDefinitionClosingBraceSpace" />
    <rule ref="Squiz.CSS.ClassDefinitionNameSpacing" />
    <rule ref="Squiz.CSS.ClassDefinitionOpeningBraceSpace" />
    <rule ref="Squiz.CSS.ColonSpacing" />
    <rule ref="Squiz.CSS.ColourDefinition" />
    <rule ref="Squiz.CSS.DisallowMultipleStyleDefinitions" />
    <rule ref="Squiz.CSS.DuplicateClassDefinition" />
    <rule ref="Squiz.CSS.DuplicateStyleDefinition" />
    <rule ref="Squiz.CSS.EmptyClassDefinition" />
    <rule ref="Squiz.CSS.EmptyStyleDefinition" />
    <rule ref="Squiz.CSS.ForbiddenStyles" />
    <rule ref="Squiz.CSS.Indentation" />
    <rule ref="Squiz.CSS.LowercaseStyleDefinition" />
    <rule ref="Squiz.CSS.MissingColon" />
    <rule ref="Squiz.CSS.NamedColours" />
    <rule ref="Squiz.CSS.Opacity" />
    <rule ref="Squiz.CSS.SemicolonSpacing" />
    <rule ref="Squiz.CSS.ShorthandSize" />
```

## Ideas from Phabricator &ndash; Overview
This is a near verbatim copy of the [same document](https://secure.phabricator.com/book/phabcontrib/article/css_coding_standards/) from Phabricator. 

This document describes technical and style guidelines for writing CSS when applying Granite.

### Z-Indexes
You should put all `z-index` rules in `z-index.css`, and keep them sorted. The goal is to make indexes relatively manageable and reduce the escalation of the Great Z-Index War where all indexes grow without bound in an endless arms race.

### Color Variables
_(ed: could we perhaps leverage this using variables in LESS?)_

Phabricator's preprocessor provides some standard color variables. You can reference these with `{$color}`. For example:
```css
span.critical {
  color: {$red};
}
```
You can find a list of all available colors in the UIExamples application.

### Printable Rules
_(ed: this seems to be a preprocessor rule for phabricator only, we may not be able to leverage it)_
If you preface a rule with `!print`, it will be transformed into a print rule and activated when the user is printing the page or viewing a printable version of the page:
```css
!print div.menu {
  display: none;
}
```
Specifically, this directive causes two copies of the rule to be written out. The output will look something like this:
```css
.printable div.menu {
  display: none;
}

@media print {
  div.menu {
    display: none;
  }
}
```
The former will activate when users look at the printable versions of pages, by adding `__print__` to the URI. The latter will be activated in print contexts by the media query.

### Device Rules
_(ed: this section describes predefined classes used in phabricator, we may be able to leverage these by using the same conventions)_

Phabricator's environment defines several device classes which can be used to adjust behavior responsively. In particular:
```css
.device-phone {
  /* Smallest breakpoint, usually for phones. */
}

.device-tablet {
  /* Middle breakpoint, usually for tablets. */
}

.device-desktop {
  /* Largest breakpoint, usually for desktops. */
}
```
Since many rules are specific to handheld devices, the `.device` class selects either tablets or phones:
```css
.device {
  /* Phone or tablet (not desktop). */
}
```
### Image Inlining
_(ed: both Phabricator and MediaWiki have a preprocessor that does this. We should look into doing the same)_

Phabricator's CSS preprocessor automatically inlines images which are less than 32KB using `data:` URIs. This is primarily useful for gradients or textures which are small and difficult to sprite.