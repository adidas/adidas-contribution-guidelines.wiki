# CSS coding guidelines and conventions

The rules defined in the [Google CSS style guide][css-google-style-guide] are the same as adidas company has defined. The Google style guide is a good reading to know CSS guidelines and good practices as well.

Another good document for CSS good practices is the [code guide by @mdo][css-code-guide-mdo].

- [Conventions](#conventions)
    - [Class names](#class-names)
    - [Comments](#comments)
    - [Blank lines and indentation](#blank-lines-and-indentation)
    - [Commented code](#commented-code)
- [BEM - Block Element Modifier methodology](#bem---block-element-modifier-methodology)
- [CSS preprocessors](#css-preprocessors)
- [Linting tools](#linting-tools)
- [Links of interest](#links-of-interest)

## Conventions

List of main rules, customized ones and examples.

### Class names

- Always use classes instead of identifier selectors.
- Use meaningfull names but short as possible.
- Use namespaces in order to wrap classes inside a blocks to avoid collisions among _private_ classes defined in different modules.
    - Using for example the module name to which affects as prefix.
- Naming conventions: `kebab-case`.
    - Lowercase names.
    - Use `-` as separator.

**Note:** using BEM methodoloty the `_` separator is a valid character, see [BEM - Block Element Modifier methodology](#bem---block-element-modifier-methodology) section.

#### Examples

```css
/* invalid CSS class-names and selector */
#moduleNameClassName {
  color: #fff;
}

.moduleNameClassName {
  color: #fff;
}

.module_name_class_name {
  color: #fff;
}
 
/* valid CSS class-names */
.module-name-class-name {
  color: #fff;
}

.module-name-class-name .element-class {
  color: #fff;
}
```

### Comments

- Use only the multi-line type comments.
- One line comments are not supported by CSS parsers.

```css

// invalid CSS class comment
.module-name-class-name {
  color: #fff; // Invalid CSS property comment.
}
 
/*
 * Valid CSS class comment. Long description broken in
 * multiple lines.
 */
.module-name-class-name {
  color: #fff; /* valid CSS property comment */
}
 
/* valid CSS class comment */
.module-name-class-name {
  color: #fff; /* valid CSS property comment */
}
```

### Blank lines and indentation

It is a good practice to separate different classes using blank lines in order to have a more understandable CSS.

- Add a blank line after every class.
    - For classes that depends on the same selector is recommended as well but not mandatory.
- Properties indented using 2 whitespaces -1 tab-.

```css
/* using CSS with the same class as selector (no blank lines) */
.module-name-class-name {
  color: #fff;
}
.module-name-class-name .element-class {
  color: #fff;
}
.module-name-class-name .other-element-class {
  color: #fff;
}

/* different classes */
.module-name-class-name {
  color: #fff;
}
.module-name-class-name .element-class {
  color: #fff;
}

.other-module-name-class-name {
  color: #fff;
}
```

### Commented code


## BEM - Block Element Modifier methodology


## CSS preprocessors


## Linting tools


## Links of interest

- [CSS Google Style Guide [Google GitHub IO]][css-google-style-guide]
- [CSS Code Guide by @mdo [Codeguide]][css-code-guide-mdo]

[css-google-style-guide]: https://google.github.io/styleguide/htmlcssguide.html
[css-code-guide-mdo]: http://codeguide.co/#css
