# PHP 8.6 Language Features Support

Phan 6.1.0 and newer analyze PHP 8.6 code: partial function application, default values of readonly properties, `#[\Override]` on class constants, writes to properties of constant objects, and the deprecations and new functions of PHP 8.6.

## Table of Contents

1. [Requirements and Configuration](#requirements-and-configuration)
2. [Partial Function Application](#partial-function-application)
3. [Readonly Property Defaults](#readonly-property-defaults)
4. [#[\Override] on Class Constants](#override-on-class-constants)
5. [Writing to Properties of Constant Objects](#writing-to-properties-of-constant-objects)
6. [Doc Comments After Parameters](#doc-comments-after-parameters)
7. [Deprecations](#deprecations)
8. [New Functions and Classes](#new-functions-and-classes)
9. [Issue Types](#issue-types)

---

## Requirements and Configuration

- Set `target_php_version` to `'8.6'` in `.phan/config.php` (or pass `--target-php-version 8.6`). Set `minimum_target_php_version` to the oldest PHP version your code supports: Phan reports the PHP 8.6 features that older versions reject (see [Issue Types](#issue-types)).
- `phan --init` reads the `"php"` requirement of `composer.json`: `minimum_target_php_version` is the oldest version it allows and `target_php_version` the newest, but not newer than the PHP version running Phan. `"php": "^8.6"` gives `'8.6'` for both.
- Running Phan on PHP 8.6 needs php-ast 1.1.4 or newer.

<!-- demo: skip -->
```php
return [
    'target_php_version' => '8.6',
    'minimum_target_php_version' => '8.2',
    // ...
];
```

### php-ast and partial function application

php-ast 1.1.4 parses PHP 8.6 code, but it does not return the arguments of a partial function application (`f(1, ?)`): that needs AST version 130, which no php-ast release has yet. With php-ast 1.1.4, Phan re-parses the files that use partial function application to recover the arguments, with the same result. Phan uses AST version 130 automatically once a php-ast release with it is installed.

### Running Phan on an older PHP version

Run Phan on PHP 8.6 to analyze PHP 8.6 code. php-ast uses the parser of the PHP version that runs Phan, so on PHP 8.5 or older a file with partial function application is a `PhanSyntaxError` and is not analyzed. Two options:

- `--use-fallback-parser`: Phan still reports the `PhanSyntaxError`, then analyzes the file with its fallback parser, which understands PHP 8.6 syntax.
- `--force-polyfill-parser`: Phan parses every file with the fallback parser, with no `PhanSyntaxError`. This is slower, and doc comments are parsed slightly differently.

The other PHP 8.6 features in this page parse on older PHP versions, except doc comments after parameters.

---

## Partial Function Application

A call with `?` or `...` in place of arguments creates a closure instead of calling the function ([RFC](https://wiki.php.net/rfc/partial_function_application_v2)). `?` stands for one parameter and `...` for all the parameters that are left. Phan infers the signature of the closure and checks the arguments that are bound when it is created:

```php
function add3(int $a, int $b, int $c = 0): int {
    return $a + $b + $c;
}

class Point {
    public function __construct(public int $x = 0) {}

    public function scale(int $factor, string $label): string {
        return $label . ($this->x * $factor);
    }
}

function demo(Point $p): void {
    $one = add3(1, ?, 3);            // Closure(int $b): int
    echo $one('two');                // PhanTypeMismatchArgumentReal
    echo $one();                     // PhanParamTooFew

    $rest = add3(1, ...);            // Closure(int $b, int $c = 0): int
    $named = add3(c: ?, a: ?, b: 2); // Closure(int $c, int $a): int

    $scale = $p->scale(?, 'x');      // Closure(int $factor): string
    echo count($scale(2));           // PhanTypeMismatchArgumentInternalReal

    $bad = add3('x', ?);             // PhanTypeMismatchArgumentReal: bound arguments are checked
    $new = new Point(?);             // PhanInvalidNode: PHP cannot create a closure for `new`
    echo 5 |> add3(?, 1);            // The pipe operator fills the placeholder
    var_dump($rest, $named, $bad, $new);
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQBmCuA7AxgFwJYHtEAICGAJgQMwAU6iqOAJHgDQ4VXUBGDTNyOAvDgAwBKAFyNKOAN7Qc0nACcApqnizctHAGoaLDZwDc0AL7RoyADZ4AzhZwAFTB0kycYeC1PouCFBmw4A+n7I2BaosvBopC5uHqLMAB48-AISRlIyUe6eSGhYuBbIeKby5GLUsHhomLIMIbIUAOY05izypsI4tQ0SaU7SCkoqTXgtpjgAdDik1KgQ6BYAtAB8CQBUNOWVsgL6TkapXjm+BPIAtpikdhzUYO0AbvYE3U7U2PKJhCSkAIwMIAzE216QJwAHoQTgAMKmTAWZTFK4sdpMHo4eTICCYGivUgAclQAHdMDjAcDSWDbBA8IgACoATzA8gAsnMTnhUOiAIKyerwE7ySgAJXkhRRaIxWMQxRJpJl0nJNkpiBseFkeBO1MwmAAYvJ8cZngoQu8iGQfuMxmNpTLyVCYXCSsw2LFOIlBCJkc9EGr5I9eB8yMgRH98EGGCwRAAmQE26GwhQOzjsUp4JGUfUyaj5QpvXjXJZZoqkYM4uLE3RAmN2+NXDaoKrtTqIeqi9GYoJIVBTAvFKNW4HyxV0hnMiys9kQLk8vmUACSlHkKkKQpFKNYhGNnxLON+fbJ4IVVKHTJZbM53N5-NQy9MIhYmCQjxVU8v1hVb3RaIA1j7V5L8Yk-1sexKCLXd+33RU51uQp0AIAA5TBjhEGwAAkbBwApEEQTAqGQBQ2TePAMNjOEcFgKocAAAz-SiW3FABWHAAB9FnwE0iwYL4wN6clqQgN4wHQBkcEwBlVTrWQyPQUxTGsGYBPMZB5AxUxjlkFFoNkPwCF5MApkNVAGGoL0+QIIyWEIIy-22QwgA&php=86&phan=v6-dev&ast=1.1.4 "Try this example in Phan-in-Browser")

What Phan checks:
- Calls of the closure, against the parameters of the placeholders. Named placeholders become parameters in the order they are written.
- The bound arguments, when the closure is created (as for a call), including undeclared variables and too many or too few arguments.
- Uses that PHP rejects: `new Foo(?)`, a placeholder in an attribute argument, and a named placeholder for an unknown or variadic parameter (`PhanInvalidNode`).
- An unused closure, such as a statement `add3(1, ?);` (`PhanUseReturnValueCallableConvert`, with `UseReturnValuePlugin`).

`clone(?)` and `clone(...)` are partial applications of `clone`. Partial application of functions and static methods also works in constant expressions:

```php
function join2(string $a, string $b): string {
    return $a . $b;
}

class Suffix {
    const ADD_X = join2(?, 'x');    // Closure(string $a): string
}

echo (Suffix::ADD_X)(1);            // PhanTypeMismatchArgument
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQBmCuA7AxgFwJYHtEAIBWm6iATABQDOqATkQOY4AkAhgDQ6U2L0MBGAlAC521OjgDe0HFJxUApqnhVczHADpGPANzQAvtGjIANk3LkcAZXixY6AB7jJ05Nko4AggBEPAfQAaOAF58QhJSEDYAclsIvk1pHAB6BJwAYUNMckVZChEuRiZBYU5aXX1ZZAhMHFJLazsBAU8fXz5SAEZY+K7pJJwABQgmRAAVAE8wWQBZdHIAWyZUCrcqWnhZ2URUIA&php=86&phan=v6-dev&ast=1.1.4 "Try this example in Phan-in-Browser")

With a `minimum_target_php_version` older than 8.6, each partial application is reported as `PhanCompatiblePartialApplication`.

---

## Readonly Property Defaults

A readonly property can have a default value in PHP 8.6 ([RFC](https://wiki.php.net/rfc/readonly_property_defaults)). The default initializes the property, so assigning it again is an error, except once in `__clone()`:

```php
final class Settings {
    public readonly string $mode = 'strict';
    public readonly ?int $limit = null;

    public function __construct(public readonly int $id) {
        $this->mode = 'lenient';    // PhanAccessReadOnlyPropertyMultipleTimes: the default initialized it
        $this->limit ??= 10;        // PhanAccessReadOnlyPropertyMultipleTimes: the default is null, so this assigns
    }

    public function __clone() {
        $this->mode = 'copy';       // Allowed: __clone() may reinitialize it once
    }
}

$s = new Settings(1);
echo $s->mode, $s->limit, $s->id;
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQBmCWA7AhgGwAQGNXIM6-QGUBTAF1KQHMCBvadB9MAVwCNV5N0AnY5AEwD2iVAE90uUtyroAJAFtB-YugC86AOSTpmUhoDc9Ri3acefISPEgkpOR3nw76xM1SpDRhiY5dYzRF14YXQAfVDMYW1mXQAKHzNeAWExdFs5eH4ASnQ6Rny5Ugh4XABaAD5FZTVNVGJEeHq9fXyAelb0AAUIZEQAQUxMYnwAJQsAeStO7kEwYm5SUQBZNwowOoAVeHlhgC50IpVlWGRVtIaKNHgAL2J+NNIvAtkikoqHJ3QQEHUARgAGFoFBjtLo9fqDYa4MYCSZiaazeaLFaoNabbZ7A4QI7EE5nEroVzuAA0EkEWIJeFw8EoiFwTwAvtAngk-AEgiFwthhMRYjk8sDCsUypUlCp1BpImBRAZBaC+u5BAB3O77LmoHl89DyZDiXhIJzwK63B7oYRDRnQJnQWQEFzEJVEMgURDUWK-LKGYiYCDk20VKrEUn+8ofUjBkWZfRAA&php=86&phan=v6-dev&ast=1.1.4 "Try this example in Phan-in-Browser")

`??=` on a property whose default is not `null` does not assign, and is not reported. The same applies to the properties of a `readonly class`.

With a `minimum_target_php_version` older than 8.6, a default value of a readonly property is reported as `PhanCompatibleReadonlyPropertyDefault`.

---

## #[\Override] on Class Constants

`#[\Override]` can be used on class constants and enum cases ([RFC](https://wiki.php.net/rfc/override_constants)). Phan reports `PhanCommentOverrideOnNonOverrideConstant` when the constant overrides nothing:

```php
interface HasVersion {
    const VERSION = 1;
}

class Base {
    protected const LABEL = 'base';
}

class Child extends Base implements HasVersion {
    #[\Override]
    public const LABEL = 'child';   // OK: overrides Base::LABEL

    #[\Override]
    public const VERSION = 2;       // OK: overrides HasVersion::VERSION

    #[\Override]
    public const EXTRA = 3;         // PhanCommentOverrideOnNonOverrideConstant
}

enum Suit: string implements HasVersion {
    #[\Override]
    const VERSION = 3;              // OK

    #[\Override]
    case Hearts = 'H';              // PhanCommentOverrideOnNonOverrideConstant
}

echo Child::LABEL, Child::VERSION, Child::EXTRA, Suit::VERSION, Suit::Hearts->value;
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQCWB2AXApgJwGYEMDGyAEAEpgM4BqaxsA9vHgN7R5N7Y3GJ6kCiASgMoBJAPIA5PAF48ARgDc0AL7Ro2ADYlieAEIl8DZnjCoqKbCgAmLNhwAyAQU1drEvAHIARjpdzFytcQ0AwhCwKhbIAB4o8GYa2sT4sAC2YCrIichIGkRkFNS0eswAxADaADpCAG5oqLBmyAC6jMxgAK5uKrDYlvDseHYOTpIu2MGhXswA9BN4QgDSAFx4VFWoNXWxOvPz-Y5K+iXlK2sNTUyt7Z3dvdz8wmKSAEwy+pPTc4vL1bXIWSTkqJQaFsboJRHsimVKl86o19OcOl1WD0OFwABoAFR4tmcAGZni9XngAAoQTDwAJURLpJBQ1bfITwEQ0WnHCnIsmIBRKDItRJ4PgtWCIRbsGrwADmeCSKTSGUQvxyALy9FOeAOLO+sOYSOuvFB9zweIJxrwUxms3BTHVR01quwOkIyEwqHlzhcBHGJpeZpJZIpVLlGrqDKZ8CDyDZ7A5XOgyBGVDwQRCZi2O2sABpE6MU-MQXdM0nQls0ZjbJmBULgXr8-zBcL5gQnS7iABaAB8FUwKhayBkQA&php=86&phan=v6-dev&ast=1.1.4 "Try this example in Phan-in-Browser")

- A private constant of a parent class is not overridden.
- A constant of a trait is checked in each class that uses the trait (also through another trait), not in the trait itself. A class that declares the constant itself replaces the trait's constant.

With a `target_php_version` older than 8.6, `#[\Override]` on a constant or enum case is reported as `PhanCompatibleOverrideAttribute`.

---

## Writing to Properties of Constant Objects

PHP 8.6 allows writing to the properties of an object that a constant refers to ([RFC](https://wiki.php.net/rfc/const_object_property_write)). Phan checks these writes like any other property write:

```php
final class Counter {
    public int $count = 0;
    /** @var list<string> */
    public array $names = [];
}

const COUNTER = new Counter();

COUNTER->count = 1;
COUNTER->count++;
COUNTER->names[] = 'a';
COUNTER->count = 'many';            // PhanTypeMismatchPropertyReal
COUNTER->total = 1;                 // PhanUndeclaredProperty
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQBmCWA7AhgGwAQGNXIM6-QGEB7AV0QBcBTAJ3QG9p1n0xSAjVeTdJC9ACSYyldAF50ABgDcTFgHoAVIvQABAG7I6XXBWC6aSAOYA+dIvlzmbTt3RaayAJ6CUAWyoEJAbQC6sgF9oaGFEXSIAeQBVADkAFQBRACVxdEQqAHciEWoaAAoASlloQmj45IBaE2FyfgkARllS2MSkqprKAGpOprLWqvdPP1SAcmQR3pbK6pzRt2REJwmWFdX5eXQABQgFuKcwKgBZeFx5ikwITZpiA5oKJySqNBK+6YpiCjRUxtXf3-WtjtEFFEAATKjYLRUUFXG60e5AA&php=86&phan=v6-dev&ast=1.1.4 "Try this example in Phan-in-Browser")

Writing to a dimension of a constant (`unset(OBJ['key'])`) is still `PhanInvalidWriteToTemporaryExpression`. With a `minimum_target_php_version` older than 8.6, every write to a property of a constant is reported as `PhanInvalidWriteToTemporaryExpression`.

---

## Doc Comments After Parameters

Phan reads the doc comment before a parameter. PHP 8.6 also attaches a doc comment written after a parameter, before the comma ([RFC](https://wiki.php.net/rfc/parameter-doccomments)), and Phan reads that one too when it runs on PHP 8.6. The type in the doc comment of a promoted constructor parameter is the type of the property:

```php
final class Search {
    public function __construct(
        /** @var list<string> the terms to search for */
        public array $terms = [],
        public int $limit = 10 /** The maximum number of rows */,
    ) {}
}

$search = new Search(['php']);
echo strlen($search->terms);        // PhanTypeMismatchArgumentInternalReal: list<string> from the doc comment
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQBmCWA7AhgGwAQGNXIM6-QGUBTZAJ0wnQG9p170wBXAI1Xk3VicUwBd4Ae0ToA+qMzDcfMk34AKOg2UB6AFRr0AAQBu5dO2nBpZJAHMAfOj4Ri14mQC2BPoPS5SFKrEFl0alSVlemY2DnRyMmQAT3QAEj4HZ3QAXnQAbQBdABog4ND2TiQ+ePZHeBK0gEYABnR1TQAVW3RHZAAPeEcmR3REHpYHdEFYdDJBAHcCANzlAEoaAF9oZeg4j3JKVL7iCaJPSnl0gHJIMGPMuYBuaGJKNxNUYkR5dYOIAFoLRKdca+CGCoVOgAAoQZCIRrRMDEACy8FwbT4lAAgmQzD1nnwAJKIH4oVAAJVIqAAXAYEXxjDJzFZYONejY7AATQScSSORxYoA&php=86&phan=v6-dev&ast=1.1.4 "Try this example in Phan-in-Browser")

On older PHP versions, only a doc comment before the parameter is read.

---

## Deprecations

Phan reports these when `target_php_version` is `'8.6'`, whatever PHP version runs Phan.

### `return` in `finally`

```php
function load(string $path): string {
    try {
        return file_get_contents($path) ?: '';
    } finally {
        return '';                  // PhanDeprecatedReturnInFinally
    }
}
echo load('x');
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQBmCuA7AxgFwJYHtEAIA2mAhgCYAUAzqgE7qIDmOAJGIahAJQBcOlN9OAb2g4ROagE9Bw0TKoBTVPCq5Y6PHID6dBRuTZUcxKnKlmrDjhDcA5NYDc0kQF8cqxITx5JQmbIVLcWztfENCAejCcAAUIQkQAETkweWRWOWIAJX9lAElEADFaDy9HHCdocrlkCEx8IjJrAA9rdjsgA&php=86&phan=v6-dev&ast=1.1.4 "Try this example in Phan-in-Browser")

A `return` in a closure or arrow function declared in the `finally` block is not reported.

### Reserved names and `__debugInfo()`

PHP 8.6 deprecates `let`, `is`, `readonly` and `namespace` (and `_` for an alias) as names, where it still allows them, because future syntax may use them. Phan reports `PhanDeprecatedReservedName` for a function, class, interface, trait, enum, class constant, enum case, global constant or `use` alias with such a name. Methods may still use these names.

```php
namespace App;

use Lib\Helper as let;              // PhanDeprecatedReservedName (class alias)

function is(): bool {               // PhanDeprecatedReservedName (function)
    return true;
}

class Query {
    const NAMESPACE = 'app';        // PhanDeprecatedReservedName (class constant)

    public function let(): void {}  // Not deprecated: methods may use these names
}

enum Scope {
    case namespace;                 // PhanDeprecatedReservedName (enum case)
}

class Dump {
    public function __debugInfo(): ?array {  // PhanDeprecatedNullableDebugInfoReturnType
        return null;
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQB2CGBbApgZzPAxsgBAQTDAG5poBXVXAGQEsAjAHQAlkAbMZAJx3lR1eQAXIjlFjx4gPSScABQjxYAEWRhOyTPEHIAJgCU0XAG66AcklwAKTK1594rGrwCUpAGZlYmQTQD2sHBpUS2cALhw6X19WHABvCQSpGXlFFTUNLV0DSk4THXMUHEsPLx9-V3F1QTJOAMFOMmQSAF9SGzscAEVGzgBPOOhxTH9UQRxTPABZAFEAZVk8AGFpnABeHAByeEINkUTpOQVlVXVNbX1DXLMLIvbUPmHYUcVBV0GxMDI6R0wcEu8-AEBIIQuEjL4aDo4s1RAdTL4xjoThlzuEUIIIL4dHxEPB+hRcBjDDgEChUNBWtBkLAyIgcLNhhwBkNeLhSWgMNg9okeQcUsd0mcspc8gUrNTaThNJRXJS7nwlLSwMyPl8fn9PAD-DgAPo6pF0MgAcwAkrA3L5QTgQPBOJw8XFYckjmlTpl8mRWLZvsgVIbTebfAZqrUACq9DjvBJVGoBGlekjiVrNIA&php=86&phan=v6-dev&ast=1.1.4 "Try this example in Phan-in-Browser")

`__debugInfo()` with a return type that allows `null` (`?array` or `array|null`) is `PhanDeprecatedNullableDebugInfoReturnType`: return an empty array instead.

### Deprecated functions, methods, constants and call forms

```php
function report(float $f, stdClass $o, array $rows, string $class_name): void {
    var_dump(is_double($f), doubleval('1.5'));     // PhanDeprecatedFunctionInternal
    echo spl_object_hash($o);                      // PhanDeprecatedFunctionInternal: use spl_object_id()
    sort($rows, SORT_LOCALE_STRING);               // PhanDeprecatedGlobalConstant
    echo http_build_query($o);                     // PhanDeprecatedFunctionArgument: object argument
    array_walk($o, 'var_dump');                    // PhanDeprecatedFunctionArgument: object argument
    var_dump(is_a($class_name, 'Countable'));      // PhanDeprecatedFunctionArgument: string without $allow_string
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQBmCuA7AxgFwJYHtEAIBOApmJnqgBSwA2mAhqjgCSwA0OAzqgCYDClNbbRplY08eGgE9GeTAHc2rDnnSIA5o2R8BAfUQ0AtgQCUALhwA3TOk44A3tByOLo7Z3j6wZdG1eZ4AI0oCMiYjVk4-QIJzGkoyAHIARgA6AFZ4oyMAbidHAHo8nAAFCBpEABEiQmQ6Ak4AMSQ0LEQASURUAjw9SgcnAmQITHYwSm1MfwArAdRtUrYIEMxs3NW19YLi0oqqgdqGpoxsds7u2LN4NgIRsYnptG1rMiM+xzYScgYZeVYAZQB5ABKABVtAAZf7cACCYIAotpfsDAa0AHIAcRW6w2hRKZUqYGq+zR1H8sW42A4ZVQrxwAyGOAgqFQYG0-ng6EonG0AEd4F0JEtMVjhfkcdt8YTOgcUEdEFC8Kp3AQOmY7jMcKJFYYOjTROIJNpZLEANZLVjxGJ4VzuMAZHIi4WbXE7Al7KWNGUteVa5WoVVTdWapU63KW60eLw+GghTT8Hx6Qzm8lIVA0KIZIVOJ3i3Y1d2HL0K4N+9ioZRqHCydCoIbwegMWLUWTaJQqVTQAC+QA&php=86&phan=v6-dev&ast=1.1.4 "Try this example in Phan-in-Browser")

- Functions: `is_double()`, `is_integer()`, `is_long()`, `doubleval()`, `strcoll()`, `metaphone()`, `spl_object_hash()`, `spl_classes()`, the `mb_ereg*()` functions and others (`PhanDeprecatedFunctionInternal`).
- Methods: `ArrayIterator::asort()`, `ArrayIterator::ksort()`, `SplFileObject::setCsvControl()`, `SplFileObject::getCsvControl()` and others, also when a subclass such as `RecursiveArrayIterator` or `SplTempFileObject` inherits them.
- Constants: `SORT_LOCALE_STRING` (`PhanDeprecatedGlobalConstant`).
- Call forms (`PhanDeprecatedFunctionArgument`): an object passed to `array_walk()`, `array_walk_recursive()`, `http_build_query()` or `mb_convert_variables()`, and `is_a()` with a string when `$allow_string` is false.

When Phan runs on PHP 8.6, the functions that PHP 8.6 itself marks as deprecated (such as `is_double()`) are reported for an older `target_php_version` too.

---

## New Functions and Classes

With `target_php_version` `'8.6'`, Phan knows the signatures of the functions and methods that PHP 8.6 adds or changes, such as `clamp()`, `stream_last_errors()`, `stream_clear_errors()`, `ReflectionProperty::isReadable()`, the new optional parameter of `stream_is_local()`, and `__serialize()`/`__unserialize()` of `SplHeap` and `SplPriorityQueue`:

```php
function bounds(int $value, string $s): void {
    echo strlen(clamp($value, 0, 10));             // PhanTypeMismatchArgumentInternal: clamp() returns an int here
    echo count(clamp($s, 'a', 'z'));               // PhanTypeMismatchArgumentInternal: string
    echo clamp($value);                            // PhanParamTooFewInternal
    foreach (stream_last_errors() as $error) {     // list<StreamError>
        echo $error->message;
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQBmCuA7AxgFwJYHtEAIBGmSAJgM4AU6iqOAJAG4CGANvAKYA0OJqATpQOa0SASgBcOOpnREcAb2g5FOVsgiYuvJq0RlkTBgFswZeszacADJwCMF4cIDcS5y5wB6NzgAKEBogAqAJ5grACy6CQGDKiqAII8-PAG2qgAklSsPIjM4nqGxsI4PKyo8FkkOH44lNQQmawKSipqOMiEVLr6RiYknADkDH39AF599k6uk+6ePn5BIeGR0XEJSSnpqJnZTOLcfIj8jYrN6nndpiysjlM3t9PevoheDDyG-piYAGKsAO4bW8wjjhYJhigxVDgyHtWIYAPr6biwzI8UHkQoMCo0ZGgwqyFweHBMCKoYAAZV4MIMAFEeCieAA+IHOE60bE8AC09OSJBIDH4rAcQIAvtAhUA&php=86&phan=v6-dev&ast=1.1.4 "Try this example in Phan-in-Browser")

For internal functions, methods and classes that Phan has no signature for (such as `Time\Duration` and `SortDirection`, when Phan runs on PHP 8.6), Phan uses the types from Reflection.

---

## Issue Types

| Issue | When |
|---|---|
| `PhanCompatiblePartialApplication` | Partial function application with `minimum_target_php_version` older than 8.6 |
| `PhanCompatibleReadonlyPropertyDefault` | A readonly property with a default value, with `minimum_target_php_version` older than 8.6 |
| `PhanCompatibleOverrideAttribute` | `#[\Override]` on a class constant or enum case, with `target_php_version` older than 8.6 |
| `PhanInvalidWriteToTemporaryExpression` | A write to a property of a constant object, with `minimum_target_php_version` older than 8.6 |
| `PhanCommentOverrideOnNonOverrideConstant` | `#[\Override]` on a constant or enum case that overrides nothing |
| `PhanAccessReadOnlyPropertyMultipleTimes` | An assignment to a readonly property that its default value already initialized |
| `PhanDeprecatedReturnInFinally` | `return` in a `finally` block |
| `PhanDeprecatedReservedName` | `let`, `is`, `readonly`, `namespace` (or `_` for an alias) as the name of a function, class, constant or alias |
| `PhanDeprecatedNullableDebugInfoReturnType` | `__debugInfo()` that may return `null` |
| `PhanDeprecatedFunctionInternal`, `PhanDeprecatedGlobalConstant`, `PhanDeprecatedFunctionArgument` | Functions, methods, constants and call forms that PHP 8.6 deprecates |

See [[Issue Types Reference|Issue-Types-Reference]] for all issue types.

## Further Reading

- [[PHP 8.4 and 8.5 Support|PHP-8.4-8.5-Support]]
- [[Phan Config Settings|Phan-Config-Settings]]: `target_php_version`, `minimum_target_php_version`
- [[Migrating to Phan V6|Migrating-to-Phan-V6]]: upgrading from 6.0 to 6.1
