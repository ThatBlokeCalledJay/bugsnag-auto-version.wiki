# This page is still actively being updated

## Json Property Path
Simply specify the property path as you would in javascript.  

```json
{
    "MyProperty":"TheValueToUpdate"
}
```

To target the above property `MyProperty` and update it's value, you would set `MyProperty` as your Property Path.
  
### Nested objects

```json
{
    "Property1": "Value1",
    "MyNestedObject": {
        "MyProperty": "TheValueToUpdate"
    }
}
```

In the above example, you would target `MyProperty` the same as you would in javascript `MyNestedObject.MyProperty` You don't have to stop there, you can access properties on objects nested much deeper than that.
  
### Nested objects and arrays

```json
{
    "Property1": "Value1",
    "MyNestedObject": {
        "NestedProperty": [
            {
                "Key": "Value1"
            },
            {
                "Key": "Value2"
            },
            {
                "Key": "Value3"
            }
        ]
    }
}
```

In the above example, let's say you wanted to target the second instance of `Key` and update it's value. Again, as with javascript, you would specify the property path and an array index like so `MyNestedObject.NestedProperty[1].Key`

## Version Mask

