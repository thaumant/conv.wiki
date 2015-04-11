## Contents

- [Common](#common)
    - [spec.token](#spec-token)
    - [spec.namespace](#spec-namespace)
    - [spec.dump](#spec-dump)
    - [spec.restore](#spec-restore)
    - [Matching the value](#matching-the-value)
- [Class specs](#class-specs)
- [Proto specs](#proto-specs)
- [Predicate specs](#predicate-specs)

## Common
Specs are objects that describe how to represent and restore some values. There are spec properties common for every type of spec:

### spec.token

Token is a main part for a key of a wrap object. For example, when token is `'Foo'`, then dumped and wrapped value looks like `{$Foo: dumped_value}`. Must be unique in it's namespace.

### spec.namespace

Namespace is an optional string parameter that is used to hold some set of convertible types together. It is used as a component for a key of a wrap object. For example, if token is `'Foo'` and namespace is `'bar'` then dumped and wrapped value looks like: `{$bar.Foo: dumped_value}`. You can add multiple types with the same name (`Map`, for example) to converter using different namespaces.

### spec.dump

This is a method that defines how value is represented in plain JSON values. Instead of function you may provide a string indicating a method name. For example, when `'foo'` is given, `dump` method is: `(val) => val.foo()`. If `dump` is not provided, `'toJSON'` is used by default.

**Important**: `spec.dump()` should perform shallow conversion, dealing with the structure of serialized object and not with nested properties or elements. Shaped will find an appropriate specs for them and dump them recursively after calling this method of spec.

Also be wary of recursive links that may lead to infinite recursion.

### spec.restore

A method that defines how value is restored from JSON value. Every type of spec has it's own default `restore` method.

**Important**: `spec.restore()` should perform shallow conversion, dealing with the structure of restoring object and not with nested properties and elements. Shaped finds an appropriate specs for them and restores them before the dumped object itself is passed to this method.

### Matching the value

Each type of spec has it's own way of matching a value: during serialization, class, prototype or predicate are used to find an appropriate spec before calling `spec.dump()` on a value.

## Class specs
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

## Proto specs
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

## Predicate specs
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