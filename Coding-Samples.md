## Coding Samples

***

### Load JSON data
```java
    JsValue root;
    try{
        root = Json.parseJson(reader);
    }catch(IOException e){
        // IO error
    }catch(JsParseException e){
        // parse error
    }
```
`parseJson` method reads JSON data from a `java.io.Reader` object to obtain the top-level structure.
`JsValue` is a common interface for all JSON data types.
The top-level structure of JSON can be either OBJECT or ARRAY type.

***

### concretize JSON data
```java
    JsObject obj;
    if(root.getJsTypes() == JsTypes.OBJECT){
        obj = (JsObject) root;
    }
```
Specific type of JSON data can be obtained with the `getJsTypes` method.
Since this method returns an `Enum` value, it can also be determined by a `switch` statement.
`JsObject` is a class corresponding to the OBJECT type.

***

### Obtain KeyValue from OBJECT type.
```java
    JsValue val = obj.getValue("Age");
    JsNumber age;
    if(val.getJsTypes() == JsTypes.NUMBER){
        age = (JsNumber) val;
    }
```
Passing a key string to `JsObject`'s `getValue` method returns the corresponding value.
`JsNumber` is a class corresponding to the NUMBER type.

***

### Obtain numeric values from NUMBER type.
```java
    System.out.println(age.intValue());
```
The `intValue` method of `JsNumber` returns an integer value of type NUMBER.
NUMBER type can store fixed-point numbers, and type-converted numbers can be obtained.

***

### Store JSON data
```java
    try{
        Json.dumpJson(writer, obj);
    }catch(IOException e){
        // IO error
    }catch(JsVisitException e){
        // visit error
    }
```
`dumpJson` method outputs JSON data to a `java.lang.Appendable` type object.
Visitor Pattern provides a means to output JSON data using original indentation and line break policies.
