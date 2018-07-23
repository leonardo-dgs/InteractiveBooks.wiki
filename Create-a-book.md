## Create a new book
First of all, you have to create a new file with extension .yml in the books folder, the name of file without ".yml" will be the book id.

## Book Structure
`````````````````````
# Item's name
Name: ExampleName
# Book's title
Title: ExampleTitle
# Book's author
Author: Leomixer17
# Item's lore
Lore:
- Example lore 1
- Example lore 2
Pages:
  '1':
  - '<hover type="text" value="I''m the text of tooltip">Hover here to see a tooltip<reset>'
  - '<click type="run_command" value="/examplecommand">Click here to run a command<reset>'
  - '<click type="link" value="https://www.spigotmc.org/resources/interactivebooks.45604/">Click here to open a link<reset>'
  '2':
  - '&cExample placeholders'
  - ''
  - 'Name: &a%player_name%'
  - 'Level: &6%player_level%'
  - 'Gamemode: &c%player_gamemode%'
  - 'Balance: &6%vault_eco_balance%'
  - 'Online players: &4%server_online%'
`````````````````````
The section "Pages" contains the pages of book, '1', '2'... are the pages, and each "- 'example text'" is a line.

## Tags
Tags are used for create effects on the text, such as show a tooltip or open a link.
This is the structure:

`<hover|click type="text|item|entity|link|run_command|change_page" value="value">Text with effect<reset>`

More information about Tags: https://github.com/Leomixer17/InteractiveBooks/wiki/Tags