1. [Syntax](#syntax)
2. [Structure](#structure)
3. [Files](#files)
4. [BEM](#bem)
5.

<hr>

# Syntax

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

### Capitalization
Selectors, properties and values shall never be capitalised, except for following exceptions:
- Hex-values must be capitalised: #FFFFFF instead of #fff

### Prefixes
Don't declare any vendor-specific prefixes. Codekit will add them if needed.
Make sure **Run Autoprefixer on the CSS file** is enabled for your SCSS files.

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
- imports of other files
- Global styles (star-selector, body, html,... )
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