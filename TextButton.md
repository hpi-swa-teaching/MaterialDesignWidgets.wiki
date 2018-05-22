#### `class MDTextButton`

You can create a TextButton by simply calling `MDTextButton new openInHand`.
This will show the default TextButton.

To create a basic custom MDTextButton you might want to use something like the following:
```smalltalk
MDTextButton new
    text: 'Change my text';
    textColor: '#2196F3';
    target: [ self text: 'Text changed' ];
    actionSelector: #value;
    openInHand.
```

## Customizing a MDTextButton

* `text: aString` set the button's text
* `textColor: anObject` set the text's color (accepts `aString` or `aColor`)
* `target: anObject` set the target the message `actionSelector` will be send to
* `actionSelector: aSymbolOrString` set the message which will be send to `target`
* `arguments: aCollection` set the arguments for the message `actionSelector` which be send to `target`