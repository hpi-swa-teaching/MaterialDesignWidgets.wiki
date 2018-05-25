## Creating Mock Objects for Rendering Tests

For storing a mock object of a specific MDWidget we created a method that helps you dealing with that.
Have a look at the following code snippet.

```smalltalk
aMDWidget := MDTextButton new.
MDRenderingTest render: aMDWidget andStoreWithName: 'textMockObject_example'
```

So you basically just create the Widget and pass it to the Storing-Method.
It will then create a method on class-side of `MDRenderingTest` in the category `mock-objects` which contains the stringified Form the `MDWidget` was rendered on.

> Remember to set the attributes you want to write the test method for before calling the storing method.

> You also should add a short comment at the top of the created mock-object method to help others understand what kind of mock object is returned and which attributes were set