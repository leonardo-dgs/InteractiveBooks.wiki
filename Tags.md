Here are the tags to give effects to a text.\
They are in this form:

`<effect type:value>affected text<reset>`

## Hover Effects
Hover effects are triggered when the mouse pointer hovers the specified text.\
There is currently only one hover effect, the text tooltip:

`<tooltip:tooltip text>visible text with tooltip<reset>`

## Click Effects
Click effects are triggered when the specified text is clicked.\
The available click effects are:
* Open a link: `<link:url>visible link text<reset>`
* Run a command: `<run command:/command>clickable text<reset>`
* Suggest a command: `<suggest command:/command>clickable text<reset>`
* Change book page: `<change page:page number>clickable text<reset>`


## Special characters
There are some special or ambiguous characters that need a code to be inserted.\
To break a line, put `<br>` where do you want in book's pages.\
To insert angular brackets (that are ambiguous due the syntax), use html codes (`&lt;` for `<`, `&gt;` for `>`)

## Reset
`<reset>` is used to clear any effect (hover and click events), but doesn't affect color codes and text formatting.