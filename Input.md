## Keyboard

### getKey(KeyCode)
This function gets the current state of a key: Up or Down (true or false). 

### onKeyPressed(KeyCode->Void)
This function sets up an event that fires every time a key is pressed. Note that this function is called only once per keypress. 

***Usage***
```
Dia.input.onKeyPressed(function(keyCode : KeyCode){
    trace("Just Pressed");
});
```

In this example, `keyCode` will be the key that has just been pressed.

### onKeyReleased(KeyCode->Void)
This function is almost identical to the previous function, however it is called when the key is *released.*

***Usage***
```
Dia.input.onKeyReleased(function(keyCode : KeyCode){
    trace("Just Released");
});
```

		