> Code style guidelines that apply to all programming languages at XLN Audio

## Table of Contents 
1. [The Golden Rule](#the-golden-rule)
1. [Filenames](#filenames)
1. [PHP/JS/CSS: Comments](#php-js-css-comments)
1. [PHP/JS: Variables & Objects](#php-js-variables-objects)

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



## PHP/JS/CSS: Comments
Single line comments MUST be written as `// ` with a space after the last slash.
You MUST place a new line before the comment unless it's the first line of a block.

```php
if (true) {
    // First line of block, no new line
    $a = "foo";

    // New line before comment
    echo $a;
}
```

Multiline comments MUST be written as `/** */`, each new line starts with a single space and an asterisk ` *`.
```php
/**
 * This is
 * a multiline
 * comment
 */
```

**[⬆ back to top](#table-of-contents)**



## PHP/JS: Variables & Objects
Variables and objects MUST be written in `camelCase`.
You MUST NOT chain multiple variable assignments.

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