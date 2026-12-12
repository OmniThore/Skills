# PHP standards

*Based on [PSR-12](https://www.php-fig.org/psr/psr-12/) and its successor [PER Coding Style](https://www.php-fig.org/per/coding-style/), the [PHP-FIG standards](https://www.php-fig.org/psr/), and [Symfony best practices](https://symfony.com/doc/current/best_practices.html).*

Concrete patterns (Symfony, Doctrine, PHPUnit, security config): `php-examples.md`.

## Tooling

| Purpose | Tool |
|---|---|
| Format | PHP-CS-Fixer (`@PSR12` or the newer `@PER-CS` ruleset) |
| Lint | PHPCS |
| Static analysis | PHPStan level 5+ (aim higher on new code) or Psalm |
| Tests | PHPUnit, Pest |
| Docs | PHPDoc / phpDocumentor |

## Rules

- PSR-12 / PER-CS: 4 spaces, LF, UTF-8 without BOM, omit the closing `?>`, one class per file.
- `declare(strict_types=1);` in every file; typed properties; modern PHP 8.x features (enums, `readonly`, first-class callable syntax, constructor promotion).
- Naming: PascalCase classes, camelCase methods, UPPER_SNAKE_CASE constants.
- Depend on PSR interfaces (`psr/log`, `psr/http-client`, `psr/container`) instead of concrete vendors, so implementations stay swappable.
- Inject dependencies through the constructor; avoid static access and service locators.
- Throw specific exceptions (see custom exception examples); never swallow them with an empty `catch`.

## Testing

- PHPUnit/Pest: unit suite with no I/O, plus an integration suite for repositories and HTTP.
- Run PHPStan and the test suite in CI.