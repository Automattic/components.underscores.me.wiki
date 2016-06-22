Welcome to the documentation for components.underscores.me website. This site generates pretty cool WordPress themes so you can create something awesome.

On the surface, this is just a simple WordPress theme, but look in the `inc` directory, and you'll find a file called `components-generator.php` that does a heck a lot of magic. That generator interfaces with [Components](https://github.com/Automattic/theme-components/) to, you guessed it, generate WordPress themes.

These two projects are tightly intertwined. In general:

* [components.underscores.me](https://github.com/Automattic/components.underscores.me/) is the theme, and generator that powers the website for the Components project.
* [Components](https://github.com/Automattic/theme-components/) is the set of template files and theme code that the generator uses to assemble themes that users create at [components.underscores.me](http://components.underscores.me).