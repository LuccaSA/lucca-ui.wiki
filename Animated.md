Lucca UI comes with a library of pre-made css animations. To apply them to any element, add these classes: `lui animated {optionalDirection} {animationStyle} {in | out}`. For example, to have an element "scale up when appearing": `class="lui animated up scale in"`.

## Animation styles

#### Fade
Description: slides from a direction and fades.
Must be given a **direction**: [left | right | up | down]

`class="lui animated left fade in"` -- elements slides from the left while fading in
`class="lui animated up fade out"` -- elements slides goes away top while fading out

