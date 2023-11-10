# Class diagram of Jovsonz

```mermaid
classDiagram
class JsValue{
    <<Interface>>
}
JsValue *-- "1" JsTypes
class JsTypes{
    <<Enumeration>>
    NUMBER
    STRING
    BOOLEAN
    ARRAY
    OBJECT
    NULL
}
JsValue <|.. JsString
JsValue <|.. JsNumber
JsValue <|.. JsBoolean
JsValue <|.. JsNull
JsNumber *-- BigDecimal
JsValue <|-- JsComposition
class JsComposition{
    <<Interface>>
}
JsComposition <|.. JsArray
JsComposition <|.. JsObject
JsObject *-- "*" JsPair
JsPair *-- JsValue
JsPair : String name
JsArray *-- "*" JsValue
JsonSource *-- Reader
class Iterator{
    <<Interface>>
}
UnmodIterator *-- Iterator
Iterator <|.. UnmodIterator
class ValueVisitor{
    <<Interface>>
}
ValueVisitor <|.. JsonAppender
```