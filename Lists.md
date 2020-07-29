#### `class MDList`

You can create a list by simply calling `MDList new openInHand`.
This will show a list without any content.

To create a basic MDList you might want to use something like the following:

```smalltalk
| list |
list := MDList new.
1 to: 20 do: [ :each |
    | item |
    item := MDListItem newOnList: list.
    list addListItem: (
    item
    text: 'ListItem ', each;
    yourself)].
list openInHand
```

or just call

```smalltalk
MDBasicListExample new openInHand
```


## Customizing an `MDList`

* `showDividers: aBoolean` define whether the list should contain dividers or not
* `addListItem: aMDListItem` add a item to the bottom of the list
* `filterList: aString` manually filter the list
