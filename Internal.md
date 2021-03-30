Internal Variables & Methods
============================

*WiP*

[](https://github.com/wolffe/tail.select/wiki/Internal#variables)Variables
----------------------------------------------------------------------------------------------------------------------

### [](https://github.com/wolffe/tail.select/wiki/Internal#e)`e`

The source select field.

### [](https://github.com/wolffe/tail.select/wiki/Internal#__)`__`

Contains the locale / language strings.

### [](https://github.com/wolffe/tail.select/wiki/Internal#id)`id`

A unique tail.select instance id.

### [](https://github.com/wolffe/tail.select/wiki/Internal#con)`con`

The configuration array for this instance.

### [](https://github.com/wolffe/tail.select/wiki/Internal#events)`events`

This object contains all custom events, which has been hooked with `.on()`.

### [](https://github.com/wolffe/tail.select/wiki/Internal#options)`options`

This object contains the main and used `tailOptions` prototype instance (the main object is available under `tail.select.options`).

### [](https://github.com/wolffe/tail.select/wiki/Internal#select)`select`

The main tail.select container.

### [](https://github.com/wolffe/tail.select/wiki/Internal#label)`label`

The main tail.select label element.

### [](https://github.com/wolffe/tail.select/wiki/Internal#dropdown)`dropdown`

The main tail.select dropdown container.

### [](https://github.com/wolffe/tail.select/wiki/Internal#search)`search`

The main tail.select search input field.

### [](https://github.com/wolffe/tail.select/wiki/Internal#container)`container`

The additional tail.select container, which has been passed through the option `multiContainer`.

### [](https://github.com/wolffe/tail.select/wiki/Internal#csvinput)`csvInput`

The additional tail.select hidden input field, which has been enabled with the option `csvOutput`.

[](https://github.com/wolffe/tail.select/wiki/Internal#methods)Methods
------------------------------------------------------------------------------------------------------------------

### [](https://github.com/wolffe/tail.select/wiki/Internal#init).init()

This internal function initializes the tail.select instance, which means that this method does:

-   Validating / Preparing some options
-   Building / Creating the main Elements
-   Preparing the main `tailOptions` instance
-   Append anything back to the document
-   Call some related functions and callbacks

### [](https://github.com/wolffe/tail.select/wiki/Internal#bind).bind()

This internal method binds related and important events to the document and should only could ONCE per element / instance.

### [](https://github.com/wolffe/tail.select/wiki/Internal#callback).callback()

This internal method is the "responser" of the tailOptions instance. When something gets changed on the option, this function gets fired!

### [](https://github.com/wolffe/tail.select/wiki/Internal#trigger).trigger()

This internal helper method just allows to trigger the (internal) events correctly.

### [](https://github.com/wolffe/tail.select/wiki/Internal#calc).calc()

This internal helper method just calculates the dropdown field (so it's max height) and his position within the viewport.

### [](https://github.com/wolffe/tail.select/wiki/Internal#cbgroup).cbGroup()

This method is just the "default" callback method for rendering optgroups within the dropdown field, if no `cbLoopGroup` option callback has been passed to this instance.

### [](https://github.com/wolffe/tail.select/wiki/Internal#cbitem).cbItem()

This method is just the "default" callback method for rendering options within the dropdown field, if no `cbLoopItem` option callback has been passed to this instance.