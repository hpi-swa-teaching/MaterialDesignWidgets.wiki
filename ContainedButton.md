#### `class MDContainedButton`

You can create a TextButton by simply calling `MDContainedButton new openInHand`.
This will show the default ContainedButton.

To create a basic custom MDContainedButton you might want to use something like the following:
```smalltalk
MDContainedButton new
    text: 'Change my color';
    backgroundColor: '#2196F3';
    target: [ self backgroundColor: Color blue ];
    actionSelector: #value;
    openInHand
```

## Customizing a MDContainedButton

##### Appearance
* `text: aString` set the button's text
* `textColor: anObject` set the text's color (accepts `aString` or `aColor`)
* `backgroundColor: anObject` set the background color (accepts `aString` or `aColor`)

##### Actions
* `target: anObject` set the target the message `actionSelector` will be send to
* `actionSelector: aSymbolOrString` set the message which will be send to `target`
* `arguments: aCollection` set the arguments for the message `actionSelector` which be send to `target`