> PHP coding standards compiled from PHP-FIG

## Table of Contents 
1. [PSR-1: Basic Coding Standard](#psr-1-basic-coding-standard)
2. [PSR-2: Coding Style Guide](#psr-2-coding-style-guide)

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
* The `extends` and `implements` keywords MUST be declared on the same line as the class name.
* Opening braces for classes MUST go on the next line, and closing braces MUST go on the next line after the body.
* The var keyword MUST NOT be used to declare a property.
* There MUST NOT be more than one property declared per statement.
* Property or method names SHOULD NOT be prefixed with a single underscore to indicate protected or private visibility.
* Visibility MUST be declared on all properties and methods; `abstract` and `final` MUST be declared before the visibility; `static` MUST be declared after the visibility.
* Opening braces for methods MUST go on the next line, and closing braces MUST go on the next line after the body.
* Method names MUST NOT be declared with a space after the method name.
* There MUST NOT be a space after the opening parenthesis or before the closing parenthesis.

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

* Control structure keywords MUST have one space after them; method and function calls MUST NOT.
* Opening braces for control structures MUST go on the same line, and closing braces MUST go on the next line after the body.
* Opening parentheses for control structures MUST NOT have a space after them, and closing parentheses for control structures MUST NOT have a space before.

**Code example:**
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