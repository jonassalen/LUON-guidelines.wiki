1. [Syntax](#syntax)
2. [Doctype & head](#doctype--head)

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

# Doctype & head

### Doctype

Make sure you add the right doctype to make sure the browser uses standards mode.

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