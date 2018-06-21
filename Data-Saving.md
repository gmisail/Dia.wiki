In Dia, it is very easy to save data. There are only 4 commands that you need to master, all of which are under `Dia.data`:

1. `set(id, value)`
2. `get(id)`
3. `save()`
4. `erase()`

Here are some code examples.

## Setting Data

```
Dia.data.set("name", "AAA");
Dia.data.set("score", 9999);
```

## Saving

If you close your game, this data will NOT be saved. Why? Well, by default, your variables are erased every time the window closes. To save your data, you have to call:

`Dia.data.save()`

This design allows the programmer to control *when* the data is saved. 

## Getting Data

How do we get data that has been previously stored? Well, it is as easy as setting variables!

`Dia.data.get("name");`

By the way, this command will get previously stored variables AND variables set in the current state i.e. variables that have not yet been saved. 

## Erasing Data

Let's say we want to erase our game save. Thankfully, it is very easy. 

`Dia.data.erase();`

Boom.






