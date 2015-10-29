# Install

## Bower to the rescue
Run `bower install lucca-ui` in your favorite command tool.

## Transpiling
In order to compile your project scss files (and luccaUI!), you will need a sass transpiler of your choice. The original Ruby transpiler is fine, but we strongly recommend using a **libSass** based one.

For example, install the `node-sass` wrapper: `npm install node-sass`.

Next, you may want to automate transpilation through the use of Grunt (or Gulp). We won't explain how to create a task in one of these automators here (`grunt-sass` is awesome for Grunt). Nevertheless, it must be noted that you need to give libsass several paths for it to be able to find all the files required for your project:

```javascript
...
options:{
	outputStyle: 'expanded',
	sourcemap: 'inline',
	includePaths: [
		// (optional) Path to your project's scss files
		// This will enable you to omit "scss/[...]" when importing scss files
		'scss',

		// (optional) Path to your lucca-ui theme overrides
		'scss/my-theme',
		// Path to your lucca-ui bower component
		'bower_components/lucca-ui',
		// Add this in order to be able to create a partial (non exhaustive) theme
		'bower_components/lucca-ui/themes/sample',
	],
},
...

```

## Include lucca-ui in your project!

`your/project/scss/main.scss`
```scss
$namespace: "#myAwesomeApp";

#{$namespace} {
    @import "bower_components/lucca-ui/scss/lucca-ui.namespaced";
}
```

# General
## Namespace & prefix

One of the core principles behind luccaUI was to get a style framework that does not bleed accross your page. There are two ways to achieve this:

- Using a namespace
- Prefixing all classes

> Note: both options are not mutually exclusive. You can use both if so desired.

#### Namespacing luccaUI

The idea is to import luccaUI in a specific namespace, ie an html selector. Thus, all classes will only take effect on elements inside this parent element.

In practice:
```scss
#myApp {
    // You need to tell luccaUI about the namespacing selector
    $namespace: "#myApp";
    // Then import the namespaced project
    @import "/bower_components/lucca-ui/scss/lucca-ui.namespaced";
}
```

In this case, luccaUI styles will only apply to elements placed inside the `<div id="myApp"></div>` element.

If your don't want to namespace luccaUI, just import the global dist like this:
```scss
@import "bower_components/lucca-ui/scss/lucca-ui.global.scss";
```


#### Prefixing luccaUI

Here, the goal is to apply styles on the condition the defined element bears an extra specific class. The default prefix is `.lui` ; but it can be freely modified to anything through the `$prefix` variable. For example:

```scss
$prefix: ".lucca";
@import "bower_components/lucca-ui/scss/lucca-ui.global.scss";
```

````html
<button class="lucca primary button">My button</button>
```

> Note: you can disable prefixing by setting the `$prefix` variable to null, ie `$prefix: '';`.


## Objects: references, adjectives, elements, utilities and plugins

There are several distinct objects in LuccaUI:

- **references**: these are pure variables that do not define any style by themselves. They serve as common references for the other objects. The color scheme, or the sizing scale, are references.
- **adjectives**: these are global adjectives that can be applied to anything. It applies a set of properties to said element. The raised shadow effect and rounded border-radius are examples of adjectives. *Note: adjectives are often used as @extend basis.*
- **elements**: these are the meat of the framework. They are your semantic UI building blocks: `button`, `label`, `menu`, and so on... They often have different styles (`filling button`, `wired button`) and extras.
- **utilities**: a collection of mixins and functions.
- **plugins**: elements that do not have their place in the core framework but are nonetheless distributed in the component all the same. The main plugin is the `angular-ui-reskin` one, which can be used as an alternative stylistic approach to Bootstrap for Angular UI Bootstrap components.

## Theming

LuccaUI comes with sensible defaults, but most of the elements styles can be customized. This is where the **theming** feature comes in.

Theming consists in overriding said defaults based on your needs. It must be noted that any theme will inherit all the defaults set in the luccaUI default theme. Say you want to change the color scheme (which is a `reference`) of luccaUI in your project:

`myTheme/core/references/_colors.overrides.scss`
```scss
    $myTheme: (
        primary: (class: "primary", color: #E8E8E8, text: #FFF, lod: true),
        secondary: (class: "secondary", color: #4A4A4A, text: #FFF, lod: true)
    );
```

> Note: You need to tell your scss transpiler where your theme can be found through the `includePaths` (for grunt-sass) variable. You need to pass these paths to your transpiler:

```
includePaths: [
    'bower_components/lucca-ui/scss',
    'bower_components/lucca-icons/src',
    'path/to/your/theme'
]
```

Note: the easiest way to create your own custom theme is to duplicate the '/lucca-ui/themes/sample' directory in your project and use it as a basis.

[[More about theming|Theming-(2.0)]]
