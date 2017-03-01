> PHP coding standards compiled from PHP-FIG

## Table of Contents 
1. [PSR-1: Basic Coding Standard](#psr-1-basic-coding-standard)
2. [PSR-2: Coding Style Guide](#psr-2-coding-style-guide)
3. [PSR-4: Autoloader](#psr-4-autoloader)

---

## PSR-1: Basic Coding Standard

* Files MUST use only `<?php ?>` and `<?= ?>` tags.
* Files MUST use only UTF-8 without BOM for PHP code.
* Files SHOULD either declare symbols (classes, functions, constants, etc.) or cause side-effects (e.g. generate output, change .ini settings, etc.) but SHOULD NOT do both.
* Namespaces and classes MUST follow an "autoloading" PSR: [PSR-0, PSR-4].
* Class names MUST be declared in `StudlyCaps`.
* Class constants MUST be declared in all upper case with underscore separators.
* Method names MUST be declared in `camelCase`.

**[⬆ back to top](#table-of-contents)**



## PSR-2: Coding Style Guide

* Code MUST follow a "coding style guide" PSR [PSR-1].

**Files & Whitespace**
* All PHP files MUST use the Unix LF (linefeed) line ending.
* All PHP files MUST end with a single blank line.
* There MUST NOT be trailing whitespace at the end of non-blank lines.
* Blank lines MAY be added to improve readability.
* Code MUST use 4 spaces for indenting, not tabs.
* The closing `?>` tag MUST be omitted from files containing only PHP.
* There MUST NOT be a hard limit on line length; the soft limit MUST be 120 characters; lines SHOULD be 80 characters or less.

**Namspace & Use Declarations**
* There MUST be one blank line after the `namespace` decalaration.
* All `use` declarations MUST go after the namespace declaration.
* There MUST be one `use` keyword per declaration.
* There MUST be one blank line after the `use` block.

```php
<?php
namespace Vendor\Package;

use FooClass;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

// ... additional PHP code ...
```

**Classes & Functions**
* PHP keywords (echo, if, else, break, etc.) MUST be in lower case.
* The PHP constants `true`, `false`, and `null` MUST be in lower case.
* _Visibility_
    * Property or method names SHOULD NOT be prefixed with a single underscore to indicate protected or private visibility.
    * Visibility MUST be declared on all properties and methods; `abstract` and `final` MUST be declared before the visibility; `static` MUST be declared after the visibility.
* _Classes_
    * Opening braces for classes MUST go on the next line, and closing braces MUST go on the next line after the body.
    * The `extends` and `implements` keywords MUST be declared on the same line as the class name.
    * The var keyword MUST NOT be used to declare a property.
    * There MUST NOT be more than one property declared per statement.
* _Methods_
    * Method names MUST NOT be declared with a space after the method name.
    * There MUST NOT be a space after the opening parenthesis or before the closing parenthesis.
    * In the argument list, there MUST NOT be a space before each comma, and there MUST be one space after each comma.
    * Method arguments with default values MUST go at the end of the argument list.
    * Opening braces for methods MUST go on the next line, and closing braces MUST go on the next line after the body.
```php
class ClassName extends ParentClass implements \ArrayAccess, \Countable
{
    public $foo = null;

    public function fooBarBaz($arg1, &$arg2, $arg3 = [])
    {
        // method body
    }
}
```
* _Function Calls_
    * There MUST NOT be a space between the method or function name and the opening parenthesis.
    * There MUST NOT be a space after the opening or before the closing parenthesis.
    * The argument list MUST NOT have a space before each comma, and MUST have one space after each comma.

```php
bar();
$foo->bar($arg1);
Foo::bar($arg2, $arg3);
```

* _Control Structures_
    * Control structure keywords MUST have one space after them.
    * Opening parentheses for control structures MUST NOT have a space after them, and closing parentheses for control structures MUST NOT have a space before.
    * There MUST be one space between the closing parenthesis and the opening brace
    * Opening braces for control structures MUST go on the same line, and closing braces MUST go on the next line after the body.
    * The structure body MUST be indented once
    * The keyword `elseif` SHOULD be used instead of `else if` so that all control keywords look like single words.
    * There MUST be a `// no break` comment when fall-through is intentional in a non-empty case body.

```php
if ($expr1) {
    // if body
} else if ($expr2) {
    // else if body;
}
```

* _Closures_
    * Closures MUST be declared with a space after the `function` keyword, and a space before and after the `use` keyword.
    * Argument lists and variable lists MAY be split across multiple lines, where each subsequent line is indented once.

```php
$closureWithArgs = function ($arg1, $arg2) {
    // body
};

$closureWithArgsAndVars = function ($arg1, $arg2) use ($var1, $var2) {
    // body
};
```

---

**General Code example:**
```php
<?php
namespace Vendor\Package;

use FooInterface;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

class Foo extends Bar implements FooInterface
{
    public function sampleMethod($a, $b = null)
    {
        if ($a === $b) {
            bar();
        } elseif ($a > $b) {
            $foo->bar($arg1);
        } else {
            BazClass::bar($arg2, $arg3);
        }
    }

    final public static function bar()
    {
        // method body
    }
}

```

**[⬆ back to top](#table-of-contents)**



## PSR-4: Autoloader

* A fully qualified class name has the following form:
    * `\<NamespaceName>(\<SubNamespaceNames>)*\<ClassName>`
    * The fully qualified class name MUST have a top-level namespace name, also known as a "vendor namespace".
    * The fully qualified class name MAY have one or more sub-namespace names.
    * The fully qualified class name MUST have a terminating class name.
    * Underscores have no special meaning in any portion of the fully qualified class name.
    * Alphabetic characters in the fully qualified class name MAY be any combination of lower case and upper case.
    * All class names MUST be referenced in a case-sensitive fashion.

* When loading a file that corresponds to a fully qualified class name ...

    * A contiguous series of one or more leading namespace and sub-namespace names, not including the leading namespace separator, in the fully qualified class name (a "namespace prefix") corresponds to at least one "base directory".
    * The contiguous sub-namespace names after the "namespace prefix" correspond to a subdirectory within a "base directory", in which the namespace separators represent directory separators. The subdirectory name MUST match the case of the sub-namespace names.
    * The terminating class name corresponds to a file name ending in `.php`. The file name MUST match the case of the terminating class name.
* Autoloader implementations MUST NOT throw exceptions, MUST NOT raise errors of any level, and SHOULD NOT return a value.

**[⬆ back to top](#table-of-contents)**