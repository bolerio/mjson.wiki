The APIs is really concise to use, but sometimes conciseness needs a bit of upfront explanation, or at least some initial pointers, so here goes. Javadocs are here: http://bolerio.github.io/mjson/apidocs/index.html.

### Basics

Every type of entity is represent as a Json instance. Internal representations are private, so you only work 

### Creating Json Entities

To create a `Json` entity, you need a value. The types of values supported are: `null, java.lang.Boolean, java.lang.Number, java.lang.String, java.util.Collection, java.util.Map` and Java arrays. If you have any of those types of values you can call
```
Object anything = ...
Json j = Json.make(anything);
``` 
to convert it to a `Json` object. Naturally, collections and arrays translate to JSON arrays while maps translate to JSON objects. Consequently, members of the collection or array that you are trying to convert must be convertible as well and maps' keys must by of type string since they are to become property names. Having recognizable types is the only constraint. Otherwise you can arbitrarily nest collections within maps within array and what not.

Converting Java values to Json entities is done by an instance of `Json.Factory`. The paragraph above states what the default such factory supports. In particular, the default factory does **not** support Java beans. If you want that, you have to use a custom factory as explain later.

### Examining Json Entities

When you have a `Json` entity, you can obtain its value by calling its `getValue()` method which will return the underlying Java object. 

To find out what type a given `Json` is, use one of the "is" methods: `isNull(), isNumber(), isBoolean(), isString(), isObject(), isArray()`. Once you've made sure that a `Json` is of the type you are expecting, you can use one of the "as" methods to obtain an appropriately typed Java value: `asInteger(), asDouble(), asBoolean(), asString(), asJsonMap(), asJsonList()` etc. For example:

```
if (j.isString())
   System.out.println("Prefix: " + j.asString().substring(0,5));
```

Determining the type is also important for arrays and objects to know which of the mutating method will be available:

```
if (j.isArray())
{
   j.add("foo");  // will work
   j.set("bla", "foo"); // will throw an UnsupportedOperationException because set is only for objects
}
```

If you want to traverse all elements of an array, you can obtain a view (a clone of the underlying object) with the `asList()` method. To avoid cloning and access the underlying implementation itself, use `asJsonList()` instead. Similarly for objects, `asMap()` will clone and return the underlying map while `asJsonMap()` will return it without cloning. Consequently manipulating the structures returned by `asJsonList()` or `asJsonMap()` will be reflected in the enclosing `Json` instances.

Arrays and objects have some extra methods to examine their members. You can test the value of an array element or an object property with the `is(...)` method:

```
// check if the 4th element of the Json array A is the boolean value true
if (A.is(4, true))
{
...
}
// check if the "customer" property of the Json object O is the string value "Pedro"
if (O.is("customer", "Pedro"))
{
}
```

Finally, you can check for the presence of a property in a `Json` object with the `has` method:

```
if (O.has("customer")) // does the Json object O contain a property name "customer"?
{
...
}
```
### Navigating Json Structures

### Modifying Json Structures

### Customization 
