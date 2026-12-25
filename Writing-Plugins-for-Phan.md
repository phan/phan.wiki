Phan comes with a mechanism for adding plugins for your code base.
Plugins have hooks for analyzing every node in the AST for every file, classes, methods and functions. (As well as analyzing param types or return types pf functions when they are invoked. And analyzing functions/constants/classes/class elements that Phan will analyze.)

Plugin code lives in your repo and is referenced from your phan config file,
but runs in the Phan execution environment with access to all Phan APIs.

# Plugin V3

`PluginV3` is the current version of the plugin system.
The system is designed to be extensible and as efficient as possible. (e.g. plugins would only be invoked for the functionality they implement)
The constant `\Phan\Config::PHAN_PLUGIN_VERSION` may optionally be used by plugin files designed for backwards compatibility.
`version_compare` may be used to check if the current plugin system is >= the version where a given `Capability` was introduced or changed.

## Creating a Plugin (V3)

To create a plugin, you'll need to

* Create a plugin file for which the last line returns an instance of a class extending [`\Phan\PluginV3`](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3.php),
  and implementing one or more of the [`Capability`](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3) interfaces
* Add a reference to the file in `.phan/config.php` under the `plugins` array.

Phan contains an example plugin named [DemoPlugin](https://github.com/phan/phan/blob/v6/.phan/plugins/DemoPlugin.php) that is referenced from [Phan's .phan/config.php file](https://github.com/phan/phan/blob/92552016b2d3c650f5c625a8f64a9db935a756d6/.phan/config.php#L117).

A more meaningful real-world example is given in [DollarDollarPlugin](https://github.com/phan/phan/blob/v6/.phan/plugins/DollarDollarPlugin.php) which checks to make sure there are no variables of the form `$$var` in Phan's code base.

You may wish to base your plugin on a plugin performing a similar task. ([list of plugins](https://github.com/phan/phan/tree/v6/.phan/plugins#plugin-list))

- Additionally, [you may wish to base code on other functionality that Phan implements internally as plugins](https://github.com/phan/phan/tree/v6/src/Phan/Plugin/Internal)

## How Plugins Work (V3)

A plugin file returns an instance of a class extending [\Phan\PluginV3](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3.php) and should implement at least one of the below Capability interfaces (The most up to date documentation is found in [\Phan\PluginV3](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3.php)).

* [\Phan\PluginV3\PostAnalyzeNodeCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/PostAnalyzeNodeCapability.php)
  to analyze a subset of node kinds **after** child nodes of that node are analyzed. (e.g. DuplicateArrayKeyPlugin uses this for nodes of the kind `AST_ARRAY`)
* [\Phan\PluginV3\AnalyzeFunctionCallCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/AnalyzeFunctionCallCapability.php)
  can be used to run additional checks of the parameters of function or method invocations. (E.g. PregRegexChecker does this for `preg_match`, etc to check regex uses)
* [\Phan\PluginV3\ConditionalCallCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/ConditionalCallCapability.php)
  can be used to change the `Context` (e.g. narrow the type of a variable) when a call of a function or method is used as a condition, such as `if (isSafe($x)) { ... }` (since 6.1.0).
  `getConditionalCallClosures(CodeBase): array` maps the FQSEN of a function or method (keyed like `getAnalyzeFunctionCallClosures()`: `'\isSafe'`, `'\MyClass::isSafe'`) to a closure of the type
  `Closure(CodeBase $code_base, Context $context, FunctionInterface $function, Node $call, array $args, bool $is_negated): Context`.
  `$args` are the arguments normalized to declaration order (as for `AnalyzeFunctionCallCapability`), and `$is_negated` is false when the call is assumed to be truthy and true when it is assumed to be falsey (`!isSafe($x)`, the `else` branch, the code after `if (isSafe($x)) { return; }`).
  The closure runs after Phan's own narrowing for the call (e.g. for `in_array()`), only when the call resolves to exactly one function or method, and not for first-class callable syntax (`isSafe(...)`). It also applies to `&&`, `||`, ternaries, `assert()` and comparisons of a call with `true` or `false`. A method call is not resolved if the receiver may be an object of another class (`object`, `mixed`, a `class-string` without a class, or a class that is not final and does not declare the method), or if the method cannot be called from the scope of the call. For `isSafe($x) !== false` and `isSafe($x) !== true`, the closure is only called if the function or method returns a bool. A closure for a method is also called when the receiver may be an instance of a subclass that overrides the method: an overriding method is expected to keep what the overridden method promises. Register the closure for the class that declares the method. For a call in a nullsafe chain (`$v?->isSafe($x)`), the closure is not called for the falsey case, nor for `$v?->isSafe($x) !== false`, because the method is not called when `$v` is null. A closure for a method also applies to the copies that subclasses inherit, and the closures of several plugins for the same function run in plugin order, each one getting the `Context` returned by the previous one.
  The closure must return a `Context` (the one it was passed if it changes nothing), must not emit issues (the call is analyzed elsewhere), and may be called more than once for the same call, with and without negation.
* [\Phan\PluginV3\CustomAnnotationCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/CustomAnnotationCapability.php)
  can be used to declare annotations of the plugin in doc comments, such as `@phan-x-my-assert $x` (since 6.1.0).
  `getCustomAnnotations(): array` maps each name that the plugin declares, in lowercase and without `@`, to a description of one line (may be empty) that `phan --help-annotations` lists after the annotations of Phan. A name must be `CustomAnnotationCapability::NAME_PREFIX` (`'phan-x-'`) followed by a lowercase letter or digit and then lowercase letters, digits, `_` and `-`. Phan does not give a meaning of its own to any name with this prefix, so a later version of Phan cannot add an annotation with the name of an annotation of a plugin. If a plugin declares any other name (e.g. `phan-my-assert`, `phan-param` or `phan-x-My-Assert`), Phan fails to load the plugins. Several plugins may declare the same name: each of them is called, in the order the plugins are loaded.
  Phan does not emit `PhanMisspelledAnnotation` for a declared name, includes the declared names in the suggestions for a misspelled annotation, and calls `handleCustomAnnotation(CodeBase $code_base, AddressableElementInterface $element, CustomAnnotation $annotation): void` in the parse phase for each occurrence, once the element that the doc comment belongs to exists. `$element` is a `Clazz` (class, interface, trait or enum), `Method`, `Property` (also a property promoted by a constructor), `ClassConstant` (also an `EnumCase`), `GlobalConstant` (declared with `const`) or `Func` (function, closure or arrow function); Phan does not check the kind of element an annotation is on. The element is in the state of the parse phase: it is not hydrated, it has no inherited members, and for a class its members are not parsed yet. `$annotation->getName()` is the name in lowercase, `getLineno()` is the line of the annotation, and `getText()` is the trimmed text after the name: the rest of the line (without the `*/` of a doc comment on one line), or for the inline form `{@phan-x-my-assert $x}` the text before the `}` that closes the tag. `handleCustomAnnotation()` is called for the declaration only. In later phases, `$element->getCustomAnnotations($code_base)` returns the annotations of an element, also for the copies of a member that classes inherit or import from traits (they return those of the declaration). An exception thrown in `handleCustomAnnotation()` ends the parsing of the file.
  For the `@suppress` annotations of the element to apply to an issue emitted in `handleCustomAnnotation()`, emit it with `$element->getInternalContext()` as the context for a `Clazz`, and with `new ElementContext($element)` for the other elements, e.g. `(new ElementContext($element))->withLineNumberStart($annotation->getLineno())`. (Phan does not record the `@suppress` annotations of a global constant.)
  Only a tag at the start of a line of a doc comment is read, and the inline form only after another tag at the start of the line, as for the annotations of Phan. The text does not continue on the next lines. The doc comments of property hooks are not read, and no doc comment is read when the config setting `read_type_annotations` is disabled. [CustomAnnotationTestPlugin](https://github.com/phan/phan/blob/v6/tests/custom_annotation_test/.phan/plugins/CustomAnnotationTestPlugin.php) is an example.
* [\Phan\PluginV3\ReturnTypeOverrideCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/ReturnTypeOverrideCapability.php)
  can be used to manipulate the return types of a function or method call based on its arguments and other information.
  (E.g. [Phan uses this for `json_decode`, `var_export`, etc](https://github.com/phan/phan/blob/v6/src/Phan/Plugin/Internal/DependentReturnTypeOverridePlugin.php)
* [\Phan\PluginV3\AnalyzeClassCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/AnalyzeClassCapability.php)
  will call a plugin to analyze every class declaration. (e.g. UnusedSuppressionPlugin uses this to check if suppression doc comments on classes are used)
* [\Phan\PluginV3\AnalyzeMethodCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/AnalyzeMethodCapability.php)
  will call a plugin to analyze every method declaration. (e.g. AlwaysReturnPlugin uses this to check if a method is guaranteed to return)
  Plugins whose `analyzeMethod()` returns early for inherited copies of methods (`$method->getFQSEN() !== $method->getDefiningFQSEN()`), or only records state for such a copy that is read back when the copy is used, should also implement
  [\Phan\PluginV3\AnalyzeMethodSkipsInheritedCopiesCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/AnalyzeMethodSkipsInheritedCopiesCapability.php) (a marker interface without methods):
  with the config setting `lazy_inherited_methods` (on by default since 6.1.0), Phan may then call `analyzeMethod()` for an inherited copy only when the copy is first needed (possibly late, in an analysis process), and not at all for copies that are never used.
  If any plugin implementing `AnalyzeMethodCapability` lacks the marker, `lazy_inherited_methods` disables itself (silently, unless it was set to true explicitly; `--phase-timings-json` records the reason).
* [\Phan\PluginV3\AnalyzeFunctionCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/AnalyzeFunctionCapability.php)
  will call a plugin to analyze every function declaration. (e.g. AlwaysReturnPlugin uses this to check if a function is guaranteed to return)
* [\Phan\PluginV3\AnalyzePropertyCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/AnalyzePropertyCapability.php)
  will call a plugin to analyze every property declaration. (e.g. UnusedSuppressionPlugin uses this to check if suppression doc comments on a property are used)
* [\Phan\PluginV3\FinalizeProcessCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/FinalizeProcessCapability.php)
  will call `finalize(CodeBase)` once after each analysis process (as in `--processes N`) ends.
  (e.g. UnusedSuppressionPlugin will defer emitting warnings until `finalize(...)`, which indicates that Phan has analyzed every single file and emitted all possible issues)
* [\Phan\PluginV3\PreAnalyzeNodeCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/PostAnalyzeNodeCapability.php)
  to analyze a subset of node kinds **before** child nodes of that node are analyzed. (e.g. DuplicateArrayKeyPlugin uses this for nodes of the kind `AST_ARRAY`)
  Most plugins will use PostAnalyzeNodeCapability instead of PreAnalyzeNodeCapability.
* [\Phan\PluginV3\SuppressionCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/SuppressionCapability.php)
  can be used to suppress issues based on custom logic.
  (e.g. [`BuiltinSuppressionPlugin` implements `@phan-suppress-next-line`, etc](https://github.com/phan/phan/blob/v6/src/Phan/Plugin/Internal/BuiltinSuppressionPlugin.php))
* [\Phan\PluginV3\BeforeAnalyzeCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/BeforeAnalyzeCapability.php)
  provides `beforeAnalyze(CodeBase)`, called before Phan begins analyzing methods — before forking worker processes. Use this to set up global state your plugin needs before analysis begins.
  When unsure whether to use `BeforeAnalyzeCapability` or `BeforeAnalyzePhaseCapability`, prefer `BeforeAnalyzePhaseCapability`.
  Since 6.1.0, `beforeAnalyze()` can register class aliases that the plugin derives from the project (such as the facade aliases of a Laravel application) with `CodeBase::addClassAliasFromPlugin(FullyQualifiedClassName $original, FullyQualifiedClassName $alias, Context $context, int $lineno)`, as if `class_alias($original, $alias)` was called in the global scope. The alias is created whether or not `enable_class_alias_support` is set, if `$original` exists and `$alias` is not a declared class; otherwise it is skipped without an issue.
* [\Phan\PluginV3\BeforeAnalyzePhaseCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/BeforeAnalyzePhaseCapability.php)
  provides `beforeAnalyzePhase(CodeBase)`, called after Phan has analyzed all method/function signatures but before forking workers for file analysis. This is the preferred hook for pre-analysis setup in most plugins.
* [\Phan\PluginV3\BeforeAnalyzeFileCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/BeforeAnalyzeFileCapability.php)
  provides `beforeAnalyzeFile(CodeBase, Context, string $file_contents, Node)`, called before Phan analyzes each file. The absolute path is available via `Config::projectPath($context->getFile())`. Not called for empty files.
* [\Phan\PluginV3\AfterAnalyzeFileCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/AfterAnalyzeFileCapability.php)
  provides `afterAnalyzeFile(CodeBase, Context, string $file_contents, Node)`, called after Phan has finished analyzing each file. Not called for empty files.
* [\Phan\PluginV3\AutomaticFixCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/AutomaticFixCapability.php)
  provides `getAutomaticFixers()`, which returns a map from issue type name to a closure that produces a `FileEditSet` describing the bytes to change. Used with `--automatic-fix`. See [Implementing Automatic Fixes](#implementing-automatic-fixes) below.
* [\Phan\PluginV3\AnalyzeLiteralStatementCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/AnalyzeLiteralStatementCapability.php)
  provides `analyzeStringLiteralStatement(CodeBase, Context, string $statement): bool`, called when Phan encounters a no-op string literal expression (e.g. `'@phan-debug-var $x'`). Return `true` if your plugin consumed the statement. This is the mechanism Phan uses internally for `@phan-debug-var`.
* [\Phan\PluginV3\SubscribeEmitIssueCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/SubscribeEmitIssueCapability.php)
  provides `onEmitIssue(IssueInstance): bool`, called before every unsuppressed issue is emitted. Return `true` to suppress the issue. Prefer `SuppressionCapability` for most suppression use cases — `SubscribeEmitIssueCapability` has higher overhead because it is called for every issue.
* [\Phan\PluginV3\BeforeLoopBodyAnalysisCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/BeforeLoopBodyAnalysisCapability.php)
  provides `getBeforeLoopBodyAnalysisVisitorClassName()`, returning the name of a visitor class extending `BeforeLoopBodyAnalysisVisitor`. Called to analyze loop conditions before Phan analyzes the loop body.
* [\Phan\PluginV3\MergeVariableInfoCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/MergeVariableInfoCapability.php)
  provides `getMergeVariableInfoClosure()`, returning a closure that customizes how variable types are merged across branches (if/else, try/catch). Useful for plugins that track custom per-variable state.
* [\Phan\PluginV3\HandleLazyLoadInternalFunctionCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/HandleLazyLoadInternalFunctionCapability.php)
  provides `handleLazyLoadInternalFunction(CodeBase, Func)`, called when Phan lazily loads a global internal PHP function during analysis. Useful for modifying lazily-loaded functions that `AnalyzeFunctionCallCapability` can't intercept.
* [\Phan\PluginV3\HandleLazyLoadInternalMethodCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/HandleLazyLoadInternalMethodCapability.php)
  provides `handleLazyLoadInternalMethod(CodeBase, Method)`, called for each method of an internal class when Phan lazily loads that class during analysis (since 6.1.0). The counterpart of `HandleLazyLoadInternalFunctionCapability` for methods: `CallableParamPlugin` uses it to check callable parameters such as that of `Closure::fromCallable()`.
  Since 6.1.0, an internal function or class named by `getReturnTypeOverrides()` or `getAnalyzeFunctionCallClosures()` is no longer loaded when the plugins are set up: its closure is attached when the analyzed code first uses it. A plugin that configures internal elements itself can do the same with `CodeBase::whenFunctionIsLoaded(FullyQualifiedFunctionName, Closure(Func):void)` and `CodeBase::whenInternalClassIsLoaded(FullyQualifiedClassName, Closure(Clazz):void)` (check `CodeBase::hasLoadedClassWithFQSEN()` first for a class that may already be loaded).
* [\Phan\PluginV3\MagicMethodCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/MagicMethodCapability.php)
  provides `getMagicMethod(CodeBase $code_base, Context $context, Clazz $class, UnionType $object_type, string $method_name, bool $is_static, ?Method $method): ?Method` (since 6.1.0), for a plugin that knows which method handles a call that PHP sends to `__call()` or `__callStatic()`, e.g. a framework whose classes forward calls to another object (LaravelPlugin uses it for Eloquent models, which forward to their query builder).
  Phan asks the plugins for `$obj->name(...)` or `Cls::name(...)` on a class that has `__call()` (instance call) or `__callStatic()` (static call) when PHP would call that magic method: the class has no method `name`; or has it only as a copy for `@mixin` (a doc comment: `$method` is that copy); or has one that is not accessible from the caller (`$method` is that method).
  Phan asks only about method calls and static calls (`new Foo()` is never sent to a magic method: an inaccessible constructor is reported as without plugins). For `parent::name()`, `self::name()` and `static::name()` in a class, `$object_type` is the class of the call's context (the class that `static` is there), since PHP forwards it to `__callStatic()`/`__call()`; `$class` is the class whose method or magic method is looked up.
  Phan asks plugins only when every alternative of the object type is null, `static`/`self`, or a class of the code base (or a class-string or literal string naming one, as in `$model::where()` with `$model` one of several class names); a receiver of type `User|object`, `User|mixed`, `object`, an undeclared class or a template type keeps the type and checks it has without plugins. The same holds for `MagicPropertyCapability`.
  `$object_type` is the type of the object (instance call) or of the class expression (static call, e.g. `class-string<Foo>` for `$class::name()`), with all of its types. For a union, the method is called for each class of the union.
  The returned method is used for the call: the arguments are checked against its parameters, its flags decide whether it is static and public, and its return type is the type of the call. Set a closure with `setDependentReturnTypeClosure()` for a type that depends on the arguments. PHP passes the arguments of a call that it sends to `__call()`/`__callStatic()` in an array, so the returned method should have no reference parameters. The first plugin that returns a method wins; return `null` to leave the call to Phan (the `@mixin` copy, the inaccessible method, or the magic method itself, as without plugins).
  If a call on a union of classes gets a method from a plugin for one class, and for another class of the union a plugin returned `null` (or a method whose result for the call is empty), the plugin's method is used neither for the type of the call (which is unknown) nor for checking its arguments (Phan looks up the methods as without the plugins).
  It may be called more than once for the same call, and must not emit issues. A plugin that infers a result by analyzing code (e.g. a method body) must expect to be asked again for the same call while it does so (a method that calls itself): record the entry as unknown before computing it. A plugin that caches results must reset its caches for each analysis (the daemon and the language server analyze several times in one process): `getReturnTypeOverrides()` is called at the start of each analysis.
* [\Phan\PluginV3\MagicPropertyCapability](https://github.com/phan/phan/blob/v6/src/Phan/PluginV3/MagicPropertyCapability.php)
  provides `getMagicPropertyType(CodeBase $code_base, Context $context, Clazz $class, UnionType $object_type, string $property_name): ?UnionType` (since 6.1.0), the type of a read of `$obj->name` that PHP sends to `__get()`: the class has `__get()` and no property `name` (neither declared nor `@property`), so Phan would use the return type of `__get()`. (LaravelPlugin uses it for the relation properties of Eloquent models.)
  It is called for reads only (not for writes, `isset()` or `unset()`), once for each class of the object's type; the type is used only if every class gets one. Return `null` to keep the type of `__get()`. It must not emit issues. The type that a plugin returns is used as a phpdoc type only: the real type of the read stays the real return type of `__get()` (none, or `mixed`, for most classes), since a plugin's type is not checked at run time. Redundant and impossible condition checks, which use real types, are therefore not affected by it.

As the method names suggest, they analyze (Or return the class name of a Visitor that will analyze) AST nodes, classes, methods and functions; and pre-analyze AST nodes, respectively.

When issues are found, they can be emitted to the log via a call to `emitIssue`.

```php
$this->emitIssue(
    $code_base,
    $context,
    'PhanPluginMyPluginType',
    "Issue message template associated with the issue.",
    []  // optional template args
);
```

where `$code_base` is the `CodeBase` object passed to your hook, `$context` is the context in which the issue is found (such as the `$context` passed to the hook, or from `$class->getContext()`, `$method->getContext()` or `$function->getContext()`, a name for the issue type (allowing it to be suppressed via @suppress) and the message to emit to the user.

The emitted issues may also have format strings (same as recent releases of Phan with V1 support), and the same types of format strings as [`\Phan\Issue`](https://github.com/phan/phan/blob/v6/src/Phan/Issue.php) (E.g. in [`\UnusedSuppressionPlugin`](https://github.com/phan/phan/blob/v6/.phan/plugins/UnusedSuppressionPlugin.php)

```php
$this->emitIssue(
    $code_base,
    $element->getContext(),
    'UnusedSuppression',
    "Element {FUNCTIONLIKE} suppresses issue {ISSUETYPE} but does not use it",  // This type of format string lets ./phan --color colorize the output
    [(string)$element->getFQSEN(), $issue_type]
);
```

A shorthand was added to emit issues from visitors such as PluginAwareAnalysisVisitor or PluginAwarePreAnalysisVisitor, via `$this->emit(issue type, format string, [args...], [...])` (Implicitly uses global codebase and current context),
or `$this->emitPluginIssue(CodeBase, Context, issue type, format string, [args...], [...])`. See [`InvalidVariableIssetVisitor`](https://github.com/phan/phan/blob/v6/.phan/plugins/InvalidVariableIssetPlugin.php) for an example of this.

Since 6.1.0, `emitIssue()` and `emitPluginIssue()` return the `IssueInstance` they emitted instead of `void`. A plugin that overrides one of them with the return type `void` must change it.

Since 6.1.2, a placeholder of the template can be marked with `:nodedup`, e.g. `{TYPE:nodedup}`. Phan ignores the marked parts when it checks whether two issues of the same type on the same line of a file are duplicates, and reports only the one with the shortest message. Use it for a part that can differ between two analyses of the same code, such as an inferred type:

```php
$this->emitPluginIssue(
    $this->code_base,
    $this->context,
    'PhanPluginMyPluginType',
    'Saw {CODE} of type {TYPE:nodedup} but expected {TYPE}',
    [$code, $inferred_type, $expected_type]
);
```

Two such issues on one line with the same `{CODE}` and the same expected type are reported once, whatever the inferred types are. Issues that differ in a part without the marker are all reported. The marker works on `{NAME}` placeholders, not on directives such as `%s`. Phan uses it for the inferred type in its argument, return and property type mismatch issues ([#5750](https://github.com/phan/phan/issues/5750)).

Versions before 6.1.2 do not know the marker and warn about an unexpected argument count, so a plugin that uses it needs Phan 6.1.2 or newer.

# Reference Material

When writing plugins, you'll likely need to understand a few concepts.
The following contains some material that may be useful.
You can learn more from the [Developer's Guide to Phan](https://github.com/phan/phan/wiki/Developer%27s-Guide-To-Phan)

## Node
A `Node` is an AST node returned from the [php-ast](https://github.com/nikic/php-ast) PHP extension. You can [read more about its interface in its README](https://github.com/nikic/php-ast#api-overview). You'll also find many references to `Node` that can be copied throughout the Phan code base.

## Clazz
The [Clazz](https://github.com/phan/phan/blob/v6/src/Phan/Language/Element/Clazz.php) class contains things you'll need to know about a class such as its FQSEN (fully-qualified structural element name), name, type, context, and flags such as `isAbstract`, `isInterface`, `isTrait`, etc.

## Method
The [Method](https://github.com/phan/phan/blob/v6/src/Phan/Language/Element/Method.php) class contains things you'll need to know about methods such as its FQSEN, name, parameters, return type, etc..

## Func
Similarly, the [Func](https://github.com/phan/phan/blob/v6/src/Phan/Language/Element/Func.php) class contains things you'll need to know about functions.

## Analyzing a function or method body on demand

A plugin that needs the result of analyzing another function or method (for example, to follow values into a callee) can analyze its body with
`analyzeWithPluginRecursionLimit()` of [Method](https://github.com/phan/phan/blob/v6/src/Phan/Language/Element/Method.php) and [Func](https://github.com/phan/phan/blob/v6/src/Phan/Language/Element/Func.php) (from the [Analyzable](https://github.com/phan/phan/blob/v6/src/Phan/Analysis/Analyzable.php) trait):

```php
// in a visitor of the plugin; $func is a Method or Func with a body
$func->analyzeWithPluginRecursionLimit($func->getContext(), $this->code_base, 5);
```

Unlike `analyze()`, which is limited by the config setting `maximum_recursion_depth` (default 2) and counts towards it, these calls have their own depth, limited by the `$max_depth` that the plugin passes:

- A call is not blocked when Phan is at its own maximum depth, and does not use up any of Phan's depth. The analyses that Phan does itself inside the body (e.g. of a called method with the types of the arguments) are done or skipped as they would be at the depth Phan was at.
- The parameters have their declared types in the body, also when the call is made while Phan is analyzing a function with the types of the arguments (for an inherited method, those of the method that declares the body).
- A method that Phan has marked as already analyzed for its next visit (after it analyzed the method early to find its static property modifications) is still analyzed, and the mark is kept for Phan.
- `$max_depth` is the only protection against infinite recursion (a function that calls itself, when the plugin analyzes each callee): the body is not analyzed if `$max_depth` of these calls are already in progress. As for Phan's own depth, the depth is counted separately for methods and for functions/closures.
- Phan does not remember what was analyzed: avoiding repeated work (e.g. not analyzing the function that is already being analyzed) is up to the plugin.
- Like `analyze()`, it does nothing in quick mode, for a function-like without a node, or for a closure with `use` variables.

The body is analyzed with all plugins, and issues found in it are emitted as usual (at the lines of the body).

## Context
A [Context](https://github.com/phan/phan/blob/v6/src/Phan/Language/Context.php) is a thing defined for every line of code that tells you which file you're in, which line you're on, which class you're in, which methods, function or closure you're in and the [Scope](https://github.com/phan/phan/blob/v6/src/Phan/Language/Scope.php) that is available to you which contains all local and global variables.

## UnionType
A [UnionType](https://github.com/phan/phan/blob/v6/src/Phan/Language/UnionType.php) is a set of [Type](https://github.com/phan/phan/blob/v6/src/Phan/Language/Type.php)s defined for an object such as `int|string|DateTime|null`. [You can read more about UnionTypes here](https://github.com/phan/phan/wiki/About-Union-Types).

You'll likely find yourself getting types frequently via a call to [`UnionTypeVisitor::unionTypeFromNode(...)`](https://github.com/phan/phan/blob/2.0.0/src/Phan/AST/UnionTypeVisitor.php#L116-L186) such as with:

```php
$union_type = UnionTypeVisitor::unionTypeFromNode($code_base, $context, $node);
```

which provides you with the union type of the statement defined by the AST node `$node`.

## ContextNode

A [ContextNode](https://github.com/phan/phan/blob/v6/src/Phan/AST/ContextNode.php) contains a lot of useful functionality, such as locating the definition of an element from a reference (class, function-like, property, etc) in a Context,
or getting an equivalent PHP value for a given Node.
([`PregRegexCheckerPlugin`](https://github.com/phan/phan/blob/v6/.phan/plugins/PregRegexCheckerPlugin.php) uses that).

## CodeBase
A [CodeBase](https://github.com/phan/phan/blob/v6/src/codebase.php) is a thing containing a mapping from all FQSENs (fully qualified structural element names) to their associated objects (Classes, Methods, Functions, Properties, Constants).

You can use the CodeBase to look up info on any objects you find references to.
More typically, you'll need to keep the `$code_base` around to pass it to all of Phan's methods.

---

# Implementing Automatic Fixes

Plugins can support the `--automatic-fix` CLI flag by implementing `AutomaticFixCapability`. When Phan runs with `--automatic-fix`, it calls each fixer closure with the issue instance and the cached file content, then applies the returned byte-range edits in-place.

> **Note:** Automatic fix requires the polyfill parser for source location information. Run Phan with `--force-polyfill-parser-with-original-tokens` when using `--automatic-fix`.

## How it works

`getAutomaticFixers()` returns a map from issue type name to a fixer closure:

```php
use Phan\Plugin\Internal\IssueFixingPlugin\FileEditSet;

class MyPlugin extends PluginV3 implements AutomaticFixCapability
{
    public function getAutomaticFixers(): array
    {
        return [
            'PhanPluginMyIssue' => static function (
                CodeBase $code_base,
                FileCacheEntry $cached_file,
                IssueInstance $instance
            ): ?FileEditSet {
                // Return null if this instance can't be fixed automatically.
                // Otherwise return a FileEditSet describing the bytes to change.
                $line = $instance->getLine();
                // ... locate the bytes to change using $cached_file ...
                return new FileEditSet([
                    new FileEdit($byte_offset, $byte_length, $replacement_string),
                ]);
            },
        ];
    }
}
```

## FileEditSet and FileEdit

- `FileEdit($offset, $length, $replacement)` — replace `$length` bytes starting at `$offset` with `$replacement`. Use `$replacement = ''` to delete.
- `FileEditSet($edits)` — a collection of `FileEdit` objects. Edits must not overlap.

## Real-world example

[`PHPDocRedundantPlugin`](https://github.com/phan/phan/blob/v6/.phan/plugins/PHPDocRedundantPlugin.php) implements `AutomaticFixCapability` and delegates to [`PHPDocRedundantPlugin/Fixers.php`](https://github.com/phan/phan/blob/v6/.phan/plugins/PHPDocRedundantPlugin/Fixers.php), which uses the tolerant-php-parser to locate and delete redundant doc comment tokens.
