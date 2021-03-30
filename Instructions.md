Install & Embed
===============

[](https://github.com/wolffe/tail.select/wiki/Instructions#download)Download
------------------------------------------------------------------------------------------------------------------------

You can always download the latest published release, which you can find [on GitHubs Release Page](https://github.com/wolffe/tail.select/releases). Or just download the Master Branch as [.TAR](https://github.com/wolffe/tail.select/tarball/master) or as [.ZIP](https://github.com/wolffe/tail.select/zipball/master) archive. Attention: The master branch MAY contains unreleased changes or a unreleased version!

[](https://github.com/wolffe/tail.select/wiki/Instructions#package-manager)Package Manager
--------------------------------------------------------------------------------------------------------------------------------------

You can also use one of the following Package Managers, if you have them installed of course. Please Note: The tail.select script doesn't support nodeJS nor any other backend JavaScript engine. But it is compatible with AMD, tested with requireJS at least.

### [](https://github.com/wolffe/tail.select/wiki/Instructions#npm)NPM

The NPM Wombat loves you <3 ([Visit tail.select on npmjs.com](https://www.npmjs.com/package/tail.select))

```
npm install tail.select --save

```

### [](https://github.com/wolffe/tail.select/wiki/Instructions#yarn)YARN

The YARN Cat loves you too <3 ([Visit tail.select on yarnpkg.com](https://yarnpkg.com/en/package/tail.select))

```
yarn add tail.select --save

```

### [](https://github.com/wolffe/tail.select/wiki/Instructions#bower)Bower

The Bower bird has been eaten by YARN:

```
bower install tail.select --save

```

[](https://github.com/wolffe/tail.select/wiki/Instructions#cdn)CDN
--------------------------------------------------------------------------------------------------------------

You can also use the awesome CDN-Services from jsDelivr and UNPKG!

### [](https://github.com/wolffe/tail.select/wiki/Instructions#jsdelivr)jsDelivr

```
https://cdn.jsdelivr.net/npm/tail.select@latest/

```

### [](https://github.com/wolffe/tail.select/wiki/Instructions#unpkg)UNPKG

```
https://unpkg.com/tail.select/

```

[](https://github.com/wolffe/tail.select/wiki/Instructions#embed)Embed
------------------------------------------------------------------------------------------------------------------

We recommend to load the Stylesheets `css/tail.select-default.css` (or the desired theme / color scheme) within the Document Header (between `<head>` and `</head>`) and the JavaScript file directly after the starting `<body>` Tag. And don't forget to embed the desired Language-File (AFTER the main JavaScript file) too!

Note: If you want to use the jQuery or MooTools edition, don't forget to load the respective library BEFORE you embed the `js/tail.select.min.js` file!

### [](https://github.com/wolffe/tail.select/wiki/Instructions#files)Files

The `tail.select` package contains different JavaScript files. It is always recommended to load the the minified versions on production pages to increase the loading time and performance!

-   `js/tail.select(.min).js` The main JavaScript with `en` language strings only.
-   `js/tail.select-full(.min).js` The main JavaScript with ALL language strings.
-   `js/tail.select-es6(.min).js` An experimental ECMAScript 2015 / ES6 Module version.
-   `langs/tail.select-all(.min).js` Just ALL language strings itself.
-   `langs/tail.select-{locale}.js` Just the {locale} language strings.

### [](https://github.com/wolffe/tail.select/wiki/Instructions#basic-example)Basic Example

```text-html-basic
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8" />

        <link type="text/css" rel="stylesheet" href="css/tail.select-default.css" />
    </head>
    <body>
        <script type="text/javascript" src="js/tail.select.min.js"></script>
        <!-- <script type="text/javascript" src="langs/tail.select-{lang}.js"></script> -->

        <select>
            <option>My Option</option>
        </select>

        <script type="text/javascript">
            document.addEventListener("DOMContentLoaded", function(){
                tail.select("select", { /* Your Options */ });
            });
        </script>
    </body>
</html>
```