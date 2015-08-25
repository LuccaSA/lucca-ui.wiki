### Button styles

There are several different button styles : 

- The basic (default) `lui button`
- The simple-link-lookalike `lui button flat`
- The modern looking `lui button wire`

- The bonus `fake` one, which a little peculiar : it makes an element the exact same size than a lucca-button without making it look like a button.

##### Big juicy button
Adding the `large` class to any button will make it... larger !

### Icons support
Of course, all `lucca-button(s)` support lucca icons. To display an icon on the right-side of a button, just write down `<button class="lui button wired secondary">Edit<i class="lui icon edit right"></i></button>`. [More info on icons here](https://github.com/LuccaSA/lucca-ui/wiki/Icons).

### Colors
Lucca-UI comes with a variety of different colours. Among them, the most important ones are the `@color-primary` and `@color-secondary` (less variables which can be overriden).

Thus, to have a button be in the primary color, just add the `primary` class to it ; and same goes with `secondary`.

Adding the `white` class makes the button white (which is the default) and `grey` makes the button in the `@color-grey` color.

`@color-error`, `@color-warning` and `@color-success`

##### Lucca specifics
You can also use the `yellow` class to display a button in Lucca primary color.

### Utilities
There are two useful mixins you may want to use : `reset-links` (to be used on the link element) and `reset-buttons` (to be used on the button element).