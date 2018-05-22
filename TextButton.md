#### `class MDTextButton`

You can create a TextButton by simply calling `MDTextButton new openInHand`.
This will show the default TextButton.

To create a basic custom MDTextButton you might want to use something like the following:
```smalltalk
MDTextButton new
    text: 'Button Text';
    textColor: '#2196F3';
    openInHand.
```

## Customizing a MDTextButton

* `text: aString` set the button's text
* `textColor: anObject` set the text's color (accepts `aString` or `aColor`)