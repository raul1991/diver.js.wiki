# What does it do ?

Creating a rest based app requires you to send data to your server in json or xml (most likely). Well you know when the data is huge on the client side you tend to create the json yourself most of the time by writing a lot of boiler plate code. What if you just had to tweak in your html and the hierarchical json with the values would be created magically for you. Interesting ?

So basically diver does all that for you.

# How do I tweak my html ?

Well you place a name attribute on your input fields (be it any field and yes it can be an header or p tag as well) and diver will smartly pull out the value from it and put it inside the **root of the output json**.
```html 
<input type="text" name="first_name">
``` 
gets dumped as

```json 
{
 "first_name": "john doe"
}
```

# What if I want to put the values in a corresponding property and not just in the root ?
Diver let's you define a group attribute in your html in which you specify the position of the key in the output json.

```html
<input type="text" name="first_name" group="personal_details">
``` 
gets dumped as 
```json 
{
 "personal_details":{
   "first_name": "john doe"
   }
}
```

Jump to the [Examples](https://github.com/raul1991/diver.js/wiki/Examples) wiki for more info.