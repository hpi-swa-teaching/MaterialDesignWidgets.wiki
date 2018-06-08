#### `class MDList`

You can create a list by simply calling `MDList new openInHand`.
This will show a list without any content. 

To create a basic MDList you might want to use something like the following:
```smalltalk
| list |
list := MDDialog new.
1 to: 20 do: [ :each |
    | item |
    item := MDListItem newOnList: list.
    list addListItem: (
	item
	text: 'ListItem ', each;
	yourself)].
list openInHand
```