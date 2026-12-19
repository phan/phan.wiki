# Annotating Your Source Code


This guide covers how to annotate your PHP source code for Phan V6, including all union type syntax, PHPDoc annotations, and new V6 features like generic types, variance annotations, and utility types.

## Table of Contents

1. [Basic Annotations](#basic-annotations)
2. [Union Type Syntax](#union-type-syntax)
3. [Multiline Doc Comments (V6)](#multiline-doc-comments-v6)
4. [Generic Type Annotations (V6)](#generic-type-annotations-v6)
5. [Template Constraints (V6)](#template-constraints-v6)
6. [Variance Annotations (V6)](#variance-annotations-v6)
7. [Utility Types (V6)](#utility-types-v6)
8. [PHP 8.4/8.5 Features](#php-844-85-features)
9. [Property and Method Annotations](#property-and-method-annotations)
10. [Assertion Annotations](#assertion-annotations)
11. [Suppression Annotations](#suppression-annotations)
12. [Advanced Features](#advanced-features)

---

## Basic Annotations

### Property and Constant Type Annotations (@var)

The `@var` annotation specifies types for **class properties and constants**. It cannot be used on local variables.

```php
class Example {
    /** @var string */
    private $name;

    /** @var array<int,string> */
    private $items = [];

    /** @var int */
    const MAX_SIZE = 100;

    /** @var DateTime|null */
    public $timestamp = null;
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQDGA2BDAzsgBAUQB6ILZngFM0BvaNCtAegCoa0ABAN0QCc1kAXVgSwDsA5mhpVylMLxadiAEj55CAbmhiKteszZo2rRAE9g-TgBouvQQD5hoymgk8psntNzoAvGgDaAXWWrqdIws7EbW-rAA9nxcaACyAIIAGgD6AMoAkgBaGGgeAIwADAV+tupBWgAiiNIAKjy4hAA+fACu8PBhtmAtAEbwPLBoMpz1hFx4YLlore3KAL5AA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Inline Variable Type Annotations (@phan-var)

For **local variables**, use inline type annotations with string literals (`'@phan-var UnionType $varName'`). These must appear as standalone statement expressions after the variable is assigned.

```php
function processData() {
    $result = fetchComplexData();
    '@phan-var array<int,User> $result';
    // Phan now knows $result is array<int,User>

    foreach ($result as $id => $user) {
        echo "$id: {$user->getName()}\n";
    }

    // Use @phan-var-force to create variable if it doesn't exist
    '@phan-var-force int $counter';
    $counter = 0;

    // Heredoc syntax also works
    list($status, $data) = fetchResponse();
    <<<'PHAN'
    @phan-var bool $status
    @phan-var array{id:int,name:string} $data
    PHAN;
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQBmCuA7AxgFwJYHtEAIwCdNkBTAZ1IBEBDVKgCgEocBvaHdnAEnzPgBtUOALw5YxVMggBhTAFswfYgA9qtRgG42HAOQABSFUQBaAG5V8Oc-ioBPYOkSoANAFVSxfAD4uPUv1Tamhw4APQhOAAKEIY4iJgA7jgA1nHxpD68Ajjo6Va29o6u7l7QWuywmDxUkjh03JmCVOmc6AAmwt6c8MVMrMHBxJKYOABELa0AXCxdxUaeAObiAHJUssSMAL4AOogjQRwbpcFhOG7EOPrRxmb4RhX4JDiow8hVqOc36FQARorZsNlBK1MGRENpBMocqgyjg9AZruY7pVHg5BJxkJgkO98IEYejMY4PMIcAAGTQwk4ACQ8xGByBwpBsjioSksfFIw3ilSSpBhfChdVItFQ3ScXFaNCoTBEYgkEAASmQwNh3BoYcANdoIpSAIJLbQwy6GUzmHDfTCYPhcIU0bqG+Emix5GzMNoTVFORCrYgTIX4BzzDbiyUw7V6zQbIA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Inline @var on Statements (Phan 6.1.0+)

Phan reads `/** @var T $x */` doc comments placed before a statement in a function body or in the global scope, as PHPStan and Psalm do. `@phan-var`, `@phpstan-var` and `@psalm-var` are read too.

```php
function render(Repository $repo): void {
    /** @var MarkdownFile[] $files */
    $files = $repo->findFilesByType('md');   // declared to return File[]
    foreach ($files as $file) {
        echo $file->content;                 // $file is MarkdownFile
    }

    /** @var HtmlFile $page */
    foreach ($repo->all() as $page) {        // the loop variable is HtmlFile in the body
        echo $page->html;
    }

    /** @var list<string> */
    $names = array_map(fn($f) => $f->name, $files);   // nameless: applies to $names

    $config = $repo->config();
    /** @var array{debug: bool} $config */
    if ($config['debug']) { /* ... */ }       // set before the statement
}
```

The rules:

- **Before an assignment** (`$x = ...;`, `$a = $b = ...;`, `[$a, $b] = ...;` / `list()`, `$x .= ...;`, `static $a = null, $b = null;`, `global $a, $b;`), the type is used for the assigned variable *after* the assignment. For a `static`/`global` list, a tag applies after the declaration of its variable in that list (also when the variable already exists), and not to a separate later `static` or `global` statement. A `[` or `list(` on its own line before the elements is fine. A nameless `/** @var T */` before `$x = ...;` applies to `$x`, but not to `[$a, $b] = ...;`.
- **Before a `foreach`**, the types of the key and value variables (also destructured ones) are used in the loop body.
- **Before any other statement** (`return`, `echo`, `if`, a call, ...), the named variable gets the type *before* the statement. A nameless `/** @var T */` before `return $x;` applies to `$x`.
- **Several tags** in one comment, and several doc comments before one statement, are all used. For one variable, `@phan-var` takes precedence over `@phpstan-var` and `@psalm-var`, which take precedence over `@var`. At the same precedence, a tag that names the variable wins over a nameless tag, and otherwise the last tag wins.
- **`global $x;`:** an annotation before `global $x;` types that alias of the global for the rest of the function (or file). It doesn't change the type of the global that other functions and files see; later assignments to the alias still update the global as usual.
- Tags for an array element or a property (`@var int $items[0]`, `@var Foo $obj->prop`) are not read.
- **The annotated type replaces the inferred type**, as `'@phan-var T $x';` does. A wrong annotation is not checked against the inferred type; Phan uses it, and problems show up where the variable is used.
- **Undefined variables:** in a function, a tag for a variable that is not defined is ignored. In the global scope it defines the variable, for templates: `<?php /** @var \App\Model\User $user */ ?>`.
- **`$this` and other variables in the global scope:** in the global scope of a file (a template that is included from a method), `/** @var \Illuminate\View\View $this */` defines `$this`, so later uses of `$this` in that file are not reported as `PhanUndeclaredThis`. In a function, a static method or a static closure the tag never creates `$this`; where `$this` exists (an instance method, or a closure that is not static), the tag refines it like any other variable. In the global scope, every variable that an annotation sets is local to the file: another file never sees it, whatever order the files are analyzed in. Plain assignments in the global scope are still shared between files, as before.
- **Types:** a type can be written on several lines (`@var array{` with the fields on the following `*` lines). A tag whose type Phan can't read completely is ignored, instead of using a part of it: `null | int-mask-of<Foo::*> $flags`, `int|`, `Foo<Bar $x`, conditional types, and the reversed `@var $x T`. A tag without a variable name may have a description without `$`: `/** @var int the count */` is `int`.
- PHP attaches such a doc comment to the next closure, arrow function, function or class. Phan doesn't read its `@var` tags as tags of that declaration. This is decided by where the comment is, so a closure's or function's own doc comment keeps its `@var` tags even when an identical comment is before an earlier statement.

Not read:

- a doc comment that doesn't begin its line (`$a = 1; /** @var int $b */ $b = f();`, or `if ($c) { /** @var T $x */ ... }` on one line);
- a doc comment before the body of a statement without braces;
- a doc comment before a statement without code, such as `'marker';` or `;` (the comment is used up by that statement, so a later statement on the same line doesn't get it);
- a nameless `@var` before anything other than `$x = ...;` or `return $x;`;
- a doc comment before a declaration (function, class, property, constant): those are the declaration's doc comment, as before.

To turn this off, set [`enable_inline_var_comments`](Phan-Config-Settings#enable_inline_var_comments) to `false`. Nothing is read when `read_type_annotations` is `false`.

The string-literal form `'@phan-var T $x';` still works. It is placed *after* the statement and applies wherever it is written. `'@phan-var-force T $x';` creates a variable that doesn't exist. Use the string form when the code must not depend on this setting, or to annotate a variable in the middle of a statement list without a statement to attach to.

The class names in such a comment also count as a use of their `use` statement, so that `PhanUnreferencedUseNormal` is not reported for an import that only a comment like this refers to.

### Parameter Annotations (@param)

Annotate function and method parameters:

```php
/**
 * @param string $name User's full name
 * @param int $age User's age in years
 * @param array<string> $tags List of tags
 * @return User
 */
function createUser($name, $age, array $tags) {
    return new User($name, $age, $tags);
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtkBnAFxwEsA7Ac2QBJKCBTZAVSKZwHIjkAzAK4AbIckb4mKNJlwFkVEvSzUW7Tj2TKWVZAE8muIlIzY8hXHl3BSFGgD56JZbwAy5UsgD2fZE+pHUDBwmEgEcSjYOHClYaEFKAGMSck8IhOCsEiY1HAAKBmYAGiUVYossXUdnAEpkAG8UZCbg0PCxJgB3SM588SZiui0BvyJqgG5oAF8gA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Return Type Annotations (@return)

Specify what a function returns:

```php
/**
 * @return int|null Returns user ID or null if not found
 */
function findUserId($email) {
    return $this->db->query("SELECT id FROM users WHERE email = ?", [$email]);
}

/**
 * @return never This function never returns (throws or exits)
 */
function handleFatalError($message) {
    throw new RuntimeException($message);
}

/**
 * @return void
 */
function logMessage($message) {
    error_log($message);
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAICcCmAXArpgHbICWRuAPkfgDa3IBKehRAzsvm9psgJIARZAHteNemQBmyIsNzJJw-EQAmKeLGiTlAY1ylhJSeRUBVbpj4qAFABJsAWwCGpWgEpkAbxTJfOAsTItrgQpGwAtAB8KgBGUQCO+DwAntYARADKAKIAMlkAwgAqZCrIAGKMAPIAspwWHADqABJZjFnIji4MALzIIGkANMgA2vbOrgC6bgDc0AC+0HCI6hj+rDLYAG48yIWhHNpEegYkRFs7a8Qc1iGYwgDuHKIdAB6kuGxu6pqHx4bIECcqlo2DKTlwTloWUwd0wdgc2DYbCcAHNsB5vL5fLcHht7kxlPoEVkXjpsGB9IZ4YjkWiZvNFggkKhVixApthKQ1KgfrpKSRaMIUdUaajsNSkWKMT5fDxYQB9QUoiW09GzOZAA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Conditional Return Types (V6)

Phan 6.0.8+ understands [PHPStan](https://phpstan.org/writing-php-code/phpdoc-types#conditional-return-types)/Psalm-style conditional return types, where the return type depends on the type of an argument:

```php
interface MockInterface {
    /**
     * @param null|string $method
     * @return ($method is null ? HigherOrderMessage : VerificationDirector)
     */
    public function shouldHaveReceived($method = null, $args = null);
}

/**
 * @return ($flag is true ? int : string)
 */
function pick(bool $flag) { return $flag ? 1 : 'x'; }

/**
 * @return ($a is null ? int : ($b is not string ? float : bool))
 */
function nested(?int $a, string|int $b) { /* ... */ }

$x = $mock->shouldHaveReceived();      // HigherOrderMessage (omitted arguments use the parameter default)
$y = $mock->shouldHaveReceived('foo'); // VerificationDirector
$z = $mock->shouldHaveReceived($maybe); // HigherOrderMessage|VerificationDirector when $maybe is ?string
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQCWB2AXApgJwGYEMDGyAEAsgPbYDWAkkmlrngN7R5N4D0AVG483m3gAJhMqTAFs88AK4AbKQB8AzolQIA5ngAkI5IghEAJl2a8+qbRNTw8ACk3bdevLHnjpUvCDwAJWCohoA8qh6aATI8vKYKvgAXHgAamiw6LDYmIiwRPAAIrCm2IhEqACUhkxsLKVgEgBGUil46BLw+RmW8rrSep6YAG7IAErIuLB9ejZaOvp4ALwuMgA0GkIqzrOSMkUA3NAAvtDQ7Jw8-KaI5pY26FKRjs5KEvgeCIh4sYrK8ColPBWNzemZPBgFKkKzVIhENzqK6RIr0PCnc4aGFqDwARleeAA5AAPLGbPB7A4cRjGREWazqTC3OZuJ5ITE2ao0+BEF7vVTuBpSIhpTHgyFFb7laB-FqA+BhFBjEDPJaLDmfWRy9TVOF0Vi8AB0Op+hP26hxMw0IhIpAAtAA+dpETrdPqDYajKxbbhMFgsLw+PyoQLBVChcKRfBWIgiWCIaV4ZYSLRIZwSeT4HT4QTCCZoPDBLDSRAldQAT2NmjNVptdt6AyGyBGyDGWPQEKxro98USyVSAOyuSGBVQ0HUAC9i6ayGWOlIupXHTXnZpMAXqsgW57vL4AkEQmEIlFZAllB20q0cnk+3gAO5+Szzxf4JzuRUqIA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

Rules:

- The condition is `$param is Type` or `$param is not Type`, where `$param` is a parameter of the function. Either branch may be another conditional.
- At a call site, if the argument's type is a subtype of the condition type the first branch is used; if the two types can't overlap the second branch is used; otherwise (e.g. `?string` tested against `null`, `mixed`, `...$args` unpacking) the result is the union of both branches.
- Everywhere the arguments aren't known (e.g. `@phan-debug-var` on the method itself, overriding method checks), the return type is the union of all branches.
- `self`, `static` and template types (`@template` on the method, or class templates such as `self<T>`) work inside the branches, as in a plain `@return`.
- Implementing/overriding methods without their own `@return` inherit the conditional from the parent (parameters renamed by the child are matched by position).
- Supported on `@return`, `@psalm-return` and `@phan-return`, on one line or over several lines.
- Since Phan 6.1.0, `@phpstan-return` is also read when it is a conditional return type that Phan can parse. A conditional `@phpstan-return` that Phan cannot parse is ignored without an issue.
- Since Phan 6.1.0, the subject can be a template type of the class or of the method instead of a parameter: `@return (T is 'array' ? ArrayNodeDefinition<$this> : NodeDefinition<$this>)` with `@template T of 'array'|'scalar' = 'array'` (Symfony's `TreeBuilder::getRootNode()`). The template type is taken from the object the method is called on (its template arguments, an `@extends`, or the default of the template type) or inferred from the arguments. Where it is not known, the call gets the union of the branches. A name that is not a template type still emits `PhanUnextractableAnnotation`.
- Since Phan 6.1.0, a condition can be an enum case or a class constant: `@return ($cap is Cap::Language ? LanguageCapability : LabelCapability)`. An enum case argument (also as the default of the parameter) is compared with the cases of the condition; other arguments are compared with the values of the class constants when those are literals. An argument that is a value of the enum but not a known case (`Cap $c`) gets the union of the branches.
- On `@return`, `@psalm-return` and `@phan-return`, unsupported syntax still emits `PhanUnextractableAnnotation`.
- Since Phan 6.1.0, a call does not return when the conditional resolves to `never` for its arguments, as for a function declared to return `never`:

  ```php
  /**
   * @param string|array|int $args
   * @return void
   * @phpstan-return ($args is array{exit: false} ? void : never)
   */
  function wp_die($message = '', $title = '', $args = array()) { /* ... */ }

  function show(?string $name): string {
      if ($name === null) {
          wp_die('No name');
      }
      return $name; // Phan knows $name is a string here
  }
  ```

  This is only decided when the arguments that the conditions look at are constant expressions or are left out
  (`wp_die('x')`, `wp_die('x', '', ['exit' => false])`), not for `wp_die('x', '', $args)`.

A condition naming a parameter the function doesn't declare emits `PhanCommentReturnConditionalWithoutRealParam`.

### Property Type Annotations (@property)

Document magic properties on classes:

```php
/**
 * @property string $name
 * @property int $age
 * @property-read string $id Read-only property
 * @property-write string $password Write-only property
 */
class User {
    private $data = [];

    public function __get($key) {
        return $this->data[$key] ?? null;
    }

    public function __set($key, $value) {
        $this->data[$key] = $value;
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgE4HswFMsAXAT2QGcisBLAOwHNkASWgQwFt8U1NcDiydIs1b0uqDNjyFSAWiz5WAEwpU6jJtRUAlRUtk5aAGzJT+pbpL4ySsgO40i+VTQbMwrcuTs4sKgOqO+AbGptYC3LDQAMZGnuTIAKrkhMgA3ijIWdjUAG6sTsxKBazIALzIANoAugDc0JnZAK4ARkbU0cgAZk200UTUhsgA+sNiRAAUTADW+CQAlOmNWSsKRE1YtMxEENTksgB8xUSslTNz1cggIMi0TUZG9SvIAL4Nz2Ct7Z09fQNDoxSk3OJAANMx8kYmvhFhlns8mDs9odjqcQZcKkxIdCnis3i8gA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

**Real properties and `@property` annotations.** A `@property`, `@property-read` or `@property-write` annotation documents access through `__get()`/`__set()`. When the class declares a real `private` or `protected` property of the same name, Phan uses the real property where it is accessible: inside the class, and inside subclasses for a `protected` property. There it has its declared type, and `@property-read`/`@property-write` do not restrict writes or reads. Outside those scopes the annotation applies: reads have the documented type, and writing a `@property-read` property is `PhanAccessReadOnlyMagicProperty`. This also holds when the annotation is on a parent class or an interface, when a subclass declares the property again, and for `@mixin`.

A `@property` annotation on a subclass for a property that it *inherits* (for example to narrow its type) replaces the inherited property, so the annotated type is used everywhere. Where the inherited property is accessible it can still be written even if it is annotated `@property-read` (and read even if `@property-write`), subject to the inherited property's own restrictions such as `readonly` or `@phan-read-only`. An annotation for a `public` or `static` real property replaces it as before.

---

## Union Type Syntax

Phan supports a rich set of union type syntax for precise type annotations. Union types allow you to specify that a value can be one of several types.

### Basic Union Types

```php
/**
 * @param int|string $value Can be an integer or string
 * @param int|float|null $number Can be a number or null
 * @return bool|array
 */
function process($value, $number) {
    return is_string($value) ? [$value] : true;
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtkBLAOwBcAfAZzJ1IHNkASANywBsBXAU2QGEsJZACNeg4uW71uOZAHtZNOiXoo0mXAQmUAZuzlZKJTu3bNj+UbIFDRyLMgtX5s46bUYc3Mpxy25cuwUuHgAnmqw0DqcJADGZERyQmA4crHcVFQAFKwcPAA05pyWMgCUyADeKMg1Xj5+xFQA+koMOWxc3OUgyADauZ0AusgAXMi0PADc0AC+QA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Array Types

```php
/**
 * @param array<int,string> $map Array with int keys and string values
 * @param array<string> $list Array with string values (any keys)
 * @param string[] $strings Equivalent to array<int,string>
 * @param non-empty-array<User> $users Non-empty array of User objects
 * @return array<string,mixed>
 */
function processArrays($map, $list, $strings, $users) {
    return ['result' => $map];
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtlc8BPYASwDsAXAGgGdqcqBzAPmQBJ8sxkBBHKWQB3ctQjIq1ZAGsApiXpFKAE2SNmlFsgBuWADYBXefRRpMuAkSFYym1h04HyjAbZKjxkh9r2GTZQAKLEpPBSUASnMMbDxCXxYAbQBdLkTlAFEARyNyfQN5GmRqAHsbUgoaBiZHGMt45EpSygBaeXwwahJW4jtgAFV6eRwnI2GcZQA5FvbO7oq7ZFKAM2QhkeWAIwAreQBjajNUDBx5aiMcSkX7Wu1afHIAD3lVNnNYaBWjSkPyFuQYBwpX2pnoglI9CC3F4tC4LkYcM4GSR4xG9EiyAA3ihkHizhcrsgkgByM70IwGagk5AAXicPDAKQA3NAAL5AA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Array Shapes

Array shapes allow you to specify exact array structures:

```php
/**
 * @param array{name:string,age:int} $person Exact array structure
 * @param array{id:int,email:string,active?:bool} $user Optional 'active' key
 * @return array{success:bool,message:string}
 */
function validateUser($person, $user) {
    return ['success' => true, 'message' => 'Valid'];
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtlc8BPAbwDsCBTALgGcAXHASwoHMAaLdutxgL7IAJGGo56AewrIAogA8sAY0ZEcpZExwBXFdpzUUaTLgJrSZFgBNa-TtXxYWAGwbM2XZYxYA3aiFoAI0lJZyFhbXpxZAB5MG9pLGdkAHIvX2oU5ABrahIjDANGfRliLHJ6XSVqenogkOdOfBr6HjotDwEjWGgAM20KFRZpZB8k6yxGagBVKJwAClFxKQpOEUjxAEpkMhRkfaKS5ABtFMqlatqsgF4APmRmbWo1lObatpv7lIA1casUgC6AG5oAIgA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Callable Types

```php
/**
 * @param callable(int,string):bool $callback Takes int and string, returns bool
 * @param callable():void $noArgs No arguments, no return value
 * @param callable(User):array<string> $transform User to string array
 */
function runCallbacks($callback, $noArgs, $transform) {
    $callback(42, "test");
    $noArgs();
    $transform(new User());
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtkBjLAG1KwCNSBTACgEsA7AFwBoBnFnZgcwEoAXJQD2I0sgAkJcpSxEA1sgAqWBTQ7JmLZFiYATZFx5NebZDhosArjiabR4lGky4CxMhWr0hANxEMhpJMIgCCOLyaAHIiuhHW+DSsHOYhFla2TMi+ZNY0zhjYeIQyXrR0AKocNDhCuHgAnsDGfAB8Utx6HABmIjiEVTXILLEtpnGNzrDQ3dZMRCwMIlk4cwDCnnKKHHTSm-IK5sFhESkdePa9-fzIAN4oyI97sgd0ACwATOYARCwaLN9+ABuB5PELhSJ0YGg85dK74OhMGgAd2QgxwUOhAF8gA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Class String Types

```php
/**
 * @template T
 * @param class-string<T> $className Name of a class
 * @return T Instance of that class
 */
function instantiate($className) {
    return new $className();
}

/**
 * @param class-string $anyClass Any class name
 * @param class-string<Exception> $exceptionClass Only exception class names
 */
function loadClasses($anyClass, $exceptionClass) {
    // ...
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqKa6YRATkbsgMbEDOrAtK5rQJYB2Ac2BkAfMgAkLIuwByDbMnm5FAewBmyIszatKGWtkwBXWv3LIAkv25F+TNZswQSOmXtSxo64-cy9VcwFbfn8SbAAKKV1lbABKZABvFGRUwxMzZH5sAHdJaTkFCLiAbmgAX2g4RH1qOgY3di4eAUFJOwBPAGFdZABBfg7G1iyFWpp6RgLObj4hYABRAA8HMH9A8QlsFew1gP4e92QAeX4CIe3V9fNp0ZUPeC8fP33kAlUiABND9mxWKM6P1YABpJJddtcgQlkqlUrBYMgAHTIipAA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Literal Types

```php
/**
 * @param 'read'|'write'|'execute' $permission Specific string values only
 * @param 1|2|3 $level Specific integer values only
 * @return true Always returns true (not just bool)
 */
function checkPermission($permission, $level) {
    return true;
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtkByHAUywBMiAfIgdxwEsAXUmo0gD1IGMBXVkWQASMKRz5GAZymMA9gDtkAZTE9GAM0Y9kU5kwUBzZADcsAGz6kpyReYCeKNJlwFkARmoAmagGYR5qQmpOYqaprayIwKrIbiphZWNnaOqBhkzHw4SvpWyACC5nRY9jYZWQo2uaTIABQKcszIAFZ8esgARnJy5gCUTrDQGnwKPMzySjwQvADWAArikjITtaKL0rKKADQBQSG9yADeKMin5dnI1QDc0AC+QA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Object-like Arrays

```php
/**
 * @param object{name:string,age:int} $person Object with specific properties
 * @return object{id:int,created_at:string}
 */
function createRecord($person) {
    return (object)['id' => 1, 'created_at' => date('Y-m-d')];
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtkB7AIwCsBTAYwBcBvAOwIoC4BnGnASwYHMAaLL1Y8aAX2QASMBRxsiDZAHly1GsgDuXGhGRsZVLgDMuVZGBxEZOGlwpsUadDgo0ArjkWlKtOlwAmLKL8VC5YNBT+APrh7Jw8vGKOsNBGbgy0XArIoRThFABK1EQ4-gAU0rLyDACUyHQoyE0u7p7IZd5qNQDaAOQBvcgAvAB8yACM-Mi9ufnR4YOjyP75Zb0AmgC0+Jv+vTUAugDc0GJAA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Type Syntax of PHPStan and Psalm

Phan reads the following spellings that are common in code annotated for PHPStan or Psalm (since Phan 6.1.0):

| Written | Phan uses |
| --- | --- |
| `array{ a: int, b?: string }` (whitespace inside the braces) | `array{a:int,b?:string}` |
| `non-negative-int` | `0\|positive-int` |
| `non-positive-int` | `0\|negative-int` |
| `numeric-string`, `literal-string` | `string` |
| `non-empty-literal-string` | `non-empty-string` |
| `truthy-string` | `non-falsy-string` |
| `"UTF-8"` (a literal in double quotes) | `'UTF-8'` |
| `array{'Content-Type': string, "a b"?: int}` (a key in quotes) | `array{Content-Type:string,a\x20b?:int}` |
| `array{'{DAV:}displayname': string}` (`{` or `}` in a key in quotes) | `array{\x7bDAV\x3a\x7ddisplayname:string}` |
| `array{a: int, ...}`, `array{a: int, ...<string, mixed>}` (an array shape that can have other keys) | `array{a:int}\|mixed[]` |
| `array{id: string}&array{name?: string}` (an intersection of array shapes) | `array{id:string,name?:string}` |
| `interface-string`, `trait-string`, `enum-string` | `class-string` |
| `closed-resource` | `resource` |
| `finite-float` | `float` |
| `Closure(): Gen<int>\|string` (a return type with type arguments, `?` or an array shape; the `\|string` is not part of it) | `Closure():(Gen<int>)\|string` |
| `ArrayAccess<array-key, covariant mixed>` (`covariant`, `contravariant`) | `ArrayAccess<array-key, mixed>` |
| `Builder<*>`, `Relation<*, *, *>` (`*` as a type argument) | `Builder<mixed>`, `Relation<mixed,mixed,mixed>` |
| `Builder<$this>` (`$this` as a type argument) | `Builder<static>` |
| `'->'\|'<='` (`<`, `>` or `\|` in a literal) | `'-\x3e'\|'\x3c='` |
| `number` | `int\|float` |
| `numeric` | `int\|float\|string` |
| `Foo::BAR`, `self::BAR\|self::BAZ`, `Foo::TYPE_*` (the value of a class constant) | `mixed` |
| `int<1, 10>`, `int<-5, -1>` | `int-range<1, 10>`, `int-range<-5, -1>` |
| `int<0, max>`, `int<1, max>`, `int<min, -1>`, `int<min, 0>` | `0\|positive-int`, `positive-int`, `negative-int`, `0\|negative-int` (other ranges with `min` or `max`: `int`) |
| `int-mask<1, 2, 4>` | `0\|1\|2\|3\|4\|5\|6\|7` (`int` with more than 32 combinations or flags that are not literal ints) |
| `int-mask-of<Foo::FLAG_*>` | `int` |
| `key-of<Foo::MAP>` | `int\|string` |
| `list{int, string}`, `non-empty-list{int}`, `non-empty-array{id: int}` | `array{0:int,1:string}`, `array{0:int}`, `array{id:int}` |
| `array{files ?: list<string>}` (a space before the `?`) | `array{files?:list<string>}` |
| `name: string, // a comment` in a type on several lines (`//` at the start of a line or after a space or punctuation; not `#`, and not `//` directly after a word, as in the key `a//b`; also with an `@` in the comment) | the comment is ignored |
| `__benevolent<int\|false>` | `int\|false` |
| `pure-callable(int): string`, `pure-Closure(int): string` | `callable(int):string`, `Closure(int):string` |
| `view-string`, `html-escaped-string`, `uppercase-string`, `literal-int`, `open-resource`, `non-empty-uppercase-string`, ... (any other name with a `-`) | `string`, `string`, `string`, `int`, `resource`, `non-empty-string`, ... |
| `class-string-map<T, T>`, `properties-of<Foo>` | `array` |
| `model-property<Foo>` (Larastan) | `string` |
| `stringable-object` | `Stringable` |

A type with a `-` in its name that Phan has no type of its own for is never read as a class (a class name cannot contain `-`). It is read as the type that the last part of its name names (`view-string<Foo>` is a `string`, `literal-int` an `int`), with `non-empty-` and `non-falsy-` kept for strings, arrays and lists, or as `mixed` if the last part is not a type. Its type arguments are not used. Phan reads these as wider types, so an assertion that a value is *not* of such a type (`@phpstan-assert !view-string $x`) is ignored. A name that is close to a type that Phan knows (`non-emtpy-string`, `postive-int`) is reported as `PhanCommentUnknownPseudoType`.

Phan has no type for an array shape that can have other keys. It is read as the array shape or any array: the fields that are listed have their types, and another offset is not reported as invalid, but a value that is not of the array shape is accepted as well. `number` and `numeric` are only read in lower case (`Number` is a class).

Class constants are not known while Phan parses doc comments, so the value of a class constant is `mixed`. Since Phan 6.1.0, that `mixed` is not reported as incompatible with the real type of a parameter or return value (`@param self::MODE_* $mode` for `int $mode`): the real type is used. The class of such a type counts as a reference to its `use` statement.
The rest of a type that contains one is still used: `array<string, self::A|self::B>` is an `array<string,mixed>`.

### @phpstan-param, @phpstan-var and @phpstan-return

Since Phan 6.1.0, Phan reads `@phpstan-param`, `@phpstan-var` and `@phpstan-return`, and the same annotations with `@psalm-`. The type replaces the type of the plain annotation:

```php
/**
 * @param array $row
 * @return array
 *
 * @phpstan-param array{id: int, name: string} $row
 * @phpstan-return list<array{id: int, name: string}>
 */
function rows(array $row): array {
    return [$row];
}
```

- `@phan-param`, `@phan-var` and `@phan-return` are preferred when both are present.
- An annotation that Phan cannot parse completely (e.g. `int-mask<1, 2>`, or a conditional parameter type) is ignored, and the plain annotation is used. Nothing is reported for a `@phpstan-` annotation; `PhanUnextractableAnnotation` and similar issues are reported for a `@psalm-` annotation.
- A union type can be continued on the next line, when that line starts with `|`.
- A `@phpstan-` annotation that names a class that is not declared in the files that Phan parses is not used either, and nothing is reported: the name is usually a type alias that Phan does not know, such as a global alias of `typeAliases` in `phpstan.neon`. (A `@psalm-` annotation with such a name is used, and reported with `PhanUndeclaredTypeParameter` and similar issues.) A class that only exists through `class_alias()` is not found.
- `@phpstan-template` and `@psalm-template` are read like `@template`. If a comment has `@phpstan-template` and one of its `@phpstan-` or `@psalm-` annotations is ignored, none of them is used: they depend on each other. The template type itself is kept if it is also declared with `@template` or `@psalm-template`, or if a plain annotation uses a template type.
- A conditional `@phpstan-return` is described in [Conditional Return Types](#conditional-return-types-v6).
- Before Phan 6.1.0, `@psalm-param`, `@psalm-var` and `@psalm-return` were read as another `@param`, `@var` or `@return`, and `@phpstan-` annotations were not read.
- `@phpstan-param-out` and `@psalm-param-out` are described in [Types of Arguments After a Call](#types-of-arguments-after-a-call-param-out).

### Types of Arguments After a Call (@param-out)

Since Phan 6.1.0, Phan reads `@param-out T $name`, as PHPStan and Psalm do. After a call, the argument of a parameter passed by reference has the type `T`, instead of the type of the parameter and of what the function assigns to it:

```php
class Preg {
    /**
     * @param array<mixed> $matches Set by method
     * @param-out array<int|string, string> $matches
     */
    public static function isMatch(string $pattern, string $subject, ?array &$matches = null): bool {
        return (bool) preg_match($pattern, $subject, $matches);
    }
}

function first_group(string $s): string {
    if (Preg::isMatch('{a(b)}', $s, $match)) {
        return $match[1];  // $match is array<int|string,string>, not ?array
    }
    return '';
}
```

- It applies to the argument of a parameter passed by reference: a variable (also one that the call defines), a property, a static property or an array element (`$values['key']`).
- A property (`$this->prop`, `$obj->prop`, `self::$prop`, `ClassName::$prop`) has the type of the annotation in the rest of the scope, as after an assignment of a value of that type; its declared type does not change. A type that is not compatible with the declared type is reported as `PhanTypeMismatchArgumentPropertyReference` (it is checked against the declared type of the property, not against what the property is known to be before the call, e.g. `null` after `$this->p = null`), and the property keeps its declared type in the scope. An offset of a property (`$this->values['k']`) is a write that is not tracked: the property has its declared type without null.
- A call with `?->` on something that can be null (`$writer?->fill($out)`, also after a `?->` earlier in the chain) may not happen: the argument may also keep the type it had before (also a variable that was only possibly defined), and a variable that only the call would define is possibly undefined after it (`PhanPossiblyUndeclaredVariable` when it is read).
- A call of a generator function or method does not run its body: that happens when the generator is iterated (a generator method that a subclass may override with one that is not a generator is treated the same way). The argument may keep the type it had before or get the type of the annotation; a variable that the call creates is `null` until then. An array element that was `null` keeps `null` as an alternative, also after a `?->` call that may be skipped.
- A call that may call one of several functions or methods gives an argument the union of the types of their annotations: an object of type `A|B` whose classes both declare the method, a variable that is one of several closures or callable strings, `new $class(...)` where `$class` may be one of several classes, and a method name that is a variable with several known values (`$name = $flag ? 'fillInt' : 'fillString'; $m->$name($out);`). If one of them has no usable `@param-out` for the argument (or does not take it by reference), the argument is analyzed as without the annotations. Each of them checks the arguments as they are passed: the types of the annotations are assigned after the call has been checked for all of them.
- It works for calls of functions, static and instance methods, constructors (`new Foo($x, $out)`), closures, first-class callables (`$f = Preg::isMatch(...); $f($re, $s, $m);`) and with named arguments (`matches: $m`). For a variadic parameter (`@param-out int ...$values`), each argument gets the type.
- The type can use the template types of the function, which are inferred from the arguments as they are passed (before the call assigns the outputs: with `@param T $x`, `@param-out int $x` and `@param-out T $old`, `$old` gets the type `$x` had), and of the class, from the type of the object (`Box<int>`; `int|string` for `Box<int>|Box<string>`) or of the class that extends it (`@extends Box<int>`); for an object without template arguments (`Box`), the default (`@template T = string`) or the bound of the template type of the class, and if it has neither, `mixed` (`@param-out array<T> $out` gives `array`). A template type of the function that is inferred as a template type of the caller (`@template U`, `@param U $value`, `@param-out U $out`, called with an argument of type `T`) gives that type (`T`). A closure created from a method (`$get = $box->get(...)`) does not know the template types of the object: the annotation is not used for its calls when its type uses them. A template type that is not known for the call is its bound (`@template T of Countable` gives `Countable`); if it has no bound, the annotation is not used for that call, and the argument is analyzed as without it (including what the body of the function assigns to it). `static` is the class of the object or the class that the method is called on.
- The parameter keeps the type of `@param` in the body of the function. Phan does not check what the body assigns to the parameter against `@param-out`, and does not check that the type of `@param-out` is compatible with the declared type of the parameter: that type is only checked for the value passed in, and the function can assign any value to the reference.
- `@phan-param-out` is preferred to `@phpstan-param-out` and `@psalm-param-out`, which are preferred to `@param-out`. An `@param-out`, `@phpstan-param-out` or `@psalm-param-out` whose type Phan cannot read completely (a conditional type such as `($flags is 256 ? A : B)`, or a type alias of `phpstan.neon`) is ignored, and the argument is analyzed as without it. An annotation of any of the forms (also `@phan-param-out`) whose type names a class that is not declared is ignored the same way; the class is not reported. Nothing is reported for it, except `PhanUnextractableAnnotation` and similar issues for `@psalm-param-out`, and for `@phan-param-out`.
- A method that overrides another one inherits its `@param-out` for a parameter passed by reference that has no `@param-out` of its own (by position, as for `@param`; by name for a constructor with `@inheritDoc`).
- With `@phan-ignore-reference` on the `@param` of the same parameter, the call does not change the argument; with `@phan-output-reference`, the argument has the type of `@param-out`.
- `PhanCommentParamOutWithoutRealParam` is reported for an `@param-out` of a parameter that does not exist, and `PhanCommentParamOutOnNonReferenceParam` for one of a parameter that is not passed by reference (it has no effect).
- A type that is only used in an `@param-out` annotation counts as a use of a `use` statement for it, and a template type of a function that is only used in an `@param-out` type is not reported as `PhanTemplateTypeNotUsedInFunctionReturn`.

### Advanced Union Type Combinations

```php
/**
 * @param int|string|array<string>|null $mixed Complex union
 * @param array<int,string>|array<string,int> $either One array type or another
 * @param callable(string):void|null $optionalCallback Callback or null
 */
function complexTypes($mixed, $either, $optionalCallback) {
    // ...
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtkBLAOwBcAfAZzJ1IHMLc8BPYGuk+gPgpIFcANoOQASfEQAeAUwAmyAMIB7fGEHTJyfiSJKSKNJlwFkzLG1JkANBwa8zbW1yuXuY6UTIRpOZAHkSaVMcVmQyFjAgpV8sEiUvHwMMbDxCAGMsYSwAI3UACid6AEoALgA3JSJZPiERUSUwMl0STIVMwWysNIBrRXbOnuRo5AFhA1hoADNtNKa9ZDSVNQ0AFQjpKjzxKTkrd09vHD36xubW-q7uouQAbxRkB9hYZAA6N+gAXyA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

---

## Multiline Doc Comments (V6)

**New in V6:** Doc comments for `@param`, `@var`, `@return`, and Phan-specific annotations can now span multiple lines. This is useful for complex nested array structures and generic types.

### Basic Multiline Syntax

```php
/**
 * @param array{
 *   user: array{id: int, name: string},
 *   permissions: array<string>,
 *   metadata: array{created_at: string, updated_at: string}
 * } $data Complex nested structure
 */
function processData($data) {
    // $data has complex nested structure with full type checking
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtlc8BPAbxTWWQFcBnAUxwC4idSyBLAE1c4DsALgBpk-Ag1Z1BOAQHMAvsMrVkYJvk506nAPb86rYlhLBps-nIB8y1KvwNBWblidH2JsgGMcDVw24AfVcpGXlRGjAXQQDgwVCLRRUFZAASaKxkAGFdfDAAGwYADzEGaQDkcxovQRpfSlhoADMafhq9fjUcXS8yugARVywACnShgEpkClVkWFg0jOQILDpkL1yC4tLy7kqZatrfZAB3TkEIZBb8-ORBEnU1iAYvAGt5aAUgA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Generic Type Multiline Formatting

For complex generic types, you can spread them across lines for readability:

```php
/**
 * @template TKey
 * @template TValue
 * @param array<
 *   TKey,
 *   array{
 *     id: int,
 *     value: TValue,
 *     metadata: array<string, mixed>
 *   }
 * > $items
 * @return array<TKey, TValue>
 */
function transformItems($items) {
    // Process and return transformed data
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqA0tgJ4ppZ6EnbkBqRBArtnRmEQCciuZIKHVgvZOSrUANFNEDxAb0XSAlgBMAXMg0A7TAtTSzANw7c9Zdl2wm0Z5LmyYiWkkT1iiEgM6YAoYA5nIuGgAe2FoAfIoAvryxyAAkGji4-rzoAm6cAgZK4sCUNOG2VtjxqLDQAGacBgDGmBoA9kVBRAb+9e0CuACSmf4AFOmjAJTIas6wsMgACgLtzdj+-qIGWsh5mAVdQr39gzHInu7QCUA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Phan-Specific Annotations with Multiline

Extended multiline support for Phan-specific annotations:

```php
/**
 * @phan-param array{
 *   users: array<int, User>,
 *   roles: array<string, Role>
 * } $config
 *
 * @phan-var list<array{
 *   id: positive-int,
 *   name: non-empty-string,
 *   active: bool
 * }> $result
 */
function processUsers($config) {
    // Multiline Phan annotations provide clearer documentation
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAKQIYDsC0YWATlgLbLEkCeA3imssgK4DOApkSwFwVHXABLHABcANMgCq7IgD5R9RsiIB7ADZtuvfi2FEhAc3EAlNWxkKAvsgAkAY2U4AZgP30FmCLjwA3YslUCOsCUWLQKjAIAJjxgyiwCwgLebHhCYuHIOGRsPDgOeGykYMJUeDp6OIYZWLaJyTwARspqljI2RBpMqsL0sNCOTDi1Ag7IYCq2GixSHCwAFHYOzvoAlMh0isiwsMgAsl2JAThsyAAKnjgUOHnCWIkOLGMq3lEnturEHMiRyrZMpGwRHcRjhoBYgA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

This feature helps with:
- **Readability**: Complex types are easier to understand when formatted nicely
- **Maintenance**: Changes to nested structures are clearer
- **Documentation**: Self-documenting code through formatted type definitions

---

## Generic Type Annotations (V6)

Phan V6 introduces comprehensive support for generic types across classes, interfaces, and traits.

### Generic Classes

Define reusable classes with type parameters:

```php
/**
 * @template T
 */
class Container {
    /** @var T */
    private $value;

    /** @param T $value */
    public function __construct($value) {
        $this->value = $value;
    }

    /** @return T */
    public function get() {
        return $this->value;
    }
}

// Usage
/** @var Container<string> $stringContainer */
$stringContainer = new Container("hello");
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqK8s0AxsQM73IDCA9gHaZECW72ATsgDeKZGIRp0ANyKCyqamLFh+3GaQAkMggFdsAbmijxiDGFlFc5ZFqK7sC48jA6ARgW41kAMx3samNwcyAD6ITQc9Jj8OgEAFLb2AJTCTko2mBDc9AC0AHzaesgAvDaFBk4AvkbpEhj82Jg6-OzWVE4u7p4+fgFBrQDmjXEpIunpDU0tGVm5BXZ6hunV1XCwyACq9ERDcKbSsiwcXLwCwFGq7AN5Nhe8A2ycPHyC7Rp3V48nLyXIfADuRyep34cQARBBsAQCKwwUl9EA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Generic Interfaces (V6)

Define generic interfaces and implement them with specific types:

```php
/**
 * @template T
 */
interface Repository {
    /** @param int $id */
    /** @return T|null */
    public function find($id);

    /** @param T $entity */
    public function save($entity);
}

/**
 * @implements Repository<User>
 */
class UserRepository implements Repository {
    public function find($id) {
        // Returns User|null
        return $this->db->findUser($id);
    }

    public function save($entity) {
        // $entity is User
        $this->db->saveUser($entity);
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqK8s0AlgHY4BOAZkQMbbIBK2YA9gGcamPowCeyAN4pkshGnRgijIrmT1MyACQ0AJqmqy5iDI2yYArozrkAPnQsECBmbLAWARgRptkzC3RsmDR8Nsz0ugAUOroAlADc0K7I8hhKKmpk2tgMwhJUye5ePn4BQSE2AkQAbtjROcGYYgnQAL5J8pQYNPgEeA0C3LyCwqJiwACqAtiMAHyU1GzEAoNTMzz8QiLi6r39DIMbI9sS0kbIRd6+-oHBoX4R0XqxUsnnsLBDltar04z2jgIbyMZm+Ni0mAgNAEAFpZroPHDwnRdGtGE84olzu1Cp4rqVbhVkFVavVck0XmdzkYPtlyRJocg0cDZBCobD4YjZiTsGiyY1mlijO1WkA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Generic Traits (V6)

Define generic traits and use them with specific types:

```php
/**
 * @template T
 */
trait Timestampable {
    /** @var T */
    private $timestamp;

    /** @param T $time */
    public function setTimestamp($time) {
        $this->timestamp = $time;
    }

    /** @return T */
    public function getTimestamp() {
        return $this->timestamp;
    }
}

/**
 * @use Timestampable<int>
 */
class UnixTimestampedEntity {
    use Timestampable;
}

/**
 * @use Timestampable<DateTime>
 */
class DateTimeEntity {
    use Timestampable;
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqK8s0mATkQJabkO7YDOmR+RARgdmQBvFMjEI06AG5Fa5VNTFiwtBjNIASTKw5d8AbmijxiDGFnd5WnQuPIwAV34MAxsgBmDgHYvtAey9kdmxMMh1ObjAACms2AEphOyVkLQgGdgBaAD5tNgj8ZABeFNzsQ2SAXyNkiQxaEIdaQLJbZMdnN08ff0CAcxCwvL1ohJFk5PrMRsDU9OzS-LBypSqquERKDAdgliHIvgFgBi9MLMpqF2J2dmQAVS8GAA9B3UjsABMAUROmAE9E5LbQQvRYHMrQNYSTboIG7V48fjYYAAERI2BeZ1slyI12QqJwL2+2kw-zGSlhIOGYMMFSAA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

Since Phan 6.1.0, `@use` can also be written above the `use` statement, as PHPStan and Psalm expect it (also as `@phpstan-use`, `@psalm-use` or `@template-use`):

```php
class UserRepository {
    /** @use Repository<User> */
    use Repository;
}
```

### Multiple Template Parameters

```php
/**
 * @template TKey
 * @template TValue
 */
class Map {
    /** @var array<TKey,TValue> */
    private $items = [];

    /**
     * @param TKey $key
     * @param TValue $value
     */
    public function set($key, $value) {
        $this->items[$key] = $value;
    }

    /**
     * @param TKey $key
     * @return TValue|null
     */
    public function get($key) {
        return $this->items[$key] ?? null;
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqA0tgJ4ppZ6EnbkBqRBArtnbNAMbEAzkOQBZImGQBvFMnkJ6ANyIAnZGtVFqwSjQA0Zdl2wA+VH3nywqgJYrSAEls5cogLzIA2gF0A3NByCohB8vRgakS45FTUyI4A1jShqBgRWtFGHNzxKiYp8JZWYJwARgS2-MgAZpwAdvyYtgD2dchC2JgAFIkGudnYAJQyKVaOmBC2QgC0pi54Ql691D7Ino553AFWyAC+gTuKBWmRmbHxSbQ7qeiqnZyqbVkmAD51nAQEBUXWZRVVtQaTVayAA5p0epdhrJrlY7pgHm1xpMZnNXItlqsQCBkO9PtsrPtdkA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Generic Function Templates

```php
/**
 * @template T
 * @param array<T> $items
 * @param callable(T):bool $predicate
 * @return array<T>
 */
function filter(array $items, callable $predicate) {
    return array_filter($items, $predicate);
}

/**
 * @template TIn
 * @template TOut
 * @param array<TIn> $items
 * @param callable(TIn):TOut $mapper
 * @return array<TOut>
 */
function map(array $items, callable $mapper) {
    return array_map($mapper, $items);
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqKa6YRATkbsnfQJ7BkB8yAJAJY64AzpQw16jAMZECxAEYFsACjIBKAFyyA9poI8wtbABNeUnCPQHMAV1oA7JrVbsOlWNABmV2xMy9N9914CHFpFZiIWHn48QQAaZCkZInlsPQNjU2wVZABvFGQCyxt7cJYAfUDg7FC+ATi0oxMSLIBuaABfaDhEcwFCZvIASVtevH7SMgB5K0xzMQYHJzJhrlqYuboFxLkFZWH1KZmeXCIwMGrzIrtFiPZpzBdUN09vX39kE7AwxwiouvjtskFMdTudaNk8gVCthrNdSmVPopuJ8wfE1kIVG12kA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

---

## Template Constraints (V6)

Template constraints restrict template parameters to specific types or their subtypes:

### Basic Constraints

```php
/**
 * @template T of Animal
 */
class AnimalShelter {
    /** @var array<T> */
    private $animals = [];

    /** @param T $animal */
    public function add($animal) {
        $this->animals[] = $animal;
        $animal->feed(); // Safe: all Animals have feed()
    }
}

// Valid usage
/** @var AnimalShelter<Dog> $dogShelter */
$dogShelter = new AnimalShelter(); // Dog extends Animal

// Invalid usage - Phan will report an error
/** @var AnimalShelter<Car> $carShelter */
$carShelter = new AnimalShelter(); // Car does not extend Animal
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqyA9gGbICCAdgJa5EEryzQDGxAzn3rNWBAMoRsBHACdkAbxTIlCNOgBuRWZulEAnsDIA+VFyVKw0phtIASIsLaCAvMgDaAXQDc0RcsQYwTSJccmQ7BwITX2QwAFcAIwImbmRqWIZuTCZKBmQiABN8gApwljYASnloszDMCCY+AFpDezKCPg9kF1KRbxqanrZm6mxsYvLPZFhYZFEiEYAuPIJIxjbBCCI1bFTR8eiAX2gjuBmANTYmfORYviIAc2w4f3VNITbxSRlgABFKe+MNny-0+Umwsk40CBIIkYNkLgY2AA7u8RKCZEUJlMZn97shsAAPHAMfKCNYiHzTZAASQYGiS11uDx2jWQAAVNrkkUwVshpNgwJRpJg8rlwdIhc9VBpZOS2OjwcAAMKaQHcTQKiFcGzq6SarrIREouViWEYrFUlWyYHYQQMSgiwnE64moA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Interface Constraints

```php
/**
 * @template T of JsonSerializable
 */
class JsonCollection {
    /** @var array<T> */
    private $items;

    /** @param array<T> $items */
    public function __construct(array $items) {
        $this->items = $items;
    }

    public function toJson() {
        return json_encode($this->items); // Safe: all items are JsonSerializable
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqyA9gGbIBSAzpQHYDK2ATgJZEFcBeRAEYFsKeLGgBjYgwb0mzAMKUCoqZi4tkAbxTIDCNOgBuRDsnMciAT2BkAfKkkGDYbmdIASLjlwMAbmh9Q0QMMHMiXEsOaztHZB8-eQkQ5DAAVxEuKWRqDOYNLWZkAH1SqRYGTA4MjQAKK1tE3zwGAEpdNNdEzAguBgBaB1b-ZABeFuSgnoBfYJ7M7Nz8ws1tTEpGFnrOvR6ejmxMDI4SgCtFUuxCygATbHqvPoHh0Y6A5FhYZFYiamwAC5LGpkO8YtgFCx2NxeAJhKI0vNZkA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Multiple Constraints

```php
/**
 * @template T of ArrayAccess&Countable
 */
class CollectionWrapper {
    /** @var T */
    private $collection;

    /** @param T $collection */
    public function __construct($collection) {
        $this->collection = $collection;
    }

    public function isEmpty() {
        return count($this->collection) === 0; // Safe: T is Countable
    }

    public function first() {
        return $this->collection[0]; // Safe: T is ArrayAccess
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqyA9gGbICCATg0QJ50DG72AztwGQBhSgFcAdpiIAjAthTxY0dsV7IhBGe0wBLSqIDqzMGGwNkAbxTIrCNOgBuRUxXmWrYBloekAJO0rrsTR1RAG5oV2QbDDBHIlxyZF9-DW1dVAUrN2FpLXZkajEgtIB9Yr9RbkwGYU0ACiSAotEASnMIzMTMCC1uAFoAPj9G1NFkAF5EoZTgsI6AX3COsGyCXPzCkeQegFF8TBZa1osOjoZsTGEGUb8xTHqunoGpwJHWsffkAAYQyNhkAGUiNRsAAuBI9VQicRSGQRBYRZY5PIFURNfJaBiVQ5tE6ZM4XK6dbp9QbJF7BADanwAuj9YH9AcCwRQIYxmGxODxuHDoHMgA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

---

## Variance Annotations (V6)

Variance annotations control how generic types relate to each other in inheritance hierarchies.

### Covariant Templates

Covariant templates allow subtype substitution in output positions (return types):

```php
/**
 * @template-covariant T
 */
interface Producer {
    /** @return T */
    public function produce();
}

/**
 * @implements Producer<Animal>
 */
class AnimalProducer implements Producer {
    public function produce() {
        return new Animal();
    }
}

/**
 * @implements Producer<Dog>
 */
class DogProducer implements Producer {
    public function produce() {
        return new Dog(); // Dog is subtype of Animal
    }
}

// Valid: DogProducer is subtype of Producer<Animal>
/** @param Producer<Animal> $producer */
function acceptProducer($producer) {
    $animal = $producer->produce();
}

acceptProducer(new DogProducer()); // OK with covariance
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY4C0AxgPYBuRATgJZEB2myAKivLNA69nQBmRctmQAFOpQAmAV1F1kAbxTI1CNOjrZMsusw6oeatWFkAjAg3LJBs5uUwNKBsFLmiAFAEoA3NABfaDhELgwGfAI8bFYAZwl3eQFgAEFmCKICAD4uHnJiWPi0jIJJGSTFCMJouITyhWVVUwsrGzsHJxdkN3rsH0aTQeRtXX1kZmwAd2Ri3Eyff0GgoJCkVHDImsx4so9kgBFKAHMco2h8okLkQ6PdiuQqqNwY7bq9xRVBs0trW3tHZyuRJebwDIZqEZ6AwTaY3BbIWCwa7HB7xWIWTAATzAYkoghm6TmBCayGWwURyAAapkGNIAFzI27AgSo5Do8xYnHIPFvCqpQmZHIaDBgehEXC8hT8kpZZAAEh67zO7QBXREojAmDuCk8CuZdFBnxMcpYJWQAF55YqKqQstaQf4VursJrtQJPDDGW66D4-AikQB5ADSyEmDEwEGQVFojBYoiAA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Contravariant Templates

Contravariant templates allow supertype substitution in input positions (parameters):

```php
/**
 * @template-contravariant T
 */
interface Consumer {
    /** @param T $item */
    public function consume($item);
}

/**
 * @implements Consumer<Animal>
 */
class AnimalConsumer implements Consumer {
    public function consume($item) {
        $item->feed();
    }
}

/**
 * @implements Consumer<Dog>
 */
class DogConsumer implements Consumer {
    public function consume($item) {
        $item->bark();
    }
}

// Valid: AnimalConsumer can consume Dogs (Animals can consume any subtype)
/** @param Consumer<Dog> $consumer */
function processDogs($consumer) {
    $consumer->consume(new Dog());
}

processDogs(new AnimalConsumer()); // OK with contravariance
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY4C0AxgPYB2mATkQG5F0CWRtyAKivLNK1rY6AMyLlsyAMI0AzgFdcw5AG8UyDQjTowLIrm7IAJKxwG+6jWHkAjAq3LIR86uUysayKtQVKAFCZmAJQA3NAAvtBwiLwYrPgEeNi0stJyisLAAILU8UQEAHy8-OTEsqk5eQQyPhl0yPGESSlptUr1ahpWtvaOzq7unt6+2AGmeEGqll0agXikBSLY2AAmfqHTkZHRSKhxCc2YqTUjdMAAIpQA5kWoJWWpl1cndQ0HSi0v7VMz1nYOThcbg81C86X8c1wk06My6kIWNhYAGt1mEZlsorBYMgAGr5VgrABcyEquHyX2U5A4YLakieqT8pPyqSpoOGGWQHAAnsgFDZMFywNggjsMLoGAYKWcngVjOzvhZ+sDPGA6JQJOV6QF5cJodMjDq6AsdX5qNgAO7IJ7rDbbVXq7Ca66yU0Wkm5MnVcHCG0hZBY5AAeQA0shzaYIDT6EwWOxXNggA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Invariant Templates (Default)

Without variance annotations, templates are invariant (exact type match required):

```php
/**
 * @template T (invariant by default)
 */
class Box {
    /** @var T */
    private $item;

    /** @param T $item */
    public function set($item) {
        $this->item = $item;
    }

    /** @return T */
    public function get() {
        return $this->item;
    }
}

/** @param Box<Animal> $box */
function useBox($box) {
    // ...
}

useBox(new Box()); // Must be exactly Box<Animal>, not Box<Dog>
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqyAFAJYB2AbkQE7VG2bIBGAnsgCbYAZkQCuBTAEoU8WNADGxAM6LkAIQD2AD2QBvFMgMI06Rk3KpZBg2BaNSAEmo5cAbmj7DiDGGZFc5x2cLD2QwEU4CajlkQRFaOUxqdVpkRWxMSkC8CV0Qq2R7TAhqRQBaAD4nPGQAXgKq1xCAX3d8owwmdJEmFIoZELCIqJi4hKSUgHN0yhy9fPzOzG6UwuKyyuc3fJaWuC90HyY-NS1gAEFaalwiAnKCzi1g2PjE5OQRNI1NTIfNWZDYLBkAA6UHQXYfbBfSi0bAAdxO3wkEhcyEByAAsh8OJxsMhsJoiAkCLwvudLtdbgAaZC0dQcMkAEXUE3KQA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

---

## Utility Types (V6)

Phan V6 introduces several utility types for more precise type annotations.

### key-of and value-of

Extract key or value types from array type expressions:

```php
/**
 * @return key-of<array{foo:int,bar:string}> Returns 'foo'|'bar'
 */
function getValidKey() {
    return 'foo'; // OK
}

/**
 * @return value-of<array{foo:int,bar:string}> Returns int|string
 */
function getValidValue() {
    return 42; // OK - int is valid
}

/**
 * @param key-of<array<string,int>> $key String type
 * @param value-of<array<string,int>> $value Int type
 */
function processMapping($key, $value) {
    // $key is string, $value is int
}

// Invalid examples that Phan will catch:

/**
 * @return key-of<array{foo:int,bar:string}>
 */
function invalidKey() {
    return 'baz'; // Error: 'baz' is not a valid key
}

/**
 * @return value-of<array{foo:int,bar:string}>
 */
function invalidValue() {
    return false; // Error: bool is not a valid value type
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAICcCmAXArpgHbIDW2AngLQD2AZsAIaaaMUDedNNAXAJZFcAGgBGzHgGdcmAQHMAvgD5kAJTyEiE5AHIuNbQB9tYzNpTxY0OviIBjXHxolZeAGqMANnwAmAaUoAFACUyOwoyBE4BMQ6etoA3MiwsMgA8r7Q8tBwiOYYURrIAG6e+Ni0DMysHHr8gqLiUjJECspq0ZrIArgGTXLmltZ2Dk7ILrjuXt6TZcGh4ZHqMQAsAEyJyWm+yFRdgl1aJVOZ2QhIqBhgzIwAtmSUFUwsbMB9LULdisoAJOQUyABlaRyZC4ChgbB5dBXVh3I5lR5VF5vWQfQRfZDfeHYZAASX2YIhAysNnsjhIYEwNFs2AkEgAsowwGA5AFfpQhJjsSEwhEIpt2f8+FoUZysaUccK9rgTnAUvijj5kNgAB63MAeWmgiCMXDIAAKOpIAHc+B4PMhbLrbBAeKdchcsEsSH9Ec8atw6sITJJgS0lMShmTRgJFX5AjyFsgCjFjIwAF4JJIpACiLBomB4OjEiYOyCIND1jGKniVf1lZyhMZI2Ld1U4nu6DUzKIDqEGpJGJFDpemErmvL51eQdE8EmwG1T6czyBE3AtUoLRZLUxXZVB4Mh8iAA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### int-range

Specify integer ranges:

```php
/**
 * @param int-range<1,12> $month Month number (1-12)
 * @param int-range<1,31> $day Day of month (1-31)
 * @param int-range<1900,2100> $year
 * @return string
 */
function formatDate($month, $day, $year) {
    return sprintf("%04d-%02d-%02d", $year, $month, $day);
}

formatDate(12, 25, 2024); // OK
formatDate(13, 25, 2024); // Phan error: 13 is outside range 1-12

/**
 * @param int-range<0,100> $percentage
 */
function setOpacity($percentage) {
    // $percentage is guaranteed to be 0-100
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtkBLAOwBcBaPEgcwFNgBGAGkYCYA+ZAEnwHtyEZAFkBZISQCu+AEZ0cyABSMK7AJQo0mXAWLkqWWgxYBmRl24ATLAE9kAEVvI+AM2T9BSlWY2oM2PEJSSmp6JgBOAAZI5jZGaIsbOlxNDBw6MkkcEmQAZzIcUhpNWGgXSRIAYzIiAWQXPhx8LDJHMjpFXjEIZh5rG17uJNw1ZABvFGQp9MzsvLBC8hdFACIAUkiAFksKDbYdvcsVweGcQY9xQf61AG5oAF9oMsbm1paO9l62AFYvyLZNrdkLBYMgAPIAaWeTRabQ+Ji+v2QbH+gJuwNBAAUIIZkPIcI0AFzIRgmYi5ZySMi5IiWOjIUL0lTsJ4IJB+bSBPQhQxhGLxSIWMDySp0chYeglMoVaq1HK5DJg7CVIhkGydYU4UXi+ijCZTKYgnia7VkCX0ogUmiSHTkOh0SzIMh8ZByZCRVTRB5AA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

Since Phan 6.1.0, `int<1, 12>` (the syntax of PHPStan and Psalm) is the same as `int-range<1, 12>`. A value of a range can be used where an `int`, a `float`, or an int type that contains the whole range (such as `positive-int` for `int<1, 12>`) is expected. An `int` can be passed where a range is expected: as for a literal int type, only a value that is known (a literal such as `13`) is checked against the range. So can the int types that Phan infers from conditions (`positive-int`, `negative-int`, `non-zero-int`), unless the range has none of their values (`negative-int` for `int<0, 255>` is reported).

### positive-int and negative-int

```php
/**
 * @param positive-int $count Must be > 0
 * @return array<int>
 */
function generateSequence($count) {
    return range(1, $count);
}

generateSequence(5); // OK
generateSequence(0); // Phan error: 0 is not positive
generateSequence(-1); // Phan error: -1 is not positive

/**
 * @param negative-int $debt Amount owed (negative value)
 */
function recordDebt($debt) {
    // $debt is guaranteed to be < 0
}

recordDebt(-100); // OK
recordDebt(100); // Phan error: 100 is not negative
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtkwB7AZwEsAXcgNwFMBacgO0uQBIBjYgV1eQCyPUmwBGdZAD5kABhRp0OOpR45myXHgCewFpUnzY0AGZ9O1YuoDmdZnTyU6AZToBHHrc50AFF16sASmQAbxRkcKUVNWQ8ZhtvAEYAGg5uPkoAgG5oAF9oaBs7B2c3D2YvbwBWLORYWGQAeQBpAtt7LEcXd08fGRq65AAFCCx1exxiHAAuWWRyUmRmYjYSCmp6VqKOku7ynwYE-vrh0eRxyZmDuYWllbIqWjp8hCRUDGw8QjsrDsemfnYABM6KI2ABBfD+NjEADudEByG831+9GQNCwABsPAFDCYzBZ1EpuDhAQAREGUXzA0FBULhcIDIEU67IKw8XCjRzw5CUYjIcTIYCyXL5ImTMkU7wHGR9TK1erNaBiknk0GJGVHIYjMY4CbTZAJGUs26LOg-dZ0IA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

Phan keeps track of the sign through `+`, `-`, `*`, unary `-`, `++`/`--` and the matching compound assignments whenever the sign of the result is known. Otherwise the result is a plain `int`.

```php
/** @return positive-int */
function getPositive() { return 1; }

$x = getPositive() + 1;   // positive-int
$x = getPositive() - 1;   // int (could be 0)
$x = -getPositive();      // negative-int
$x = getPositive() * -2;  // negative-int
$x = getPositive() * getPositive(); // positive-int
$p = getPositive();
$p++;                     // positive-int
$p--;                     // int
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU8AEABATgUwC4Fc0DskwB7AZwEstyA3DAWnPyyXlmgDMd8BjK4wgObYACmUo0MACgCUSAN5JMuAkgCMAbiQBfaNAAkADyQBeJEKyiKVWjKQBqNZqRJYsImOv1GWfUdPnLcRtZOkdnFzdvJEluYhwAGwATJAAjDCQABmlfEyQ6AI8JGSdwiKR8DAEAQ08GJhz-EULgljyAJidXcsqaiTqfQ1yCqyLZZGGgqWlNLpIR2n79MCGm+an1Jbs7EtLdvfDZ5q96vTA6Oh39q+cu7yA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

`non-zero-int` is preserved by multiplication when both operands are non-zero, and `int-range<a, b>` operands contribute their bounds to the result (e.g. `int-range<0, 10> + 1` is `positive-int`).

### non-empty-string

A string that is not the empty string `''`. This includes the string `'0'` (which is falsey in PHP but non-empty). Phan infers this type when a variable is compared with `!== ''`.

```php
/**
 * @param non-empty-string $name Cannot be empty string
 */
function greetUser($name) {
    echo "Hello, $name!";
}

greetUser("Alice"); // OK
greetUser("0");     // OK - '0' is non-empty
greetUser(""); // Phan error: empty string not allowed
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtkA7AeyIFoBTfMAFwE9yBnWnASyIHNkASIgysgDCWIqVrIARoOp16yFuy4p4saADMArkQDGtNmWScclSrQCqTSjgAUfAQEpkAbxTJ3lHRBLIARAAlKABsgkgAaXn58SgBCXwBuaABfaGhjUwsrW18AQSC2HUpfB3jkWFhkAHkAaTSTM0trG18ABmLS93dyqurkcmQAchaB5DYmYjIqGgY6jMbs9rKKgAUIUWRrHBIcAC4N6flFDm5xZCwQkgB3SgATIA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### non-falsy-string

A string that is truthy in PHP — excludes both `''` and `'0'`. This is stricter than `non-empty-string`. Phan infers this type when a string passes a truthiness check such as `if ($s)`.

```php
/**
 * @param non-falsy-string $code Cannot be empty or '0'
 */
function processCode($code) {
    echo "Processing: $code";
}

processCode("ABC"); // OK
processCode("");    // Phan error: '' is not non-falsy-string
processCode("0");   // Phan error: '0' is not non-falsy-string
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtkA7AeyIFoAzLAGwGcBPcugFxwEsiBzZAEgGMSAEwCmyAMJYipFsgBGYkfjAsGyEjmQByAAxaU8WNEoBXIvxbsyyMDhL8RdOuOEiAFANcBKZAG8UyIEi-BAkyABEAAp2Dk6cXABcfIKi4QDc0AC+0NC29o7Orm7hAIIAQuLhXmnIsLDIAPIA0rkxBS6ixVU1gbX1kRBSyCI4djhJWlrI7HTEJLKkFNT0TKwc3K35Th3u4TrdvXXIA0MjYxN607Myc0u0jMxs8UA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

The two types relate as follows:

| Type | Excludes `''` | Excludes `'0'` | Inferred from |
|------|:---:|:---:|---|
| `non-empty-string` | Yes | No | `$s !== ''` |
| `non-falsy-string` | Yes | Yes | `if ($s)`, `!empty($s)` |

### Combining Utility Types

```php
/**
 * @var array{
 *   users: array<positive-int,non-empty-string>,
 *   status: 'active'|'inactive'|'pending',
 *   priority: int-range<1,5>
 * }
 */
$config = [
    'users' => [1 => 'Alice', 2 => 'Bob'],
    'status' => 'active',
    'priority' => 3
];

/**
 * @param key-of<$config> $key
 * @return value-of<$config>
 */
function getConfig($key) {
    global $config;
    return $config[$key];
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIDcCGAnZeu2AngN4prLICuAzgKa60BcBuRxwYA9rQJYAXPpnoBaPgDsBAGgncJo+gFswA4qNoDckgOYA+aRSrJN2AXVYBybAGMhIywB9Lk2-fpPLYehIAmuy0NUYzBtbm01VkkBUSIJHXpgAEZpAFY9IwBfClhoABIbeQAzPh1kAF5kAG0UY0s6RlpLCr1qpJbkSwBBABs+Gw9pZAAmDssAIW4AI0sAXSC603MmsbdhQdqqLzCI4mby1oBmaFmAbmg4RCN0MDxsJWQAa3p1biLgAuLS1rzn4mvcPRzLgJMgcD1qGI3h9ChISvoctAitQJHY+PJkAkBABhL46AAUvxeAEpkORjJietNsD1kJ84aVzhTAcDQfT4VUicQztBMkA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

---

## PHP 8.4/8.5 Features

Phan V6 adds full support for PHP 8.4 and 8.5 language features with type annotations.

### #[Deprecated] Attribute

Mark functions, methods, and class constants as deprecated using the attribute:

<!-- demo: skip -->
```php
#[Deprecated(message: "Use newMethod() instead", since: "2.0.0")]
public function oldMethod() {
    return $this->newMethod();
}

#[Deprecated]
class LegacyClass {
    #[Deprecated(message: "Use VALUE_NEW instead")]
    public const VALUE_OLD = 1;
}
```

Phan will emit `PhanDeprecatedFunction`, `PhanDeprecatedMethod`, and `PhanDeprecatedClassConstant` when deprecated items are used.

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAICcCGAnZeu2AngN4prLICuwGYBmAdgJYBOZAJygE5kAXAGQBnKhQBsaARgG1mgYIaDg8BPC8FsNVm0BhMzCAZsFNMNv86zyAMZkGFJFWQBvFMkoA+VEhNm-RIyy+TKmHSCZAAZZBGIeNKG8AO6SCEsVnwsvAC+yBmV2aVlZRVVVQZGxnAJmgBsJM0qDLOQfGyMKlwyOKphfmDkz10ARLYxqhDhKvEqAIzI5HKVHCFZKRVVUJmI4gGOVJ8AIL6FmDQqaggZKJ8X6jnRH2ZKz1klJSnlqcS1V95eKvJk5AAWpqhYxWjZhJwLFm9VzcbqBpXCiRQSvl1PLCVX6tTEknHBbXj9MRV5qUJKRdmVYAr1FqlVIqBHlSo8h+k5N48BVDfmXHl5cHD9bCVA2pGMz+b6oIzHQxYfgSWy65M85f9bZ2qqLrH2RrHfkVfBCvWQSqBYr5AOVZjJCPQKfZ1U0gfAhG1m+VZDaQPblmRnZxI0Yc03B4h06jxYKjMyDJPvplMzpvB-TAkXvXGlZlN+RX5lfn1+dWVMsJqBOl1Nldu7Tl3YJKhHvvfgO52Fw3j+nKkwZdYcJ+zl+XnsR4PW50A&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Typed Class Constants (PHP 8.3)

Declare types for class constants with full inheritance checking:

```php
interface Config {
    public const int PORT = 8080;
    public const string HOST = 'localhost';
}

class ApiConfig implements Config {
    public const int PORT = 3000;  // OK: compatible type
    public const string HOST = '0.0.0.0';  // OK: compatible type
}

class BadConfig implements Config {
    public const string PORT = '3000';  // Error: type mismatch
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQCWB2AXApgJwGYEMDGyAEAwgPbzqwDmeA3tHnXmAK4BGANrNntiQM6J4J+ABQDyAJQAqeALx4AHAAZFAblr0mbDl178+qBJQASIgMpTZAclZFsmVhCJ8LqgL7Ro2Vph488AQTBYYlIKAQBbMFZkMOQkX2CyShp6BhZ2Tm54PgEkPFFJGTwAZgVS5ToAegq8EQBpAC5tCMxEWDZ8RABPMGQ1Og107SzdRH14I1NzPAsFADo5hedK6rrG7mbW9rwunug3Dy8fPAAhTAATBNDYCKiYuMISROo+1M0MnTw9AzzxKYsS0pLPBVPAAUVQqCIqEaO3wYVgPDCLWwED2QA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

Phan validates:
- Type compatibility in inheritance (`PhanConstantTypeMismatchInheritance`)
- Assignment types (`PhanTypeMismatchDeclaredConstant`)
- Never type violations (`PhanTypeMismatchDeclaredConstantNever`)

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAICcCGAnZeu2AngN4prI4pJ51wCtwALqzgM+kwEsAXXMO1oDdeFkrlyTFi+AGyRGXnMk1ZS1MAFV7YAXwATJFxFI9r2s4qRXQEvOV7mYyRuCJIvEARMwhZANzQNomPIRZMGgBvFGQX6gGx-hVVCJy8YOXV3pAUyrLmltWNzf3+Hs6h0dm5BGOj2BYVjV2lNfXqjAFYW2JH5ZVGjk+zMXgOlVV1BwqLivyYJ1UZ8vH1NyqXVdXZYoMphzLLzxHT5uQXI0EVqHOHmr2v6AKzQ7OPh5+1e6mQ6EFr3K-LiBMhRB8xEj5-9lS7ek3nC0HBM+QyUq6lA=&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Property Hooks (PHP 8.4)

Full support for property hooks with type validation:

```php
class User {
    /**
     * @var non-empty-string
     */
    public string $username {
        set {
            if (strlen($value) === 0) {
                throw new ValueError("Username cannot be empty");
            }
            $this->username = $value;
        }
    }

    /**
     * @var positive-int
     */
    public int $age {
        get {
            return $this->age;
        }
        set {
            if ($value < 0) {
                throw new ValueError("Age must be positive");
            }
            $this->age = $value;
        }
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQDGA2BDAzsgBAVWQUwE5oG9o0S0B6AKguNLQrQAEA3RfAOwHs2BabAWzAAXAJ7dkg3AEs2AcxqkKZeWjABXAEbxJsNOKmy0AElU5cbRH2yFltHIOu1HpSQDM0ACj3xsbd4ZbwqtgAlGgAvBFoAAyhRE7xpIIQuBwA7mhs2OkAaoiB2ACiuCm47gBEWHjmlmiwiGyc9upW-ELCZcEA3DbxAL49ToZJksjcAHwmVRZWYUYBQd0J-bT9ypTUjvTMrCocyJKCkkzY3NKCNorKapraaGdGiDJWcfFP9i8JJLjYgqpmRsNRmNHthFn0Brofg5PiRXB5-HkgmhgNFYhCEkkUulMjlEYVihxSmUAIJPNB8ExNKxgPYHI7YDpgmHLGEAiAjcYg8JzPFMxwskj9XpAA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

Phan detects:
- Hook parameter type mismatches (`PhanPropertyHookIncompatibleParamType`)
- Return type incompatibilities (`PhanPropertyHookIncompatibleReturnType`)
- Set hooks on readonly properties (`PhanReadonlyPropertyHasSetHook`)
- Default values on virtual properties, where no hook uses the backing value (`PhanPropertyHookWithDefaultValue`)
- Overrides of final properties and final hooks (`PhanAccessOverridesFinalProperty`, `PhanPropertyHookFinalOverride`)
- Hooks of abstract properties and of interface properties that a non-abstract class does not implement (`PhanClassContainsAbstractMethod`)
- `#[\Override]` on a hook that no ancestor declares (`PhanCommentOverrideOnNonOverrideMethod`)

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQDGA2BDAzsgBAVWQUwE5oG9o0S0B6AKguNLQrQAEA3RfAOwHs2BabAWzAAXAJ7dkg3AEs2AcxqkKZeWjABXAEbxJsNOKmy0AElU5cbRH2yFltHIOu1HpSQDM0ACj3xsbd4ZbwqtgAlGgAvBFoAAyhRE7xpIIQuBwA7mhs2OkAaoiB2ACiuCm47gBEWHjmlmiwiGyc9upW-ELCZcEA3DbxAL49ToZJksjcAHwmVRZWYUYBQd0J-bT9ypTUjvTMrCocyJKCkkzY3NKCNorKapraaGdGiDJWcfF2DgnObn7zVsCzMe8Po4kil0pkcnkgkUSuUAIJPNB8ExNKxgPYHI7YDqLIFoZa4oYQEbjR4zOaQ7A4pz4kj9XpAA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### #[NoDiscard] Attribute (PHP 8.5)

Mark return values that shouldn't be ignored:

```php
#[NoDiscard]
function generateId(): string {
    return uniqid('id_');
}

#[NoDiscard(message: "The transaction was not committed")]
function startTransaction(): Transaction {
    return new Transaction();
}

// Using (void) cast to suppress the warning
(void) generateId();  // OK - explicit discard

$id = generateId();  // OK - value is used

generateId();  // Error: PhanNoDiscardReturnValueIgnored
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQDEDaA5A9gEQJYGcDGBDATgCYC60AZgK4B22ALuslQAQDmAplW-rrWwJKEAFAEoAXE0y186KiyYBvaE2VN8bWhXzNq6AI7ohAcgMB9Q8IDc0AL7Q4SNFjxFBAWzaZMuduIBEAFQg2JilcKi86BmYAd1xMJipkWiZsZFdXdFpeQl9hUkoaekYJWgJaf25w3EjGEXEKsIii5kUVVXVNZk5opgaqmqoRK1toAHpRpgBVTBk5QQA3ZANhFLjk2mQJCjAwNU8QoKZYrVnoBaXCFfZObl4BIeVxpgB5AGkmAFomNgAPMAAbdDYTJMQhOAiEOwAEgMTAAvKwOFwePwhJZHhM3p8mPNcP8KMEsEwKJg2JDoNdkXc0RYMUwAKL4fDIfDiAAKEDCKAwOAhACUOloAGp4gl8FiJNSEIA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Pipe Operator (PHP 8.5)

Full type inference through pipe operator chains:

```php
/**
 * @param positive-int $value
 * @return positive-int
 */
function double($value) {
    return $value * 2;
}

/**
 * @param int $value
 * @return string
 */
function stringify($value) {
    return (string) $value;
}

// Phan understands the full type chain
$result = 5 |> double(...) |> stringify(...);
// $result is string
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtkwB7AZwEsAXcgNwFMBacgO0uQBIasAbAVzpRp0OOpV45mRMlVqMWlQbGgAzXswDG1YpIAmxXgCNudABSce-AJTIA3imQORYiRy586qZACYA3NAC+0HCIghjYeITyrhYCnsKi4pKklDgsAOaKKmqa5NrIyanMaeTKAJ5mbla29o4JLiYF6dbm7n6BcLDIAAoQWJJqOnQ4yX06pMiUEB6q3NwTpWAe6r0s0OwipLzcbAC8yACsyAA+AHzIeobGJgB0t9an+SnpJeW315Z+sJ3rdJvbyORxo0ikA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

---

## Property and Method Annotations

### Magic Method Annotations (@method)

Document magic methods that don't exist in the source code:

```php
/**
 * @method string getName() Get the user's name
 * @method void setName(string $name) Set the user's name
 * @method static User create(array $data) Create a new user
 * @method int|null findIdByEmail(string $email)
 */
class User {
    private $attributes = [];

    public function __call($method, $args) {
        // Magic method handling
    }

    public static function __callStatic($method, $args) {
        // Static magic method handling
    }
}

$user = new User();
$user->setName("Alice"); // Phan knows this method exists
$name = $user->getName(); // Phan knows this returns string
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIFsCmAXCA9gCbIDOuATgJYB2A5snXgHICGOAFAJTIDieyfNmQBXUtgoByUshrtsKNFjyESANwJUS43G07lq9ZABI5OHgGUBQ0eKkyzC1Bhz5iZXK1xUAxsgCqdsg+FNhe2BysFBSsAJ4mRF6sPADCoeHIrLLYAO62EoouKu60uAA+NCIANlXIAGa0RACSRABCsQCimKxUVRwGtAzG2N29XIqw0D5VrKQygRLIAN4oyGtg1GoZxl6UVABGIrjYMgC8yADaALoA3NCr6yL7Vb71IjQ+3gQ0yAD6vz5WDUOMZXKoADQmKJ0Ug8FZrBEI2CwZAAWVYdFeYPcEFYNCIL3oD2QAF97oiwE8Xn5yF5XnV3p8qN8-gCgVULJ5vD4QdiiJCdhQYXDiYjkchOXS-N1MdLiiRcfjCXRiWSydBjGJFucaLkAnZuHdNXYALQAPh0egiACIAILU7DWrg3ZDigAKiuQAGsaAQcjJ8FQZHzkNgAB5B3CkDWOZDnY0Sc1MXTyQ2ulEevHe33+wQQIPIUK4EQUGgyAb0IA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

Since Phan 6.1.0, a magic method can declare its own template types after its name, as PHPStan and Psalm allow. They are inferred from the arguments of each call:

```php
/**
 * @method static T applyFilters<T>(string $filter, T $value, mixed ...$args)
 * @method T pick<T of Model>(T $value)
 */
```

A bound that itself has template arguments (`T of Box<int>`) is not supported and is reported as `PhanUnextractableAnnotation`.

### Property Hooks (PHP 8.4 / V6)

Document property hooks:

```php
class User {
    /**
     * @var non-empty-string
     */
    public string $username {
        set {
            if (strlen($value) === 0) {
                throw new ValueError("Username cannot be empty");
            }
            $this->username = $value;
        }
    }

    /**
     * @var positive-int
     */
    public int $age {
        set {
            if ($value <= 0) {
                throw new ValueError("Age must be positive");
            }
            $this->age = $value;
        }
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQDGA2BDAzsgBAVWQUwE5oG9o0S0B6AKguNLQrQAEA3RfAOwHs2BabAWzAAXAJ7dkg3AEs2AcxqkKZeWjABXAEbxJsNOKmy0AElU5cbRH2yFltHIOu1HpSQDM0ACj3xsbd4ZbwqtgAlGgAvBFoAAyhRE7xpIIQuBwA7mhs2OkAaoiB2ACiuCm47gBEWHjmlmiwiGyc9upW-ELCZcEA3DbxAL49ToZJksjcAHwmVRZWYUYBQd0J-bT9ypTUjvTMrCocyJKCkkzY3NKCNorKapraaGdGiDJWcfF2DgnObn7zVsCzMe8Po4kil0pkcnkgkUSuUAIJPNB8ExNKxgPYHI7YDqLIFoZa4oYQEbjR4zOaQ7A4pz4kj9XpAA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Readonly Properties

```php
class User {
    /**
     * @var non-empty-string
     * @readonly
     */
    public string $id;

    public function __construct(string $id) {
        $this->id = $id;
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQDGA2BDAzsgBAVWQUwE5oG9o0S0B6AKguNLQrQAEA3RfAOwHs2BabAWzAAXAJ7dkg3AEs2Acxql6DXNkQATLvGHySFMtrABXAEbxJsNOKmy0AEkmqA3NH3HT5gGYG2sQZK5oAfQDYLksDHwAKS2kZW3sASkJtWhtBCElkbgA+ezQAXjjHbQBfaGKgA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

---

## Assertion Annotations

Phan supports assertion annotations to help with type narrowing and validation.

### @phan-assert

Assert types for parameters:

```php
/**
 * @param mixed $value
 * @phan-assert string $value
 */
function assertString($value) {
    if (!is_string($value)) {
        throw new TypeError("Expected string");
    }
}

function process($input) {
    assertString($input);
    // Phan now knows $input is a string
    echo strlen($input);
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtl8BLADwFMATZAEgDcsAbAV3JTUwiwDsBaLAM4DyOAC7IBonMW4BzWgxZtUsaADNm3AMajiAe27JBwsQGUpM2QAp6TVgEpkAbxTI3xNcisBCYgID6ktJyNooOji5uUVGiEDh6AO7I3ORJACoAnmDkAKI48ThWAEQ5pNk6VBIWckX2ANyubgC+0C3qmjr6hmDxWuRCNjJgzKIRjUZCIqLmwdY0QyP147CwyAAKXIbcicgA1tsJArQL4n5GVbPj5FoQeheM5NyD3MOjDU1AA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

Since Phan 6.1.0, `@phpstan-assert` and `@psalm-assert` with a type (`T`, `!T`, and `=T`, which is the same as `T` here) are read like `@phan-assert`, for an assertion about a parameter.
They narrow the type that the value already has, where `@phan-assert` replaces it: an `array{id:int}` asserted to be an `array` stays an `array{id:int}`.
Since Phan 6.1.1, a `list<mixed>` asserted to be an `iterable<Foo>` becomes a `list<Foo>` (an `iterable<Foo>` in 6.1.0),
and a `list<Foo>` asserted to be a `non-empty-list` becomes a `non-empty-list<Foo>` (a `non-empty-list<mixed>` in 6.1.0).
A value with a declared class type that is asserted to be an `iterable<Foo>` has both types: a `\Countable` becomes a `\Countable&\Traversable<Foo>` (an `iterable<Foo>` in 6.1.0).
The `-assert-if-true` and `-assert-if-false` tags below narrow the type in the same way.

### @phan-assert-true-condition and @phan-assert-false-condition

`@phan-assert-true-condition $x` makes Phan analyze a call like `assert($x)`: the argument is truthy if the function returns.
`@phan-assert-false-condition $x` is the same for `assert(!$x)`.

```php
/**
 * @param mixed $condition
 * @phan-assert-true-condition $condition
 */
function check($condition): void {
    if (!$condition) {
        throw new RuntimeException("Check failed");
    }
}

function handle(?string $data) {
    check($data !== null);
    // Phan knows $data is a string here
    echo strlen($data);
}
```

### @phan-assert-if-true and @phan-assert-if-false

Since Phan 6.1.0. For a function or method that returns a bool, these describe the type of an argument
depending on what the call returned, when the call is used as a condition.

```php
/**
 * @param mixed $thing
 * @phan-assert-if-true WP_Error $thing
 */
function is_wp_error($thing): bool {
    return $thing instanceof WP_Error;
}

/** @return WP_Error|array{id:int} */
function fetch() { /* ... */ }

function handle(): int {
    $result = fetch();
    if (is_wp_error($result)) {
        // Phan knows $result is a WP_Error here
        return 0;
    }
    // Phan knows $result is array{id:int} here
    return $result['id'];
}
```

- `@phan-assert-if-true T $x`: the argument is a `T` if the function returns true, and is not a `T` if it returns false.
- `@phan-assert-if-false T $x`: the argument is a `T` if the function returns false, and is not a `T` if it returns true.
- `!T` asserts that the argument is not a `T`: `@phan-assert-if-true !null $x`.
- `=T` only applies to the value named by the annotation, and says nothing about the other one:
  with `@phan-assert-if-true =non-empty-string $x`, the argument can still be a non-empty string when the function returns false.

Phan also reads `@phpstan-assert-if-true`, `@phpstan-assert-if-false`, `@psalm-assert-if-true` and `@psalm-assert-if-false`.
The `@phpstan-` forms mean the same as the `@phan-` forms. For the `@psalm-` forms, nothing is assumed for the other return value.

An assertion that uses a template type is ignored.

Since Phan 6.1.0, an assertion of a method that is not static can also be about `$this` and about a property of `$this`:

```php
class Test {
    /** @phpstan-assert-if-true TestMethod $this */
    public function isTestMethod(): bool { return false; }
}

final class Configuration {
    private ?string $file = null;

    /** @phpstan-assert-if-true !null $this->file */
    public function hasFile(): bool { return $this->file !== null; }

    public function file(): string {
        if (!$this->hasFile()) {
            throw new Exception('no file');
        }
        return $this->file;  // string
    }
}

function name(Test $test): string {
    return $test->isTestMethod() ? $test->methodName() : '';  // $test is a TestMethod
}
```

- `$this` is the object that the method is called on: a variable (`$test->isTestMethod()`, `$this->isTestMethod()`) or a property of a variable (`$this->test->isTestMethod()`). Nothing is assumed for other expressions.
- `$this->prop` is that property of the object, for a call on a variable. A property that the code with the call cannot read (a private property of another class) is left alone.
- Not supported: `$param->prop`, `$this->method()`, and `$this->a->b`.

Since Phan 6.1.0, nothing is assumed for the other result when the asserted type is one that Phan reads as a wider type (`numeric`, `numeric-string`, `literal-string`, `lowercase-string`, `class-string<Foo>`, `int<1, 10>`, `Foo::BAR`): a value that is not a numeric string can still be a string. A negated assertion of such a type (`!numeric-string $x`) is not used.

### @phan-assert with Generics

```php
/**
 * @template T
 * @param mixed $value
 * @param class-string<T> $className
 * @return T
 * @phan-assert T $value
 */
function assertInstanceOf($value, $className) {
    if (!$value instanceof $className) {
        throw new TypeError("Expected instance of $className");
    }
    return $value;
}

function processUser($input) {
    $user = assertInstanceOf($input, User::class);
    // Phan knows $user is User
    echo $user->getName();
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqKa6YRATkbsrgJYAe2AJsgCQBuRBAK7ZKGGvUYBjYgGcZAWhmZazAHYBzYGQB8PaUTkA5BiNQZa2TINqryo6hCKr5BmdlqZyPfkNPxY0ABmgqqSmMwA9rau7pgAkqpKTpLYAPKBABR8AsIANHqyMsa42ACUyADeKMg1zIHIGQCE2b7Iakmh2BH13PpGJuVVNcPDmBC0EQDuyKrY02QAnmDYAKK0E7QZAEQrrMthnG2JmMnYyN0FrsXYW6UA3NU1AL6PyBZWNt452A8vQSFhSK2MATFJyACqbk23DUYEEmEGr24gihyAAvMgYh4Eh0UuksrD4flIe4AFykvoye6vWCwZAABUctgA1qopjIeCj3G0OSTaK9sJIIBFOVD5Np1JZrhlqU8gA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

---

## Suppression Annotations

### @suppress

Suppress specific issue types:

```php
/**
 * @suppress PhanTypeInvalidThrowsIsInterface
 */
function riskyOperation() {
    throw new Exception();
}

class Example {
    /**
     * @suppress PhanUnreferencedPublicMethod
     */
    public function unusedMethod() {
        // Method is intentionally unused
    }
}

// Inline suppression
/** @suppress PhanTypeMismatchArgument */
processValue($wrongType);
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIGcCuYwCcBTTTZABQgEMA7AFQE8xCBJagN0oBsBLAE1oj4A9gHdMzcdQAuhfADNKAY0Ip4saHOzVFU7kOrJ83TAGt6AeSb5Ku-QAoAlMgDeKZO6mDRyaoRHIAUQAPZTBbakcAbmgAX2hoRU5KEkCgygBbME5CFzd3BCR3IrQsXAJiUgoaAFVqIjlZQm1CXjJsACMeRQBZQk8hXjz3NSGwDq7kTW1w5C1sTBbe-t5HXKL15FhYZCWIAeRjA+km8K5OelnqeZahuLi4bdYeX2QcPCISPWo4RAw38pSVTojEI3WM6RsiggAEF8ABzbDpE6odQEITKEgANS42EIdgAJCJhNQ4QwmA5IkA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### @phan-suppress-next-line

Suppress issues on the following line only:

```php
/** @phan-suppress-next-line PhanTypeMismatchArgument */
processValue($wrongType);

/** @phan-suppress-next-line PhanTypeArraySuspicious, PhanTypeMismatchReturn */
return $complexValue;
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU8AEABSBDAdgWgM4FcwwAnAU11201IA8AXbAGwEtqkAFCLAFQE8xSAWWa4AtujoBjCAEFiAc3yjSmOknixoJAPaTyuAGrpG+UgAoAJAHdi2zPL4CAlAG5ocRKgw4CRMhSpaBhY2Th5+UjlidF4AZXxcMGZJZm0EgBoOLkxHIRFxKQgAJVI6fGJMdU0yMoqkC0ltUTBGWiMTUhcgA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### @phan-file-suppress

Suppress issues for an entire file:

```php
<?php
/**
 * @phan-file-suppress PhanUnreferencedClass
 * @phan-file-suppress PhanUnreferencedPublicMethod
 */

// All classes and methods in this file won't trigger these issues
class HelperClass {
    public function helperMethod() {
        // ...
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAKQIYDsC0AZgJYA2ApngM4CuYYATmZZcgAoS4CqOjBZjOAMZkAJgGESWZijSYO+YuSq0GTFuy48yfAcJGtqAIxJFBAWTIAXCAHsRM2NDixkAQRIlkgycybJcIsgAtla2IixEOMjWRCyKZMgA7jY4AOSW0fREAObZ-NEQTAmxNEzQ3lIsABJkJGD8EpXIAN4oyO1gRiaCyATUQpZEKciFdfwW1nYAFACULW3ti8iwLgB06wvIAL7QW0A&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

---

## Debugging Type Inference

### @phan-debug-var

When Phan infers an unexpected type for a variable, you can ask it to print the inferred type by adding an inline string expression statement containing `@phan-debug-var`:

```php
function example(array $items): void {
    $first = $items[0] ?? null;
    '@phan-debug-var $first';
    // Phan emits: PhanDebugAnnotation - $first has union type mixed
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQBmCuA7AxgFwJYHtEAICmAHgIYC2YANngBREBOtRAnjgCTqp4kDOAlAFw4AbpnQATHAG9oOGa1jpaXVDgC8rdpy4BtAAwBdHCBA5E8cuQDc02QHIAApCKIAtKLwAjeAHNngunIUlGytZHAB6MJwABQgnfBJ2LgEYpwARD28AQURETFQiDGwcZwDFZViuHCQsXFRGMDwcBII8UWgAXyA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

This must be a string **expression statement** — not a comment — because php-ast does not expose comments to Phan. Phan emits a `PhanDebugAnnotation` diagnostic with the inferred union type.

You can debug multiple variables at once, including array elements and properties:

<!-- demo: skip -->
```php
'@phan-debug-var $arr[\'key\'], $obj->prop, $result';
```

This is useful when:

- Investigating why Phan reports a type mismatch you don't expect
- Verifying that type narrowing in a conditional branch works correctly
- Understanding how a complex union type is flowing through your code

> **Note:** Remove `@phan-debug-var` statements before committing — they intentionally emit diagnostics every time Phan runs.

---

## Advanced Features

### @deprecated

Mark deprecated code:

```php
/**
 * @deprecated Use newMethod() instead
 */
function oldMethod() {
    return $this->newMethod();
}

/**
 * @deprecated 2.0.0 Will be removed in 3.0.0
 */
class LegacyClass {
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBMCmYBO2AxgIYAu2myAqgM7bIB22A7gLLakQD2mAFAJTIAlgxrlimFPFjQAZgFcGhUkK4NkXADaZ2nHgOQBvFMlMFS8vOoAknITQC0APiZsO3PvwDc0AL7Q4RCkMHHwiMgpkACYAOgAGeOQAdSFNTWQAI3oCAFsuADdIkWQAZnj4qRlCTWIaGmQAGWwAc2JCAE8AYRq6oz8gA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### @internal

Mark internal APIs.

**Changed in Phan 6.1.0:** by default, an `@internal` element can be used anywhere in the package that declares it, and using it from another package is reported (`PhanAccessMethodInternal` and similar issues). A file in the vendor directory belongs to the Composer package that is installed there, a file in another directory of `exclude_analysis_directory_list` belongs to that directory, and any other file belongs to the project. An `@internal` member that a class of the project inherits from a class or trait of a dependency belongs to the dependency, so this can also add reports (e.g. for `$this->addToAssertionCount()` in a PHPUnit test class). To leave the `@internal` tags of a dependency unenforced, add its directory to [`internal_access_ignored_directory_list`](Phan-Config-Settings#internal_access_ignored_directory_list) (e.g. `['vendor/phpunit/phpunit/']`). Before 6.1.0, an `@internal` element could only be used in the namespace that declares it; set [`internal_access_scope`](Phan-Config-Settings#internal_access_scope) to `'namespace'` for that meaning.

```php
/**
 * @internal This class is for internal use only
 */
class InternalHelper {
}

class PublicAPI {
    /**
     * @internal
     */
    public function internalMethod() {
        // Not part of public API
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIEsB2AXApgE7YCGANsgCoSYDOyAxmSbfXcgGYD2hyOBxcsgCutfMi7YyATxTxY0Ji3oBJPEVJkAEvjJgiyAN7QAvtEXNWyAArCARmUwMAgtZVGUyLwiRe-aLHVBMk9-BT9kMHtHBk5hbAZcTEk+IM0AWXxcCC4AEwAKAEoPCIjYWGQAOS5cSJJCWq4OSOinZFcVUOQzEyA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### @override

Indicate method overrides (PHP 8.3+):

```php
class Parent {
    public function process() {
    }
}

class Child extends Parent {
    /**
     * @override
     */
    public function process() {
        // Override parent method
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQDGA2BDAzsgBABUQJwKYDsAXNAb2jQrTAFcAjeAS1jQDNr9ZCGB7fK7brFyoAFAEpS5SgF9osuElRoAwhAbwAJmlwAPQgQ3oseIpMpoA9ACorUylbQABbgDdc2bAw247FKxd8aeiZWdk4ePjABIVEJMnNzCws0AHk3Dy9cKhwCYgBbXEIIbg1fWWkgA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### @throws

Document thrown exceptions:

```php
/**
 * @param string $filename
 * @throws FileNotFoundException When file doesn't exist
 * @throws PermissionDeniedException When file isn't readable
 * @return string
 */
function readFile($filename) {
    if (!file_exists($filename)) {
        throw new FileNotFoundException($filename);
    }
    if (!is_readable($filename)) {
        throw new PermissionDeniedException($filename);
    }
    return file_get_contents($filename);
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtkBnAFxwEsA7Ac2QBIAzcgGwFNKDWU10SIcA9gHciyAGItWAOQEkxAgK6UAJgFEAHgGNWYEuQGVkAdQjtkTNsmUDWRSgHISyVuvKluGPoJHIACqxx8NyJ9SgARdnJWNS0dPQNjU0MLVmQ3ByccVixlLAAjNg90LJIFHENSChpuWGgGJU14wyyciTYACkZJDnxWAEpkAG8UZFHyBmR2gEIUgH0XNxIiTpSe-oHh0a2tr2FkSlYhcUkZOUUVDW1dUJXuzj6AbhHRgF9ntInpt1mW3ILWW5sNZ9Dbvba7I4HI7+QLBUIRShRGJXJqA9j3J7bN7bEplZKSWbUVgkWaaAwkdhLNHAp4vIA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

The type is a class that is `Throwable`. Since Phan 6.1.0, it can also be an interface that extends `Throwable` (such as the `ExceptionInterface` of a library), and `@throws void` is accepted as the way to say that a function throws nothing (as PHPStan and Psalm read it). An interface that does not extend `Throwable` is `PhanTypeInvalidThrowsIsInterface`.

### @mixin

Indicate trait or class mixing:

```php
/**
 * @mixin Builder
 */
class Model {
    use HasBuilder;

    // Phan understands Model has Builder methods
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIFsCWAPbAdsgEICu2ANgCYCmATivLNAMYUCGAzp8gLID2tCsgDeKZBNKcayABJcylWnQDc0cRNixkABQjsipAss4AXA1R4ChyfT0XV6yTDVMRBnaAF8gA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

Only the public methods and properties of the mixin class are added. Since Phan 6.1.0:

- A method or property that the class declares or inherits always takes precedence over a member of the same name from a `@mixin`, whichever is read first. A trait with `@mixin Base` that is used by a subclass of `Base` does not change the inherited methods of `Base` (a `: static` return type stays `static`).
- The type arguments of a generic mixin are used: with `@template TRelated` and `@mixin Builder<TRelated>` on a class `HasMany`, a method of `Builder` that returns its template type returns the type argument of `HasMany` (`Product` for `HasMany<Product>`). A generic mixin without type arguments gives `mixed` for its template types.
- `static` in the return type of a mixin's method is the class that has the `@mixin` (a fluent `where()` keeps the relation). `static` in a parameter type of a mixin's method is the mixin class.
- `@mixin` on an interface describes values that have the interface as their type: `$value->method()` is resolved with the mixin for a `$value` of the interface type. The methods are not requirements for the classes that implement the interface, and they are not added to those classes: a class gets them when it extends the mixin class, declares them, or has `__call()`. Before, the methods were added to the interface as abstract methods, which hid the real methods of the implementing classes (`PhanAbstractStaticMethodCall` for `Model::query()`, wrong return types for overrides).

### @require-extends, @require-implements

When used on a trait, indicate that it must only be used on classes that extend the named class, or implement the named interface.

Phan also reads `@psalm-require-extends` and `@psalm-require-implements`, and since Phan 6.1.0 `@phpstan-require-extends` and `@phpstan-require-implements`.

```php
class MyClass {}
interface MyInterface {}

/**
 * @require-extends MyClass
 * @require-implements MyInterface
 */
trait MyTrait {}

class Valid extends MyClass implements MyInterface {
  use MyTrait;
}

class Invalid {
  use MyTrait; // emits PhanTraitRequireExtendsMissing, PhanTraitRequireImplementsMissing
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQ0MYBsCGBnFACAsgTwMLLXQG8BfaASwDsAXAUwCcAzJOWrbASRoedeLOgB6AFTDo6YegAC9WgEcAruVkBaWgA86lACYYc%2BVCnGSZ8pavIBbMAlqXaNPZ25MWtY4OjV6SctXYAKj5%2B-LCIhugAakgI5NroGlq67AaEVjZ2DtROXHSufETi6AoobDhBvtQA3NAC4YRcAG4xccRFJWXYFX5V6IKCCZZ%2BGAAKEEiU3dQASmbKtACimg66mORoVADmADToYxNTs4rzHNa29o5rG5SbtUA&php=84&phan=v6-dev&ast=1.1.3&plugins=0 "Try this example in Phan-in-Browser")

Since Phan 6.1.0, the methods and properties of the named class or interface can be used in the trait, including protected and static ones, and `$this`, `self` and `static` in the trait are instances of that class or interface.
They are not added to the classes using the trait: a class that does not extend the class or implement the interface gets `PhanTraitRequireExtendsMissing` or `PhanTraitRequireImplementsMissing`, and `PhanUndeclaredMethod` etc. for its uses of these members.

```php
<?php

class MyClass {
    protected static int $count = 0;
    public function classMethod(): static { return $this; }
}
interface MyInterface {
    public function interfaceMethod(): void;
}

function takesMyClass(MyClass $object): void {}

/**
 * @require-extends MyClass
 * @require-implements MyInterface
 */
trait MyTrait {
    public function traitMethod(): void {
        self::$count++;
        $this->classMethod()->interfaceMethod();
        takesMyClass($this);
    }
}

class Invalid {
    use MyTrait; // emits PhanTraitRequireExtendsMissing, PhanTraitRequireImplementsMissing
}

(new Invalid())->classMethod(); // emits PhanUndeclaredMethod
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQ0MYBsCGBnFACAsgTwMLLXQG9p0z0wAnAewBcBTOBgE3RVqVoEs50uA7WugAkcagFdB6ALzoADAG5S5MOIBGCHugBmkpl2r90iVCkz1aEaswAUASgBcbDt15F0lC+MpHhlrigK6AC+0KECDJTaSHD0WNgAkoL0UTFxJOQU6pq8uvz6hnzJqbHmltb2TgBu1FzMSqHQeQVGHADW9GZ4BCg2OPimItRqAFaMtI7oNXXEjQD0AFQLpAvoAAKeAI7iXJ4AtPQAHgz8zBj9PSvrWzv7XAC2YAj09-SC54nF0bErc9C0lCQXCEOAAKoDgcRlGRVBotM1uIUAUDaGUrLZJtNWBlMuQUPQENoHA5RBJBABqclKXHkPwQAJ7AB8JjQaIqdiZERS33obIx1Jp6HanQuphsdICdgFZFCjRZGCSVSQmmx0PQ4nx8XBKKCczm6BewIwAAUIEh+NrgQAlejbXb0ACixzeZ0wARQAgA5gAadCm82W2g2u2eBKPZ6vd5utBesKwGz8egAd3QiuVdXsHOZPT59l1+sNtBNZv4AFVToxkJ5mHygA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

Since Phan 6.1.0, the annotations are also honoured on an interface (as PHPStan's `@phpstan-require-extends` is used on interfaces such as Laravel Auditing's `Auditable`). The members of the named class can be used through the interface type, and through interfaces that extend it. Classes implementing the interface are not given abstract copies of these members: they get them from the class they extend. A class implementing the interface without extending the named class (or implementing the named interface) gets `PhanInterfaceRequireExtendsMissing` (or `PhanInterfaceRequireImplementsMissing`).

```php
abstract class Model {
    public function getKey(): int { return 1; }
}

/** @phpstan-require-extends Model */
interface Auditable {}

class Post extends Model implements Auditable {}  // OK

class Report implements Auditable {}  // emits PhanInterfaceRequireExtendsMissing

function audit(Auditable $a): int {
    return $a->getKey();  // OK: getKey() of Model
}
```

In older versions of Phan, the trait's methods get `PhanUndeclaredMethod` for these members; adding [@mixin](#mixin) of the class and the interface allows using their public methods and properties.

Since Phan 6.1.0, the annotation is also checked where it is declared, whether or not the trait is used:

- `PhanUndeclaredClassReference` if the named class or interface is not declared;
- `PhanAccessWrongInheritanceCategory` (`PhanAccessWrongInheritanceCategoryInternal` for a class of PHP or an extension) if `@require-extends` does not name a class, or `@require-implements` does not name an interface;
- `PhanUnextractableAnnotation` if the annotation names no class, such as `@require-extends` alone, `@require-extends int` or `@require-implements static`.

### @phan-type

Define type aliases:

```php
/**
 * @phan-type UserId = positive-int
 * @phan-type UserData = array{id:UserId,name:non-empty-string,email:string}
 * @phan-type UserCollection = array<UserId,UserData>
 */
class UserRepository {
    /**
     * @param UserId $id
     * @return UserData|null
     */
    public function find($id) {
        // ...
    }

    /**
     * @return UserCollection
     */
    public function findAll() {
        // ...
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAKQIYDsC0ALgJ5gCmyAqgM6kBOAkgCbIC8yYA9lQJYHcBupPNxwEUaTBFyES5anQAiWAllbIstWliIBvbowBc8howA0OLAFtSBnB3ylLYYnioFaIgOanHWbgBsDNw8cTwBfcQxsfGIyShpaAGEOf39SAGM+ezUNLSJgYyZTYyUVAD5xWGh0-ywqKni6ACVSTh4CDloiZB0UZH6EJH7hiTANK0aTZAASfT6RjFpSAgBXWhxJ0qwAHxwV1Pn++Crh9hWAI39udOQAMxWcTO5s25FGAApZxgBKHsPT2CwZAAOlBhwih0G-wkS1W60myVSGSyOGhJ2GYAuVxu90eKLubwAgql3r9eqcAUDQcDwdAwkA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

An alias applies to the rest of the file (to the rest of the namespace block, if the file has several), not only to the class.
The type can span several lines:

```php
/**
 * @phan-type UserData = array{
 *     id: positive-int,
 *     name: non-empty-string,
 *     email?: string
 * }
 */
```

### @phpstan-type, @psalm-type and importing aliases

Since Phan 6.1.0, Phan also reads the aliases that are written for PHPStan and Psalm:

- `@phpstan-type Name Type` and `@psalm-type Name = Type` declare an alias, like `@phan-type Name = Type` (the `=` is optional for both).
- `@phpstan-import-type Name from ClassName` and `@psalm-import-type Name from ClassName` import an alias that the doc comment of
  another class declares. `as OtherName` gives it another name in this file. `@phan-import-type` is the same.

```php
// src/DTO/File.php
namespace App\DTO;

/**
 * @phpstan-type FileShape array{name: string, size?: int}
 */
class File {
}

// src/Upload.php
namespace App;

use App\DTO\File;

/**
 * @phpstan-import-type FileShape from File
 * @phpstan-type UploadShape array{file: FileShape, user: int}
 */
class Upload {
    /**
     * @param UploadShape $upload
     * @return FileShape
     */
    public function file(array $upload): array {
        return $upload['file'];
    }
}
```

Phan resolves the types in doc comments while it parses a file, so the class that an alias is imported from may not have been parsed yet.
In that case Phan looks for the file of the class by its name among the files to analyze, and reads the aliases from the doc comments
of the classes in it. It tries `ClassName.php` first, and then files whose name contains the class name
(for `WP_Filesystem_Base`, `class-wp-filesystem-base.php`).

If the class or the alias is not found, Phan emits `PhanCommentUnextractableTypeAlias` for the line with the import,
and the name is treated as `mixed` (not as the name of a class).

An imported alias, like a declared one, applies to the rest of the file. Two classes in one file that give the same alias name
different meanings are not supported: the first one is used.

### @phan-pure

Mark pure functions (no side effects):

```php
/**
 * @phan-pure
 * @param int $a
 * @param int $b
 * @return int
 */
function add($a, $b) {
    return $a + $b;
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAKQIYDsC0YArgE4CmKamWxWAtsgJY4AuyAJFhRmNXYy+wBGXdGWYkc-ZhVjQAZoRwBjZgwD2krABMtACg4AaIQEpkAbxTIrYieyzIA1EIDc0AL5A&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### @phan-immutable

Mark immutable classes. `@immutable` and `@psalm-immutable` are aliases:

```php
/**
 * @phan-immutable
 */
class Point {
    public function __construct(
        public readonly int $x,
        public readonly int $y
    ) {}

    public function withX(int $x): self {
        return new self($x, $this->y);
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAKQIYDsC0AlgLZECuALlgEYA2ApivLNAMY1YDOHyACgPYEc5ZAG8UyCWFK0CLZADNSOFuQJ8cyAPqaW6juQBOpFQApxEi8iky5BulgAm6mgE9kg4QBIAHgBpzllbSNLLIdo7Obh7Ini4BAJSiAL7QAdYhcorKqurIAO4E5BAAGibRPvEAXMgcdDTyogGWduSkBho4dHk1dfImPr4xRQQceAB8LvEA3AEpSUA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Template Type Aliases with @phan-type

```php
/**
 * @template T
 * @phan-type Result<T> = array{success:bool,data:T|null,error:string|null}
 */
class ApiClient {
    /**
     * @template TResponse
     * @param string $url
     * @return Result<TResponse>
     */
    public function get($url) {
        // ...
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqKa6kRAdgLSYCeY2yAStgM4CuBmwMgD5kAXmREATpKJMA3rwDGi7lwBcAIwD2WggBoAJiSJqyAH1p992aVslqumSQEtaAcwtWAvpVjRFxFxcyACCYM4AwgTO2LSYyHIoyMkISMnpVDj4xKRknFxgWrRc2EkZGGBSRLjIji7uyAAkPJIEZclUktiYLbQc3HwCedyFxdhC7ah+6chgPBrRisgAZjy0ipjORchu3QAUza0AlAmT6bCwyAB0N+0+XkA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Annotations of Plugins (@phan-x-...)

Since Phan 6.1.0, annotations whose names start with `@phan-x-` are declared by plugins, not by Phan. The plugin that declares such an annotation defines what it means; Phan does not give a meaning of its own to any name with this prefix. `phan --help-annotations` lists the annotations that the configured plugins declare, after those of Phan. An `@phan-x-` annotation that no loaded plugin declares is reported as `PhanMisspelledAnnotation`, with a suggestion when its name is close to a declared one. As for the annotations of Phan, the names are not case-sensitive.

```php
/**
 * @param string $name
 * @phan-x-my-assert $name is a valid identifier
 */
function check_identifier(string $name): void {
    // ...
}
```

Here `@phan-x-my-assert` must be declared by a plugin in the `plugins` setting of `.phan/config.php` (or given with `--plugin`). See [Writing Plugins for Phan](https://github.com/phan/phan/wiki/Writing-Plugins-for-Phan) for how a plugin declares and handles its annotations.

---

## Best Practices

### 1. Be Specific with Types

```php
// Bad: Too generic
/** @param array $users */

// Good: Specific structure
/** @param array<int,User> $users */

// Better: Even more specific
/** @param non-empty-array<positive-int,User> $users */
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0sAIBCBDAJgLgQFQPa4QHMBTAO2ICcBLAYzgCp6EABMFClAWwXY4E8EAEgCuAZ0qiE9WNDiIA4vkwIAymGI0qAM1oJRAFwrCa+4RWIMmrdlx4V+wKqX0AaAKriKAPiFiJUmTlkYn19SiwAUQA3MgROXHM9dU0dOlhGFjYOblJcUgBaYk4wfT583hQ+YDBcUSp9Khj8p1cPSh8RT0lpIA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### 2. Use Template Constraints

```php
// Bad: No constraints
/**
 * @template T
 */
class Repository {
    /** @param T $entity */
    public function save($entity) {
        $entity->getId(); // Unsafe!
    }
}

// Good: With constraints
/**
 * @template T of Entity
 */
class Repository {
    /** @param T $entity */
    public function save($entity) {
        $entity->getId(); // Safe: all Entities have getId()
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0sAIBCBDAJgLgQOQPYIGNcA7AZwBcAnFAS2PNLgConoEmEABcgUwFswAGxS8EAFTZNY0AsNKkEAJR5hcpGuVyUAnggDebBEdgsuYFNT7iEAEh70NuqYaNgArgCNBNAggBmbsQE5DQkCKQoAG48ABR2DuTaAJT6Lkbp8SGJALQAfADmPOQAkmgxSQDcCPAIAKpkKH48AIRpAL7QHXCIAOK4uJgIAOoaEIQkFNR0DMys7Fy8AsKiYgi4fggAognaktKyKPJKKmoaWroG6dWmnOaW1pmO7NJX7l4+-oHBocThUbGPRIpS5XDL2LLaPKFEplSrVRAAZUaPCwKEEgi2CRoPAUEH+CGhpXK7U6QA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### 3. Document Complex Return Types

```php
/**
 * @return array{
 *   user: User,
 *   permissions: array<string>,
 *   metadata: array{created_at:string,updated_at:string}
 * }
 */
function getUserData($id) {
    // Complex structured return
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAICcCmAXArpgHbICGmmpAngN4prLL4DO2mAXMgKquYA09RsjBsAtgEtmzcQHsizTuUpVgzXJnFEA5gD4BqIaLykAJqVylFFajQDGOc9hMB9c+zUbtffGDO4nrrju6ppaAL6CEaiw0ABm+ES2uLIkWng8bAAi5qQAFAAk4iYAlMh0QsiwsMgAwjKiYAA22AAeyB74SYROyDgExNBhQA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### 4. Use Variance Appropriately

```php
// Producers: use covariant
/**
 * @template-covariant T
 */
interface Source {
    /** @return T */
    public function get();
}

// Consumers: use contravariant
/**
 * @template-contravariant T
 */
interface Sink {
    /** @param T $item */
    public function put($item);
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0sAIAKAnA9gEwK4GMCmKAzgFwJaF4I5oBuAhigJZ0B2ALnAFSfQKcIABNngC2YADZ1hAWmr0mrNggAqvTrGiN2BAGZ18CAMposKAwG9eCa7G6CUeNqZYq+G69bBYARuMY4EHSwWHDZGNBcAc0cACgBKAG5oAF9oOEQAYQjCLBECEjIKKgi2FDp5ZnYuHj5BYTFJGWp2MorFFTUNLWEUPQNDLQBrBEsPBFt+ATAGOhFXABJGercrTx8-AKCQsIiELzYYxfrElKA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### 5. Combine Utility Types

```php
/**
 * @param array{
 *   port: int-range<1,65535>,
 *   host: non-empty-string,
 *   timeout: positive-int
 * } $config
 */
function connectToServer(array $config) {
    // Type-safe configuration
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAJgIYCcsFtlc8BPAbxTWWTAHscAXALmQEsA7BgWj3YHMApsACMAGgBsAVkkBmSQD5Rlasgi0Azs2Tta7LgPxgGJLppwc+S1Coat8A2gFctdda1sA3AVw4NlAX2QAEgBjXQAzVj5KWGhwx3YQ211kMPZ2ASSAFVoAZQEcLxwACmIsEmC0yL4ASmQKFWRYWGQskjBvdSxwgVSIqMc8ZPZofyA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

---

## Common Patterns

### Builder Pattern with Generics

```php
/**
 * @template T
 */
class Builder {
    /** @var array<string,mixed> */
    private $data = [];

    /**
     * @param string $key
     * @param mixed $value
     * @return $this
     */
    public function set($key, $value) {
        $this->data[$key] = $value;
        return $this;
    }

    /**
     * @param class-string<T> $className
     * @return T
     */
    public function build($className) {
        return new $className($this->data);
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqK8s0AxsQM73IBCArgJYEAm2ATsgG8UyEQjToAbkX7TeRAJ7B6mXuwB2AcwA0udgA9sXAHypqIkWFVTSAEi4kiyALzIA2gF0A3NGGjEvkXEwaSJcZGVVTWQbAGtseQDUDGC5MN0DLmipAlZsRPFebExWXjVozAh2enyzczBWACMCdhpkADNWNRpMdgB7MvoigApY+K0sohzsAEpBRPMbCqqAWiN7TCJXUfl3Zwmp73Mj5ELi0vLK+kPzAF8fI7F85JCwuiJGZYj1DWAyExs3owAHKhPLHApFEplCjg2oWRrNVodLo9frIBocbgjQH0EG4GZzY7mU5Q5BqbAAd2iOLx2BGS3oq3WRGm1xEdxuQA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Repository Pattern with Generics

```php
/**
 * @template T of Entity
 */
abstract class AbstractRepository {
    /**
     * @param positive-int $id
     * @return T|null
     */
    abstract public function find($id);

    /**
     * @return array<positive-int,T>
     */
    abstract public function findAll();

    /**
     * @param T $entity
     */
    abstract public function save($entity);
}

/**
 * @extends AbstractRepository<User>
 */
class UserRepository extends AbstractRepository {
    public function find($id) {
        // Returns User|null
    }

    public function findAll() {
        // Returns array<positive-int,User>
    }

    public function save($entity) {
        // $entity is User
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqyA9gGbICiAdpgJaYCeK8s0RARgM6YATkQDGmZKOL9+yAIIDhYzACVsYSv1aUhbZAG8UyYwiTHzadGCIjcyDVpYA3bAFpmTZABJmAEyMWGELYmACuQgzkAD4MoQQEAcZciXyCIuL2obwEzKLI1KEM4syUkdQevgAUPr4AlADc0ImmiahBIeGRNiJswA6szC7uTAA0ZAB8rcnmyKlKGWBZOXkFRSyl+RVy8ZUNTTMtM21WNkR2FF7YTKwcR9Pmc+kSi9m5+YXFG-xELtVXLOw9gBfJqHSzYAAeOAYvlkCjSyjU-UwOl6AFV+NghJNUNwpEQZMgMVikZptLpkJDobD5IonqTHKiDIkXst3msSmUKtU-LVmUdzLBYMg1GEIrJiUIYnEEjMQSylm9Vp8uTDtgRdvyBcghSKOuLZkIen0yc43B5MCNJTjzPKZqylR91pFvr9LtdAVqBbr3QC9MwJZihIkQUCgA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

### Factory Pattern with Generics

```php
/**
 * @template T
 */
interface Factory {
    /**
     * @param array<string,mixed> $config
     * @return T
     */
    public function create(array $config);
}

/**
 * @implements Factory<Database>
 */
class DatabaseFactory implements Factory {
    public function create(array $config) {
        return new Database($config);
    }
}
```

[▶](https://phan.github.io/demo/?c=DwfgDgFmBQD0BU9oAJ7IAIBcCmBbMANgIY7IAqK8s0AlgHY4BOAZkQMbbIBi7mA9owCeyAN4pkEhEgky06MEUZFcyRUsHAAzpkb0A5gBpcNAB7YAJgD5kAEjZ86zGnvGyMjbJgCujOuVcSVAFgXgBGBDRsyMxedGyYNA7IbB4k2AAUakTCdg5OegCUANzQAL7QcIiUGDT4BHjYDJrcvAIaACIkRKFEmtiWlNRsxJrNnZjdvdg88W3ItYQNTS2zQqLBYRFRMXEJSSnYaZmM6rb2js4F6zI3yB7evsh02ADuyOOTfem5F4UlN+VSkA&php=84&phan=v6-dev&ast=1.1.3 "Try this example in Phan-in-Browser")

---

## See Also

- [Generic Types V6](Generic-Types-V6.md) - Detailed guide on generics
- [Issue Types Caught by Phan](https://github.com/phan/phan/wiki/Issue-Types-Caught-by-Phan)
- [Phan Configuration](https://github.com/phan/phan/wiki/Phan-Config-Settings)
