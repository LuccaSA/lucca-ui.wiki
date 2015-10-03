You can have any custom element support luccaUI color scheme by using the `.lui_supports_coloring` mixin.

The mixin takes a ruleset as parameter. Inside the given ruleset, you can use 3 variables: 
- @coloring-color
- @coloring-text
- @coloring-lightOnDark

Example:

``` less
.my-element {
    .lui_supports_coloring({
        background-color: @coloring-color;
        color: @coloring-text;

        & when (@coloring-lightOnDark = true) {
            text-shadow: 0 1px 1px darken(@coloring-color, 10);
        }
    });
}
```