# Examples

1. [Dumping an input field](https://github.com/raul1991/diver.js/wiki/_new#dumping-an-input-field)
2. [Dumping a select field](https://github.com/raul1991/diver.js/wiki/_new#dumping-a-select-field)
3. [Dumping a checkbox/radiobutton field](https://github.com/raul1991/diver.js/wiki/_new#dumping-a-normal-checkboxradiobutton-field)
4. Dumping a field into a corresponding json property.

### Dumping an input field
This field will be dumped to the root of the json since we have not specified the group to dump this in.

> ```html
<input type="text" name="first_name" placeholder="First Name" value="cafebabe">
```

### Dumping a select field.
This field will be dumped to the root of the json since we have not specified the group to dump this in.

> ```html 
<select name="cars">
    <option>Lamborghini</option>
    <option>Porsche</option>
    <option>Maybach</option>
</select>```

### Dumping a normal checkbox/radiobutton field
This field will be dumped as a boolean variable in the json root since no group has been specified.

```html
<input type="checkbox" name="isChecked">
```