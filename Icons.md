All icons used in Lucca-UI come from the "lucca-icons" font that comes with the framework, courtesy of Lucca.

## Displaying an icon

### Using classes
In order to display an icon, you have to add at least two css classes to an element : `lucca-icon` and `lucca-icon-{nameOfTheIcon}`.

To get the actual name of the icon you want to display, you can check the cheatsheet [on the demo page](http://luccasa.github.io/lucca-ui#icons).

##### Icon position
By default, icons will be aligned on the left of your element. May you want to align it to the left, you can replace the `lucca-icon` class by the `lucca-icon-right` one. You thus would get `class="lucca-icon-right lucca-icon-{iconName}"`.

##### Only the icon, please
Depending on its alignement, the icon will have a side margin to "push" the following / preceding text. If you only want the icon, please add the bonus `solo-icon` class to your element.

##### Example

`<button class="lucca-button lucca-icon-right lucca-icon-edit">Edit</button>`

### Using the mixin

You can add the icon to an element directly in your less file with the `.mixin-icon(@letter, @side)` mixin.

The mixin takes two parameters : (1) the actual letter of the icon (cf the [demo page](http://luccasa.github.io/lucca-ui#icons)) and (2) the position of the icon ("left" or "right"), which defaults to left.

##### Example
``` css
.edit-button {
    .lucca-button;
    .mixin-icon("s", right);
}
```

### Using the attribute

Finally, you can display an icon using the `data-lucca-icon` attribute this way : `data-lucca-icon="{iconLetter}"`;

##### Example
`<button data-lucca-icon="s">Edit</button>`


---

*All icons were made by the Lucca designer team. Thanks to Clotilde Martin Lemerle and Léa Mendes !*