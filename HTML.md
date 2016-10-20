1. [Syntax](#syntax)
2. [Structure](#structure)
3. [Semantics & accessibility](#semantics--accessibility)
4. [Forms](#forms)
5. [Doctype & head](#doctype--head)

<hr>

# Syntax

### indentation
We use soft tabs with 2 spaces. See [[tools|Tools-&-settings]]

### Trailing slash

We don't write a trailing slash in self-closing elements

```html
⛔ <br />
⛔ <img src="logo.png" />
✅ <br>
✅ <link rel="stylesheet" href="css/style.css">
```

### Closing tags

Closing tags are optional for some elements, but we use closing tags at all times for readability

⛔ DON'T
```html
<ul>
    <li>Lorem
    <li>Ipsum
</ul>
```
✅ DO
```html
<ul>
    <li>Lorem</li>
    <li>Ipsum</li>
</ul>
```

### Attributes
Use double quotes for attributes, rather than single quotes (or even worse; no quotes).
```html
⛔ <div class=wrapper>
✅ <div class="wrapper">
```

### Indentation
Indent nested elements, except for inline elements.

⛔ DON'T
```html
<ul><li>Lorem <strong>ipsum</strong></li></ul>
```
✅ DO
```html
<ul>
  <li>Lorem <strong>ipsum</strong></li>
</ul>
```

### Capitalization

Write HTML in lowercase.

### Special characters

Only escape &, <, >, ", and ' with named character references

```html
& becomes &amp;
< becomes &lt;
> becomes &gt;
" becomes &quot;
' becomes &#39;
```

### Non-breakable spaces & soft hyphen

Use ```&nbsp;``` if something cannot stand at itself on a new line: for example in french some punctuation has a space before it.
For very long words, you can use ```&shy;``` to place a hyphen, only if needed.

```html
<p>Cet animal est vraiment gigantesque&nbsp;!</p>
<h1>Supercalifragilistic&shy;expialidocious</h1>
```

<hr>

# Structure
> Your HTML should be straightforward and readable by everyone. If needed, you can add comments to document your code, but this is optional and only necessary if something in your code needs more extra information.

### Comments

Only use comments if needed; if something would cause confusion for other developers, to hide elements from the markup (document with your name and why you commented it out) or for inline blocks of javascript.

```html
<!-- HIDDEN by Jonas on 20/10/2016 - only used in future versions
  <section class="promoted">
    ...
  </section>
-->

<!-- ADDTHIS CODE -->
  <script>
    ...
  </script>
<!-- END ADDTHIS CODE -->
```

### Indenting code

For readability, please indent all children of a parent, except if only one is present.

Escape ```&```, ```<```, ```>```, ```"```, and ```'``` with named character references

```html
<ul>
  <li><a href="#">info</a></li>
  <li>
    <ul>
      <li><a href="#" class="is-active">about us</a></li>
      <li><a href="#">our mission</a><li>
    </ul>
  </li>
</ul>
```


### CSS en JS files

Include CSS-files in the ```<head>``` and - if possible JS-files at the end of the ```<body>```. Don't use the type-attribute (Per HTML5 spec, there is no need to specify a type).
```html
<head>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  ...
  <script src="javascript.js"></script>
</body>
```
### Inline style en scripts

There is no need to use inline styles or scripts, except for third-party tools (addthis, analytics,...).

<hr>

# Semantics & accessibility

### Use correct HTML for it's purpose
Use elements for what they have been created for. For example: use ```H1```, ```H2```, ```H3```,... for headings and structure in your content, use ```<a>``` for a link, ```<button>``` for an action. a ```<div>``` is not accessible, so don't use it to attach an event in javascript.

⛔ DON'T
```html
<div onclick="">Click here</div>
<a href="#">Submit this form</a>
```
✅ DO
```html
<a href="#">Click here</a>
<button type="submit">Submit this form</button>
```

### Use headings for SEO, not for styling

The basic SEO-rules for SEO are simple: one ```<h1>``` for the title of the page, and the other headings for defining the main structure of your page. One exception: a onepager/landingpage can have multiple ```<h1>```'s, one for each section.
Sometimes the design is not conform this structure. That's why we always uses classes on headings for styling. This is also relevant in our philosophy of writing atomic CSS.

✅ DO
```html
<h1 class="title-1">Pagetitle</h1>
<h2 class="title-4">Subsection</h2>
<h3 class="title-2">Subtitle</h3>
```

### Use tables if needed, not for layout

Tables are used for tabular data. Even when it seems impossible to make responsive. Don't ever use tables for layout (are we still in the nineties?).

### alt on images

Always use ant alt-attribute on images. Use a descriptive text. If the image is purely decorative, leave the alt-attribute empty. The title-tag is optional, and only needed

⛔ DON'T
```html
<img src="../images/bike.jpg" alt="Photo">
```
✅ DO
```html
<img src="../images/bike.jpg" alt="A red bike parked against the wall">
```


### Use semantic elements
Don't use ```<b>```, ```<u>```, ```<i>``` or ```<s>```, which are style-tags. Use their semantic equivalents instead: ```<strong>```, ```<em>```, ```<del>``` or ```<ins>```

### Use HTML5 semantic elements for grouping

A small recap of the semantic elements:

- **```<header>``` and ```<footer>```:** represents a group of introductory or footer aids for the nearest semantic container. This can be the ```<body>```, an ```<article>```, ```<section>```, ```<aside>``` or even ```<nav>```.
- **```<nav>```:** a section of a page that links to other pages or to parts within the page: a section with navigation links. Best only used for the primary set of navigational links
- **```<main>```:** represents the main content of the page. Be aware: the content within ```<main>``` should be unique within the site.
- **```<section>```:** use this to define a general section in the page. This element should group a piece of content and has it's own heading-hierarchy (```<h1>``` to ```<h6>```). These can be nested.
- **```<article>```:** this contains a piece of content that can be on it's own; a blog post, a news item, a recipe, a widget,... This content is self-contained. As with a ```<section>```; the do need a heading and can be nested.
- **```<aside>```:** for complementary content such as sidebars.
- **```<figure>``` and ```<figcaption>```:** as with an ```<article>```; this should be a self-contained element. Not every image is a ```<figure>```. This can also be a quote, a piece of code or a diagram. A ```<figcaption>``` describes the <figure>

If possible, you should use one of these semantic elements for your page structure (instead of a ```<div>```). [More in depth information about these elements](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Using_HTML_sections_and_outlines).

Use [this flowchart](https://github.com/jonassalen/LUON-guidelines/blob/master/images/sectioning-flowchart.png) to decide which element you should use. (hint: a ```<div>``` is a valid option)

General practices:
- don't use a ```<section>``` as a wrapper, only use it if semantically correct.
- only use a ```<header>``` in an article if it is needed to group elements. Don't use it just around a ```<h2>```
- use ```<nav>``` only for the primary list of navigation links. Preferably not in the ```<footer>``` or ```<aside>```
- not every image is a ```<figure>```

### Avoid unnecessary HTML elements
Sometimes you want to add extra elements, just to use as a design-element. If there is no need for a real element (because it has a functionality or it needs it semantically), please use pseudo-elements.

⛔ DON'T
```html
<h1><span class="arrow-before">Title of the page</span></h1>
```
✅ DO
```html
<h1 class="title--arrow">(::before)Title of the page</h1>
```

<hr>

# Forms

### Labels

Every input field should have a ```<label>```. No exception. If you want to hide the label you can use the class .sr-only, so it will be still readable by screenreaders.

Preferably you wrap a ```<label>``` around an ```<input type="radio">``` or ```<input type="checkbox">``` and the label text. This will make sure the whole thing is clickable. For an textual input, make sure to relate the label and the input by using the for=""-attribute.

### placeholder

Never use a placeholder-attribute as a surrogate for a ```<label>```. Placeholders are not accessible and have a very bad user experience. The only exception may be forms with only one ```<input>```. Make sure the user has a clue while filling in the form fields, even when they are already filled by autocomplete.

### input types

Make use of the newer input types. These are not totally supported yet (I'm looking at you Microsoft), but can be a great progressive enhancement for newer browsers. The main advantage is validation and the specific keyboards while focussing on these fields on mobile browsers.

```html
<input type="number">
<input type="tel">
<input type="email">
<input type="url">
```

Please also use these attributes if applicable:

- **required**: usefull for validation
- **pattern**: defines a validation pattern by using a regular expression. [Some examples](http://www.html5pattern.com/)
- **minlength** & **maxlength**: sets the minimum and maximum character length
- **autocomplete**: only handy if you want to disable the browser-specific autocomplete
- **readonly** & **disabled**: self-explanatory
- **accept**: only for <input type="file">. Used to define the filetypes the 'select file'-dialog can accept. [more info](http://www.wufoo.com/html5/attributes/07-accept.html)

### validation

Please use the browser-supplied for validation. [More information on MDN](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Forms/Data_form_validation)
Use the :valid, :invalid and :required CSS pseudo-classes if possible, or add functionality with javascript.
Since IE9 doesn't support this kind of validation, make sure to also include [jquery validation](https://jqueryvalidation.org/documentation/)

For complete and safe validation, back-end development should also include server-side-validation.

<hr>

# Doctype & head

### Doctype

Add the right doctype to make sure the browser uses standards mode.

```html
<!DOCTYPE html>
```

### Lang-attribute

Use the lang-attribute to define the language the content is in. This can be overridden per element ```<p lang="fr">Acceuil</p>```. [W3 documentation](https://www.w3.org/International/questions/qa-choosing-language-tags)

```html
<html lang="nl">
...
</html>
```

You can use this in your CSS to make language-specific changes:

```css
[lang="fr"] {
...
}
```

### title & description


**title**: the title of the webpage. Mostly a combination of "title of the page - name of the website"

```html
<title>pagetitle - sitename</title>
```

**description**: a brief description of the website. Will be shown in Google searchresults. The content should be represented on the website for SEO purposes.

```html
<meta name="description" content="the website is about stuff.">
```

**favico**: generate with [faviconit](http://faviconit.com/) - just place it in the root-folder of your website.

⛔ DON'T
```html
<link rel="shortcut icon" href="favicon.ico">
```

### meta-tags

**character encoding**: use utf-8 to avoid using character entities
```html
<meta charset="UTF-8">
```

**viewport**: make scaling possible, set initial scale to 100% and initial width to the full width of the device
```html
<meta name="viewport" content="width=device-width,initial-scale=1">
```

**social meta-tags**: you can help facebook, twitter and other social media sites by adding some extra meta-tags to your website
- Facebook uses the opengraph protocol - [documentation](http://ogp.me/) - [debugger](https://developers.facebook.com/tools/debug/)

  ```html
  <meta property="og:url" content="">
  <meta property="og:type" content="website">
  <meta property="og:title" content="">
  <meta property="og:description" content="">
  <meta property="og:image" content=""> <!-- 1200x630 pixels -->
  ```

- Twitter uses cards - [documentation](https://dev.twitter.com/cards/overview) - [card validator](https://cards-dev.twitter.com/validator)

  ```html
  <meta name="twitter:card" content="summary">
  <meta name="twitter:site" content="@twitter-handle">
  <meta name="twitter:title" content="">
  <meta name="twitter:description" content="">
  <meta name="twitter:image" content="">
  ```

**device meta-tags**: tags for device-specific attributes
```html
<meta name="meta-apple-mobile-web-app-status-bar-style" content="default | black | black-translucent"> <!-- iOS status bar -->
<link rel="apple-touch-icon" href="apple-touch-icon.png"> <!-- 180x180 pixels -->
<meta name="theme-color" content="#db5945"> <!-- ANDROID chrome color -->
```

### other
- never use a ```<base href="">``` element
