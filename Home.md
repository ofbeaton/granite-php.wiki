### Goal
_GraniteLite_'s goal is to create consistency in coding style through linting. _Granite_ extends that to a minimal set of JavaDoc-style comments.

Code styles that require diligence and thought are encouraged through a code review report level that is not meant to be automatically enforced. 

Sometimes thoughtfulness would render a rule superfluous (e.g. well crafted method size and names vs JavaDoc), we opt to be more verbose as otherwise we can't enforce consistency. Given the choice of linted consistency that is a bit uglier, and hand crafted elegance, we choose linted consistency every time. 

We recognise that legacy code exists, and not everyone project can move to new language constructs as quickly as others. Our aim is to gracefully downgrade rules through configuring language versions.

Standard we are compatible with and have been heavily inspired by:
* [PSR-1](https://www.php-fig.org/psr/psr-1/) enforcement as maintained by the PHP Code Sniffer project.
* [PSR-12](https://github.com/php-fig/fig-standards/blob/master/proposed/extended-coding-style-guide.md) enforcement as maintained by the PHP Code Sniffer project.
  * We differ on concatenation operator spacing. We enforce no spaces.
* [Phabricator/Facebook's coding standard](https://secure.phabricator.com/book/phabcontrib/)

In the past we also enforced [PSR-2](https://www.php-fig.org/psr/psr-2/) but have replaced it with [PSR-12](https://github.com/php-fig/fig-standards/blob/master/proposed/extended-coding-style-guide.md).