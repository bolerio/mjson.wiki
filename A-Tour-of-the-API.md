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

### Navigating Json Structures

### Modifying Json Structures

### Customization 
