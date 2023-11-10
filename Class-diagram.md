# Class diagram of Jovsonz

```mermaid
classDiagram
JsValue <|-- JsString
JsValue <|-- JsNumber
JsValue <|-- JsBoolean
JsValue <|-- JsNull
JsValue <|-- JsComposition
JsComposition <|-- JsArray
JsComposition <|-- JsObject
JsObject *-- "*" JsPair
JsPair *-- JsValue
JsPair : String name
JsArray *-- "*" JsValue
JsonSource *-- Reader
UnmodIterator *-- Iterator
ValueVisitor <|-- JsonAppender
```