Options is the second argument of Converter constructor.

Type (optional parameters are denoted with `'?'`):
```
{
    serializer?: {
        serialize: (val: any): string,
        parse: (serialized: string): any
    },
    prefix?: string
}
```

### options.serializer
This is an object with two methods:
- `serialize` gets plain JSON value and returns a string,
- `parse` gets a string and returns plain JSON value.

By default, `JSON.stringify` and `JSON.parse` are used.

### options.prefix
This is a symbol or string prepended to the wrapper key to prevent mixing values transformed with Shaped and regular objects. Example:
```javascript
var conv = shaped.withOptions({prefix: '#'});

shaped.serialize(new Date); // returns '{"$Date":"2015-06-07T12:34:56.789Z"}'
conv.serialize(new Date);   // returns '{"#Date":"2015-06-07T12:34:56.789Z"}'
```