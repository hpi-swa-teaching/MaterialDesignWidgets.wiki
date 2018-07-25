## Creating Mock Objects for `MDPixelBasedTestCase` Tests

### Adding a new mock object
For storing a mock object of a specific MDWidget we created a method that helps you deal with that.
Have a look at the following code snippet:

```smalltalk
aMDWidget := MDTextButton new.
MDTextButtonTest renderOnFormString: aMDWidget andStoreWithName: 'enabled_example'
```

So you basically just create the Widget and pass it to the Storing-Method.
It will then create a method on class-side of the `MDPixelBasedTestCase`'s subclass you specified in the category `mock-objects` which contains the stringified Form the `MDWidget` was rendered on.

> Remember to set the attributes you want to write the test method for before calling the storing method.

> You also should add a short comment at the top of the created mock-object method to help others understand what kind of mock object is returned and which attributes were set

Do not forget to specify the test in `MDTextButtonTest tests`. You may simply add `at: #enabled put: true;`.


### Updating mock objects
For an existing mock object you may just call `MDTextButtonTest updateEnabledMockObject` instead of following the steps above.
> But handle this method as well as `updateAllMockObjects` with care!

> Make sure you know why the test execution fails before updating the mock objects.


## Writing Performance Rendering Tests

The hard part when writing rendering performance tests is figuring out the `maxRenderingDurationFactor` for that test and every single `MDWidget` one you want to test.
Therefor we provide a method to help you determine that factor.

First of all open the `Transcript` by executing `Transcript open`.
Then you have to create the widget you want to test the rendering performance for. 
So you want to execute something like the following: 
```smalltalk
aMDWidget := MDOutlinedButton new.
aMDWidget disable.

MDRenderingPerformanceTest calculateAvgMaxAndMinRenderingTime: aMDWidget
```
> `MDRenderingPerformanceTest calculateAvgMaxAndMinRenderingTime` will render the widget `100` times, so be aware that executing it will take some time.
After a short moment you will see something like the following on the Transcript:
```
-----------------------------------
Rendering Test for MDOutlinedButton
Minumum duration: 11.0ms (0.08 RTU)
Maximum duration: 19.0ms (0.13 RTU)
Average duration: 12.0ms (0.08 RTU)
-----------------------------------
```
Because the actual rendering time depends highly on the system you have, we introduced the RenderingTimeUnit (RTU) . The intent was to compromise those big differences.

We highly recommend to add a big buffer to the average or maximum duration. For the OutlinedButton in the disable rendering test we for example use `0.3` instead of `0.08` or `0.13` as the `maxRenderingDurationFactor`.

> If a huge amount of the performance tests do not pass on your machine, you might want to reset your device-specific RTU by executing `MDRenderingPerformanceTest renderingTimeUnit: nil`.

After figuring out the right factor add it to the `Dictionary` in `MDRenderingPerformanceTest maxRenderingDurationFactor` on class side.
> Notice that the first key is a Symbol representing the current test case and the key of the nested Dictionary is  the actual class you are testing.

The actual test-method in `MDRenderingPerformanceTest` is as short as:
```smalltalk
testDisableRenderingPerformance
    | renderer |
    Transcript show: Character cr asString, 'Disable Rendering Performance', Character cr.
    renderer := MDRenderingTest new.
    renderer disableTestWith: (self renderingPerformanceCheckBlockFor: #disabled withRenderer: renderer)
```