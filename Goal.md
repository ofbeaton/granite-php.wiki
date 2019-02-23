GraniteLite's goal is to create consistency in coding style through linting. Granite extends that to a minimal set of JavaDoc-style comments.

Code styles that require diligence and thought are encouraged through a code review report level that is not meant to be automatically enforced. 

Sometimes thoughtfulness would render a rule superfluous (e.g. well crafted method size and names) we opt to be verbose as otherwise we can't enforce consistency. Given the choice of linted consistency that is a bit uglier, and hand crafted elegance, the linted consistency wins every time. 

We recognise that legacy code exists, and not everyone can move to new language constructs as quickly as others. We aim to gracefully downgrade rules through language version specifications.

We like have been heavily inspired by:
* The PSR coding standards ([PSR-1](https://www.php-fig.org/psr/psr-1/), [PSR-2](https://www.php-fig.org/psr/psr-2/), [PSR-12](https://github.com/php-fig/fig-standards/blob/master/proposed/extended-coding-style-guide.md))
* Facebook's coding standard as [documented and modified by Phabricator](https://secure.phabricator.com/book/phabcontrib/)
