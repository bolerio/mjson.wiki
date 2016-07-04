The `Json.with` method allows you to copy over the content of its argument into `this` element. Type must must: you can merge an object with an object or an array with an array. 

By default, the method does the simplest thing - if the element is a JSON object, it does a copy of all properties and if it is an array, it just appends all the elements of its argument. So, if we have:

```
Json dest = object("name", "John");
Json src = object("phone", "212-454-3490", "address", object("street", "23 4th avenue", "city", "New York"));
dest.with(src);
```

The `dest` variable above will now contain also the phone number and address of John. However, note that the copy is not a deep one. If one change the address via the `src` object, e.g. by doing `src.at("address").set("city", "Manhattan")`, the change will be reflected in `dest` as well. Also, both the phone and address values will now have the two parents `src` and `dest`. That is `src.at("phone").up()` will be equals to the array `[src, dest]`.