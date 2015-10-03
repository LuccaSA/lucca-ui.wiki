The less framework is built around css classes composed of:
- *the obligatory 'lui' vendor prefix*

- an element name, that defines the behavior
- an optional element style, that changes its appearance around
- a list of optional supported adjectives

`<div class="lui {adjectives...} {optionalElementStyle} {elementName}"></div>`

In the case of a button with the 'wired' style and in the 'primary' color scheme (adjective):
`<button class="lui primary wired button"></button>`