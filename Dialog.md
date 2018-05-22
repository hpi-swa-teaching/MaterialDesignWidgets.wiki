# MDDialog

You can create a dialog by simply calling `MDDialog new openInHand`.
This will show a dialog without any content. 

To create a basic MDDialog you might want to use something like the following:
```smalltalk
MDDialog new
    title: 'Reset settings?';
    text: 'This will reset your device to its default factory settings.';
    openInHand.
```