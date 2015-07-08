All icons used in Lucca-UI come from the "lucca-icons" font, courtesy of Lucca.

## Displaying an icon

### Using classes
In order to display an icon, you have to add at least two css classes to an element : `lucca-icon` and `lucca-icon-{nameOfTheIcon}`.

To get the actual name of the icon you want to display, you can check the cheatsheet [on the demo page](http://luccasa.github.io/lucca-ui/).

##### Icon position
By default, icons will be aligned on the left of your element. May you want to align it to the left, you can replace the `lucca-icon` class by the `lucca-icon-right` one. You thus would get `class="lucca-icon-right lucca-icon-{iconName}"`.

##### Only the icon, please
Depending on its alignement, the icon will have a side margin to "push" the following / preceding text. If you only want the icon, please add the bonus `solo-icon` class to your element.
