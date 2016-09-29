# Javascript

Jquery is bloated for smaller projects, so for performance please write Vanilla JS if possible.

##JQuery module pattern:
If you need to write Jquery, please structure your code according the 'module pattern'. This offers privacy for variables and functions while exposing a public API if desired. [Read more about the module pattern](https://learn.jquery.com/code-organization/concepts/#the-module-pattern)

```javascript

var functietitel = (function () {

  var functievariabele = 0;
    
  var init = function (contentObj) {
    // your code here
  };
  return {
    init: init
  };
  
})();

$(document).ready(function() {

  // init your code

  functietitel.init($('#page'));

});

`