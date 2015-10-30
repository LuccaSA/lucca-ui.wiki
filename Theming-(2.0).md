LuccaUI comes with sensible defaults, but most of the elements styles can be customized. This is where the **theming** feature comes in.

Theming consists in overriding said defaults based on your needs. It must be noted that any theme will inherit all the defaults set in the luccaUI default theme.

Say you want to change the color scheme (which is a `reference`) of luccaUI in your project:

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
    'path/to/your/theme',
    // Fallback if a file is missing from your custom theme
    'bower_components/lucca-ui/scss/themes/sample'
]
```

Note: the easiest way to create your own custom theme is to duplicate the '/lucca-ui/themes/sample' directory in your project and use it as a basis.

## Theme structure
All theme variables are saved in a map with the following structure:

```scss
$luiTheme: (
    references: (
        colors: (...),
        sizes: (...),
        breakpoints: (...)
    ),

    adjectives: (
        stuck: (...),
        ...
    ),

    elements: (
        button: (...),
        ...
    )
);
```

The `$luiTheme` variable is global and thus can be accessed anywhere in your project (or your namespace if you use the namespaced distribution).


## Retrieving theme variables

`$props: lui_theme($componentType, $componentName, $keys...);`

Here is a quick and dirty example:
```scss
$namespace: '#myApp';

#{$namespace} {
	@import "lucca-ui.namespaced";


	// -------------------------------------------------------------------------
	// ---------------------RETRIEVING THEME VARIABLES--------------------------
	// -------------------------------------------------------------------------

	// Retrieving references
	$colorPalettes: luiPalettes();
	$sizes: lui_theme(reference, sizes);
	$breakpoints: lui_theme(reference, breakpoints);

	// Retrieving a given element variable
	$overlayBackground: lui_theme(element, overlay, background);
	$primaryColor: luiPalette(primary, color);
	$darkerPrimaryColor: luiPalette(primary, color, darker);

	// Example use:

	@each $paletteName, $palette in $colorPalettes {
		&.#{map-get($palette, class)} {
			background-color: map-get($palette, color);
			color: map-get($palette, text);
			@if luiIsLod($palette) {
				text-shadow: 0 1px 1px luiPalette($paletteName, color, dark);
			}
		}
	}

	// -------------------------------------------------------------------------
	// --------------------------------NOTES------------------------------------
	// -------------------------------------------------------------------------

	// You have access to extra function when it comes to maps:
	//
	// `map-gets()` allows you to chain keys without having to nest `map-get()`
	// expressions.
	//
	// `map-extend()` allows you to merge two maps
}
```

## About colorschemes

A color in LuccaUI consists of several properties: 
- `color`: The actual 'main' color
- `text`: The color of text that would be displayed over such main color
- `lod` ('light on dark'): A boolean precising if text would be written in a lighter color