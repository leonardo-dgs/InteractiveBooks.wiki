Here are the tags that serve to give effects to a text

## Hover
`<hover>` is for an hover event.

The structure is `<hover type="hover type" value="hover value">Hoverable text<reset>`

Where "hover type" is the type of hover, and "hover value" is the value of the hover such as the text of tooltip.

Types:
* `text`

## Click
`<click>` is for a click event.

The structure is `<click type="click type" value="click value">Clickable text<reset>`

Where "click type" is the type of click, and "click value" is the value of the click such as the link to open or the command to run.

Types:
* `link` or `url`
* `run_command`
* `change_page`

## Break line
To break a line, place `<br>` where do you want in book's pages.

## Reset
`<reset>` is used for clear any effect (hover and click events), but doesn't affect color codes and text formatting.