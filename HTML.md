1. [Syntax](#syntax)
2. [Doctype & head](#doctype--head)
3. [Performance & semantics](#performance--semantics)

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

### Double quotes
Use double quotes around attributes at all times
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






# Doctype & head

### Doctype

Add the right doctype to make sure the browser uses standards mode.

```html
<!DOCTYPE html>
```

### Lang-attribute

Use the lang-attribute to define the language the content is in. This can be overridden per element ```<p lang="fr">Acceuil</p>```. [W3 documentation](https://www.w3.org/International/questions/qa-choosing-language-tags)

```html
<html lang="nl>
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






# Semantics

### Use correct HTML for it's purpose
Use elements for what they have been created for. For example: use H1, H2, H3,... for headings and structure in your content, use <a> for a link, <button> for an action. a div is not accessible, so don't use it to attach an event in javascript.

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

### Use tables if needed, not for layout
Tables are used for tabular data. Even when it seems impossible to make responsive. Don't ever use tables for layout (are we still in the nineties?).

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






# Comments

