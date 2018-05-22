#### `class MDContainedButton`

You can create a TextButton by simply calling `MDContainedButton new openInHand`.
This will show the default ContainedButton.

To create a basic custom MDContainedButton you might want to use something like the following:
```smalltalk
MDContainedButton new
    text: 'Button Text';
    backgroundColor: '#2196F3';
    openInHand.
```

## Customizing a MDContainedButton

* `text: aString` set the button's text
* `textColor: anObject` set the text's color (accepts `aString` or `aColor`)
* `backgroundColor: anObject` set the background color (accepts `aString` or `aColor`)