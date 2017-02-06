1. [Syntax](#syntax)
2. [Structure](#structure)
3. [Files](#files)
4. [BEM](#bem)
5. [Extra class conventions](#extra-class-conventions)

<hr>

# How to start
Planning for CSS development isn't that different than any other Web development. A solid foundation starting point is critical.

Before coding, you should always:
- Review the design.
- Plan around technical constraints.
- Check which elements are used and reused on the website
- Find out which element are variants on other elements

# Box-model

To simplify CSS authoring, we set the box-sizing attribute to border-box for all page elements.
```css
* {
    box-sizing: border-box;
}
```

# Syntax

### naming
This is probably the most important thing in these guidelines. Use semantically correct names for your classes. In the lifetime of a project the styling or behavior of elements can change. We also strive to develop reusable modular code, so **think** about the elements and their names
```html
⛔ <div class="float-left">
⛔ <div class="blue">
⛔ <div class="template-4">
```
Names should also be readable. The project you are working on can and will be changed by one of your fellow colleague developers. Make it as easy as possible to read your code.
```html
⛔ <div class="btn"> /* I know, bootstrap uses this */
⛔ <div class="thingie">
⛔ <div class="t-12-right">
```

## Modular
We only use classes to define our elements. Since we are building modular components, they can be used multiple times on one page. ID's mess with your specificity, so they should be avoided at all times.
*Exception*: for our frame (header/footer/main area) it is allowed to use an ID if needed.

### SCSS
We use SCSS for writing CSS. We compile to CSS with CodeKit. Use the default starterskit for all projects.

### indentation
We use soft tabs with 2 spaces. See [[tools|Tools-&-settings]]

### Anatomy of a ruleset
This is how a default ruleset must look like

```css
[selector], [selector--modifier],
[other-selector] {
  [property]: [value];
  [property]: [value];
  [child-selector] {
    [property]: [value];
  }
}
```
This defines a good ruleset:
- related selectors on the same line, other on a new line each
- opening brace on the same line as the last selector (and a space before)
- properties and values on the same line, with a space after the delimiter
- every declaration is ended with a semi-colon (;)
- each declaration gets a new line and is aligned left.
- closing brace on a new line
- in SCSS a selector can be nested. Use this to encapsulate child selectors.

**One exception**: similar rulesets that have only one similar declaration:

```css
.ico--home   {  background-position:   0px 0px; }
.ico--user   {  background-position: -30px 0px; }
.ico--edit   {  background-position: -60px 0px; }
.ico--delete {  background-position: -90px 0px; }
```

Here we put the declaration on the same line as the selector, and align all properties and values for better readability.

### Naming
- Selectors, properties and values shall never be capitalised, except for following exception: Hex-values must be capitalised: #FFFFFF instead of #fff
- Do not use camelCasing
- when a class has multiple words, divide them with a dash (not an underscore)

### Prefixes
Don't declare any vendor-specific prefixes. Codekit will add them if needed.
Make sure **Run Autoprefixer on the CSS file** is enabled for your SCSS files.

### Units
- use shorthand ```padding: 0 15px``` instead of ```padding: 0 15px 0 15px```
- use 0 without units if possible

### shorthand
We strive to use shorthand values for properties as margin, padding or background of needed. Don't be too strict on this rule.

### whitespace
Put one line of whitespace before and after each structure-comment and between all declarations without any relation.
```css
/*------------------------- MODULE: news item ---------------*/

.news {
  ...
}
.news--breaking {
  ...
}

.blog {
  ...
}
```  
_ although, in previous example I would nest the ```&--breaking``` declaration in the ```.news``` declaration_

### !important
There is only one use-case for using !important: when overruling inline-CSS from a third-party developer (for plugins as addthis,...).
If you need !important to overrule your own CSS, you did something wrong. [Read about specificity](https://www.smashingmagazine.com/2007/07/css-specificity-things-you-should-know/) for solutions to fix this mess.

<hr>

# Structure
> Your CSS is gonna be a lengthy file. So it's necessary to make a rigid structure. Use comments and common sense to make sure your fellow developers understand and easily find everything they need in your CSS.

### File head

```css
/*---------------------------------------------------
  TITLE OF THE FILE
  ---------------------------------------------------
  Description
  Author: your name
  Date: date of the creation
  ---------------------------------------------------*/
```  

### CSS organisation with comments
Use a consistent hierarchy to structure your CSS file.

We have 2 ways to use comments for hierarchy.

First, use these **sections** in order specificity:
- CSS reset if needed
- imports of other files (frameworks, variables, mixins)
- Global styles (body, html, containers )
- Global styles for elements (headers, basic elements,... )
- CSS for the frame: header & footer
- Components
- import of print CSS

To define those parts of the CSS, use these kinds of comments:

```css
/* MODULES
-------------------------------------------------------------------------------- */
```  

Second, use these to make an even better structure:

```css
/*------------------------- MODULE: news item ---------------*/
```  

When you make additions to an old project from a colleague, don't forget to add your name and the date:

```css
/*------------------------- MODULE: news item ---------------*/
/* added by Jonas on 3/02/2017 */
```

Don't forget you can still use comments to explain or temporarily disable certain parts of code
```css
body {
  height: 100%; /* need for full background photo */
}
/* not true anymore
.michaeljackson {
  color: @brown;
}
*/
```

### Media queries
We define media-queries where needed. This means that you can have the same mediaquery a few times in one file.
If a **module** or global style needs a mediaquery, just put it in like this. Use one specific query for one module. SCSS will handle this just right:
```css
.news-item {
  .news-item__title {
    ...
  }
  @media screen and (min-width: 600px) {
    .news-item {
      .news-item__title {
        ...
      }
    }
  }
}
```
_Exception: print mediaqueries are stored in its dedicated file._

# Body class
Try to avoid html/body/container-classes. The principle of modular CSS is that you put the class on it's designated module. There's mostly no need for general classes. Exception: for differences in the layout of the whole page (as a sort of theme).

# BEM
> BEM is a highly useful, powerful, and simple naming convention that makes your front-end code easier to read and understand, easier to work with, easier to scale, more robust and explicit, and a lot more strict.

BEM is a simple naming convention that you can use to write understandable, reusable CSS.

### modular
BEM stands for Block - Element - Modifier. You define independent blocks, with it's own CSS, so your blocks are modular and reusable. The principle of modular building with modifiers makes it ease to adapt and change your CSS if needed.

**Block**: a Block is a standalone entity, a module, that encapsulates behavior and styling. Give this a meaningful, semantically correct name.
**Element**: an Element is a child of a block, that is semantically dependent of that Block. We give this the same name as the Block, and append the element, divided by 2 underscores: ```**__**```
**Modifier**: a Modifier is a variant of the Block, so you can change the appearance or the behavior of that Block. Same naming convention as an Element, but with two dashes: ```**--**```

```html
<div class="news-item news-item--highlight">
  <h3 class="news-item__title">Title of the news item</h3>
  <div class="news-item__content">
    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus faucibus, velit ut tristique rutrum, tellus odio elementum augue, a fringilla turpis leo ac lectus.</p>
  </div>  
</div>
<div class="news-item">
  <h3 class="news-item__title">Title of the news item</h3>
  <div class="news-item__content">
    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus faucibus, velit ut tristique rutrum, tellus odio elementum augue, a fringilla turpis leo ac lectus.</p>
  </div>  
</div>
```

### Properties

**Blocks** can be nested within blocks, but they keep their own properties. If you need extra styling or behaviour, you can add a modifier (only if used elsewhere) or make it _also_ and element of the parent block. In the example below, we used both in the 'read-more'-link:
```html
  <div class="news-item">
    <h3 class="news-item__title">Title of the news item</h3>
    <a class="news-item__readmore button button--secondary">read more</a>
  </div>
```

A block can have multiple **Elements** (even duplicates) and can be nested. They can not exist on it's own, but are optional.
```html
  <div class="news-item">
    <h3 class="news-item__title">Title of the news item</h3>
    <div class="news-item__content">
      <img class="news-item__content__photo" src="...">
      <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus faucibus, velit ut tristique rutrum, tellus odio elementum augue, a fringilla turpis leo ac lectus.</p>
    </div>  
  </div>
```

A **modifier** can not be nested, and the modifier-class can not be used in child elements. You can style all elements with the modifier class on the parent, or use another modifier on the child.

⛔ DON'T
```html
  <div class="news-item news-item--highlight">
    <h3 class="news-item--highlight__title">Title of the news item</h3>
    ...
  </div>
```
✅ DO
```html
  <div class="news-item news-item--highlight">
    <h3 class="news-item__title">Title of the news item</h3>
    ...
  </div>
  <!-- OR as an alternative, but not recommended  -->
  <div class="news-item news-item--highlight">
    <h3 class="news-item__title news-item__title--highlight">Title of the news item</h3>
    ...
  </div>
```
Modifiers should only modify the current Block (or element) and it's children elements, but in no case it's children Blocks. For example: the modifier on the ```.news-item``` can never change the styling of the button in it:
```html
  <div class="news-item--highlight">
    <h3 class="news-item__title">Title of the news item</h3>
    <a class="button">read more</a>    
  </div>
```

### combination with SCSS
The BEM methodology is perfect to be combined with preprocessors. You can include classes in another class and combine classnames with the ampersand-symbol.

```css
.header {
  &__link {
    &, &:hover, &:focus {
      text-decoration: none;
    }
  }
  &__search {
    ...
  }
}
// compiled code
.header__link,
.header__link:hover,
.header__link:focus {
  text-decoration: none;
}
.header__search {
  ...
}
```

**best practices**
- use a block name just once, this not only structures your file, but emphasizes the modular nature of the element
- elements and modifiers are second level selectors
- each element can have another child element and/or modifiers
- never include a different block element with a similar name

⛔ DON'T
```css
.block {
  &__element {
    ...
  }
  &__modifier {
    ...
  }
  &-name {
    &__element {
      ...
    }
  }
}
```
✅ DO
```css
.block {
  &__element {
    ...
    &:hover, &:focus {
      ...
    }
  }
  &__modifier {
    ...
  }
}
.block-name {
  &__element {
    ...
  }
}
```

### Read more about BEM
- very comprehensive explanation of BEM: [www.bem.info](https://en.bem.info/methodology/quick-start/)
- Battling BEM: 10 Common Problems And How To Avoid Them: [on smashing magazine](https://www.smashingmagazine.com/2016/06/battling-bem-extended-edition-common-problems-and-how-to-avoid-them/)

# Extra class conventions

### State
We define a state with the ```.is-```-class. This will mostly be used if triggered by an action (javascript) or to define something is active (in a menu).
```html
  <div class="accordeon">
    <div class="accordeon__item is-open">
      <h3 class="accordeon__title">Title</h3>
      <div class="accordeon__content">content</div>
    </div>
    <div class="accordeon__item">
    </div>
  </div>
```
More possibilities for state-classes: ```is-active``` ```is-open``` ```is-hidden``` ```is-focus``` ```is-scrollable```
As seen above, ```is-focus``` is grammatically incorrect, but keeps it standardized.

### javascript
You can use dedicated javascript-classes to define which element needs interactivity. This can be used in addition to other classes. They use this naming convention: ```.js-```. Using this convention we can separate interactivity and styling. Be sure to never use this class in your CSS, but only in your javascript.
```html
  <div class="accordeon js-accordeon">
    <div class="accordeon__item">
      <h3 class="accordeon__title">Title</h3>
      <div class="accordeon__content">content</div>
    </div>
  </div>
```

# Best practices

Margin between elements, always use margin below (cfr. modular)
