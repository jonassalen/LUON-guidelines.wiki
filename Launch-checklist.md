# Launch checklist

Before delivering your work for back-end development, please tick of every check on this list.

* Validate your HTML: use the W3 validator to find errors in your HTML (https://validator.w3.org)
* Validate your CSS and JS: check the browser console or the output window of Codekit to find warnings and errors
* Add Microdata to useful content. Check schema.org for more info

## SEO
* Is there at least one `H1` and is there a good heading-structure? 
* Do you have a meaningful [[title and description|HTML#title--description]] ?
* Has every page it's own unique page-title? (genre: pagetitle - sitename)

## Social media and devices
* Do you have [[OpenGraph|HTML#meta-tags]]-metatags and share-images for the social media you're targetting? (facebook is a default)
* Did you add a favicon and a apple-touch-icon?

## Language
* Does the html lang-attribute reflect the language the page is written in?
* Is it a multi-language webpage? Add canonical links to the `<head>` and `hreflang` to the language-chooser

## Usability & accessability
* Do the images have a relevant name?
* Did you add the [[alt-attribute|HTML#alt-on-images]] to the images?
* Have you used HTML5-elements for [[semantics|HTML#use-html5-semantic-elements-for-grouping]] (and did you use them right?)
* Do all form-inputs have a dedicated `<label>`
* Is everything accessible with (only) the keyboard or touch-device?

## Page speed 
* Do you really need all those JS plugins?
* Can you ditch bootstrap (or parts of it)?
* Are the images optimized with [Tinyjpg](http://www.tinyjpg.com)?
* Are your images in the right file format? (JPG for photo's, PNG for illustrations, SVG for everything vector)
* Are external fonts or resources blocking the page-rendering?
* Check the [pagespeed-test](https://developers.google.com/speed/pagespeed/insights) from Google, and do your absolute best to implement the recommendations
 
## Extra! Extra! 
* Add Google Analytics
* Add Google Tag Manager if needed
* Add a Cookie-policy script if needed