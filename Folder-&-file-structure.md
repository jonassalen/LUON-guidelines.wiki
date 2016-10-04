The file and folder structure, with default content can be found here: https://github.com/jonassalen/LUON-starterkit

```
.
├── _prototype
│   ├── index.html
│   ├── js
│       └── init.js
│   └── less
│       ├── bootstrap.less
│       ├── fonts.less
│       ├── mixins.less
│       ├── print.less
│       ├── style.less
│       └── variables.less
├── css
│   ├── style.css
│   └── style.css.map
├── fonts
├── images
│   ├── layout
│   ├── pages
│   └── temp
├── scripts
│   ├── plugins
│   └── init.js
├── apple-touch-icon.png
├── config.codekit
├── favicon.ico
├── README.md
├── humans.txt
├── robots.txt
└── favicon.ico
```

## _prototype

The prototype-folder is the main development folder. Here lives all uncompiled source code of your project. This folder will not be transferred to the server when the project is launched. 
In the root of this folder are all HTML-templates for this project. These are pure static HTML, and will be used by our back-end developers for development.

**JS**
All custom written javascript for this project. This will be syntax-checked and minified by the compiler. 
You can not place any plugins here. Those have their own folder (css/plugins/).

**LESS**
All the LESS files will compressed into one style.css file for performance. The main file here is the style.less file, which has includes for all the other files. In order of inclusion:
- fonts.less: if you need to include external fonts (google fonts,...)
- variables.less: define all variables you need. Allready has the sprite-variables included
- mixins.less: a set of handy mixins to make your development easy
- bootstrap.less: a custom version of bootstrap (grid + forms - [check the config](http://getbootstrap.com/customize/?id=30565f3491d7de9dcdf027d5b13e1052)) with homewritten extra's
- print.less: a basic print stylesheet. Add your own rules to make your project printable

## CSS