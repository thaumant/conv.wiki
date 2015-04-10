## Contents

- [Specs](#specs)
    - [Class specs](#class-specs)
    - [Proto specs](#proto-specs)
    - [Predicate specs](#predicate-specs)
- [Converter methods](#converter-methods)
    - [#serialize()](#serialize)
    - [#parse()](#parse)
    - [#dump()](#dump)
    - [#restore()](#restore)
    - [#extendWith()](#extendwith)
    - [#overrideBy()](#overrideby)
    - [#withOptions()](#withoptions)
- [Converter options](#converter-options)
    - [Serializer](#serializer)
    - [Prefix](#prefix)

## Specs
Specs are objects that describe how to represent and restore some values. There are spec properties common for every type of spec:

#### spec#token

Token is a main part for a key of a wrap object. For example, when token is `'Foo'`, then dumped and wrapped value looks like `{$Foo: dumped_value}`. Must be unique in it's namespace.

#### spec#namespace

Namespace is an optional string parameter that is used to hold some set of convertible types together. It is used as a component for a key of a wrap object. For example, if token is `'Foo'` and namespace is `'bar'` then dumped and wrapped value looks like: `{$bar.Foo: dumped_value}`. You can add multiple types with the same name (`Map`, for example) to converter using different namespaces.

#### spec#dump

This is a method that defines how value is represented in plain JSON values. Instead of function you may provide a string indicating a method name. For example, when `'foo'` is given, `dump` method is: `(val) => val.foo()`. If `dump` is not provided, `'toJSON'` is used by default.

**Important**: `spec.dump()` should perform shallow conversion, dealing with the structure of serialized object and not with nested properties or elements. Shaped will find an appropriate specs for them and dump them recursively after calling this method of spec.

Also be wary of recursive links that may lead to infinite recursion.

#### spec#restore

A method that defines how value is restored from JSON value. Every type of spec has it's own default `restore` method.

Each type of spec has it's own way of matching an encoded value: class, prototype or predicate are used to find an appropriate spec before calling `spec.dump()` on a value during serialization.

**Important**: `spec.restore()` should perform shallow conversion, dealing with the structure of restoring object and not with nested properties and elements. Shaped finds an appropriate specs for them and restores them before the dumped object itself is passed to this method.

### Class specs
Type (optional parameters are denoted with `'?'`):
```
{
    class:      Constructor,
    token?:     string,
    namespace?: string,
    dump?:      string | (val: any): JSONValue,
    restore?:   (dumped: JSONValue): any
}
```
Class specs are objects describing how to represent and restore an instance of some class. Class spec has following distinctive features:
- `spec.class` property is a constructor function that will be used to match converted value. For every instance of the class `spec.dump()` will be applied before serializing. When no token provided `spec.class.name` is used.
- Default `spec.dump()` method looks like: `(val) => val.toJSON()`.
- Default `spec.restore()` method looks like: `(dumped) => new Constructor(dumped)`.
- `spec.token` is optional. When not provided, `spec.class.name` is used.

### Proto specs
Type (optional parameters are denoted with `'?'`):
```
{
    proto:      object,
    token:      string,
    namespace?: string,
    dump?:      string | (val: any): JSONValue,
    restore?:   (dumped: JSONValue): any
}
```
Add proto specs when using prototype inheritance. It has following distinctive features:
- `spec.proto` property is used to match converted value. For every appropriate object `spec.dump()` will be applied before serializing.
- Default `spec.dump()` method creates new plain object and assigns all own properties of serialized object. As for class specs, string may be given to denote the dump method.
- Default `spec.restore()` method creates new object with `spec.proto` as prototype and assigns all properties of the dumped object to it.

### Predicate specs
Type (optional parameters are denoted with `'?'`):
```
{
    pred:       (val: any): boolean,
    token:      string,
    namespace?: string,
    dump:       string | (val: any): JSONValue,
    restore:    (dumped: JSONValue): any
}
```
Predicate spec uses `spec.pred()` method to define if value matches the spec. Class or predicate specs should be used whenever possible for performance and correctness reasons:
- Predicate is called for each encoded value and for each nested property during serialization. And calling a function is much slower than constructor or prototype comparison.
- It is impossible to tell if two distinct predicates define the same set of values, hence converter extension using `Converter#extendWith()` or `Converter#overrideBy()` should be performed with caution.

Example with `moment` library:
```javascript
var conv = shaped.extendWith({
    token: 'Moment',
    predicate: (val) => moment.isMoment(val),
    dump: (m) => m.toISOString(),
    restore: (dumped) => m(dumped)
});
var t = moment();
conv.serialize(t); // returns '{"$Moment":"2015-06-07T12:34:56.789Z"}'
```

## Converter methods

### #serialize()
Type: `(source: any): string`

Dump a value using `#dump()` and then stringify it using given serializer (JSON by default). All arguments are passed to `serializer#serialize()` with first argument dumped.

Example:
```
shaped.serialize(new Date) // returns '{"$Date":"2015-06-07T12:34:56.789Z"}'
```

### #parse()
Type: `(dumped: string): any`

Parse a value using given serializer (JSON by default) then restore it using `#restore()`. All arguments are passed to `serializer#parse()` with first argument restored.

Example:
```javascript
shaped.parse('{"$Date":"2015-06-07T12:34:56.789Z"}') // returns new instance of Date
```

### #dump()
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

### #restore()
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

### #extendWith()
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

### #overrideBy()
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

### #withOptions()
Type: `(options: options): CompositeConv`

Creates new converter with prefix or/and serializer changed.

Example:
```javascript
var conv = shaped.withOptions({prefix: '#'});
shaped.serialize(new Date); // returns '{"$Date":"2015-06-07T12:34:56.789Z"}'
conv.serialize(new Date);   // returns '{"#Date":"2015-06-07T12:34:56.789Z"}'
```

## Converter options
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

### Serializer
This is an object with two methods:
- `serialize` gets plain JSON value and returns a string,
- `parse` gets a string and returns plain JSON value.

By default, `JSON.stringify` and `JSON.parse` are used.

### Prefix
This is a symbol or string prepended to the wrapper key to prevent mixing values transformed with Shaped and regular objects. Example:
```javascript
var conv = shaped.withOptions({prefix: '#'});
shaped.serialize(new Date); // returns '{"$Date":"2015-06-07T12:34:56.789Z"}'
conv.serialize(new Date);   // returns '{"#Date":"2015-06-07T12:34:56.789Z"}'
```