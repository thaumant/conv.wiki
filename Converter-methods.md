## Contents

- [#serialize()](#serialize)
- [#parse()](#parse)
- [#dump()](#dump)
- [#restore()](#restore)
- [#extendWith()](#extendwith)
- [#overrideBy()](#overrideby)
- [#withOptions()](#withoptions)

## #serialize()
Type: `(source: any): string`

Dump a value using `#dump()` and then stringify it using given serializer (JSON by default). All arguments are passed to `serializer#serialize()` with first argument dumped.

Example:
```
shaped.serialize(new Date) // returns '{"$Date":"2015-06-07T12:34:56.789Z"}'
```

## #parse()
Type: `(dumped: string): any`

Parse a value using given serializer (JSON by default) then restore it using `#restore()`. All arguments are passed to `serializer#parse()` with first argument restored.

Example:
```javascript
shaped.parse('{"$Date":"2015-06-07T12:34:56.789Z"}') // returns new instance of Date
```

## #dump()
Type: `(source: any): JSONValue`

This method is called in `#serialize()`, preparing a value for serialization from top to bottom. It does the following:
- finds appropriate spec (does not modify value if no spec found),
- calls `spec.dump()` method,
- recursively calls itself each property or element of the dumped value,
- wraps result using prefix, token and namespace, turning `dumped` into `{$namespace.Token: dumped}`.

Example:
```javascript
shaped.dump(new Date) // returns object: {$Date: '2015-06-07T12:34:56.789Z'}
```

## #restore()
Type: `(dumped: JSONValue): any`

This method is called in `#parse()`, restoring source value from dumped form from bottom to top. It does the following:
- recursively calls itself for each property or element of the dumped value,
- find appropriate spec using prefix, token and namespace (does not modify value if no spec found),
- unwraps the dumped value turning `{$namespace.Token: dumped}` into `dumped`,
- calls `spec.restore()` on the result.

Example:
```javascript
shaped.restore({$Date: '2015-06-07T12:34:56.789Z'}) // returns new instance of Date
```

## #extendWith()
Type: `(conv: spec|spec[]|CompositeConv|CompositeConv[]): CompositeConv`

Creates new converter extending this with new convertible types. Throws an error when resulting spec list is inconsistent:
- when any class is in more than one class spec,
- when any prototype is in more then one proto spec,
- when there are two equal tokens in the same namespace.
Prefix and serializer are taken from the first converter.

Example:
```javascript
class Dummy {}
var conv = shaped.extendWith({class: Dummy, dump: () => null});

conv.serialize(new Dummy); // returns '{"$Dummy": null}'
conv.parse('{"$Dummy": null}'); // returns new instance of Dummy
```

## #overrideBy()
Type: `(conv: spec|spec[]|CompositeConv|CompositeConv[]): CompositeConv`

Creates new converter, works as `#extendWith()` but overrides former specs when the spec list becomes inconsistent.
Prefix and serializer are taken from the last converter.

Example:
```javascript
var conv = shaped.overrideBy({
    class: Date,
    encode: "valueOf"
});
shaped.serialize(new Date); // returns '{"$Date":"2015-06-07T12:34:56.789Z"}'
conv.serialize(new Date);   // returns '{"$Date": 1433680496789}'
```

## #withOptions()
Type: `(options: options): CompositeConv`

Creates new converter with prefix or/and serializer changed.

Example:
```javascript
var conv = shaped.withOptions({prefix: '#'});
shaped.serialize(new Date); // returns '{"$Date":"2015-06-07T12:34:56.789Z"}'
conv.serialize(new Date);   // returns '{"#Date":"2015-06-07T12:34:56.789Z"}'
```