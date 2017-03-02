> Code style guidelines that apply to all programming languages at XLN Audio

## Table of Contents 
1. [The Golden Rule](#the-golden-rule)
1. [Filenames](#filenames)
1. [Whitespace](#whitespace)
1. [PHP/JS/CSS: Comments](#phpjscss-comments)
1. [PHP/JS: Variables & Objects](#phpjs-variables-objects)

---

## The Golden Rule
Follow the style of the file you're in. It's more important to be contextually correct than it is to be absolutely correct.

**[⬆ back to top](#table-of-contents)**



## Filenames
Filenames should be **lower-case** and **hyphen-delimited**

```css
my-directory/
|
|– my-directory-sub/
|   |– my-file.css    
```

**[⬆ back to top](#table-of-contents)**



## Whitespace
* Code MUST use 4 spaces for indenting, not tabs.
* Lines SHOULD be 80 characters or less with a 120 character soft limit and no hard limit.
* Blank lines MAY be added to improve readability.

**PHP/JS:**

* There MUST be one space before and after the parenthesis in control statements.
* Function calls MUST have no space before and one space after the parenthesis.
* Spaces MUST NOT be used inside parenthesis and brackets
* Spaces MUST be used between operators and curly braces.
* Files MUST end with a single newline character.
* Blank lines SHOULD be used between a block and the next statement.
* Blocks MUST NOT be padded in the beginning and end with blank lines.

**PHP:**
```php
function welcomeMessage($userName) {
    return "Hello $userName, thanks for visiting";
}

if ($user->loggedIn) {
    echo welcomeMessage($user->name);
}

$totalSum = $a + $b - $c;

```
**JS:**
```js
const user = { name: 'john doe' };
```

**[⬆ back to top](#table-of-contents)**



## PHP/JS/CSS: Comments
* Single line comments MUST be written as `// ` with a space after the last slash.
* You MUST place a new line before the comment unless it's the first line of a block.

```php
if (true) {
    // First line of block, no new line
    $a = "foo";

    // New line before comment
    echo $a;
}
```

* Multiline comments MUST be written as `/** */`, each new line starts with a single space and an asterisk ` *`.
```php
/**
 * This is
 * a multiline
 * comment
 */
```

**[⬆ back to top](#table-of-contents)**



## PHP/JS: Variables & Objects
* Variables and objects MUST be written in `camelCase`.
* You MUST NOT chain multiple variable assignments.

**PHP**
```php
$user = new User();
$userProductArray $user->getProductArray();
```
**JS**
```js
const user = new User();
const userProductArray = user.getProductArray();
```

**[⬆ back to top](#table-of-contents)**