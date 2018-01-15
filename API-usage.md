InteractiveBooks has a simple and versatile API that can be used importing the jar file of the plugin into your project as library and add dependency in your `plugin.yml`.

## Get a book
You can get a book calling the function `InteractiveBooks.getBook(String id, Player player, FileConfiguration bookConfig)`

Where `id` is the id to apply to the book that must be unique, `player` is the player used to get placeholders, can be omitted if you don't use placeholders, and bookConfig is the configuration file of the book, you can also replace it with the text of the configuration.

## Get a book by id
You can get a book, already saved in memory, from its id, calling the function `InteractiveBooks.getBookById(String id, Player player)`

Where `id` is the book's id and `player` is the player used to get placeholders, can be omitted if you don't use placeholders.

## Inject books in InteractiveBooks
You can get the HashMap in wich InteractiveBooks saves the configs used to get the book items. It's possible to add or remove a configuration saved in memory, for a later use. The function is: `InteractiveBooks.getBookConfigs()`. It returns an HashMap, with book ids as keys, and FileConfiguration (book contents) as values.