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
	$colorSchemes: lui_theme(reference, colors);
	$sizes: lui_theme(reference, sizes);
	$breakpoints: lui_theme(reference, breakpoints);

	// Retrieving a given element variable
	$overlayBackground: lui_theme(element, overlay, background);
	$primaryColor: lui_theme(reference, colors, primary, color);

	// Example use:

	@each $schemeName, $scheme in $colorSchemes {
		&.#{map-get($scheme, class)} {
			background-color: map-get($scheme, color);
			color: map-get($scheme, text);
			@if lod {
				text-shadow: 0 1px 1px darken(map-get($scheme, color), 10);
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