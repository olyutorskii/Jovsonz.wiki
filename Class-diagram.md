# Class diagram of Jovsonz

```mermaid
classDiagram
JsValue <|-- JsComposition
JsComposition <-- JsArray
JsComposition <-- JsObject
JsObject *-- "*" JsPair
JsPair *-- JsValue
JsPair : String name
JsValue <|-- JsNumber
JsValue <|-- JsNull
JsValue <|-- JsBoolean
JsValue <|-- JsString
JsArray *-- "*" JsValue
JsonSource *-- Reader
UnmodIterator *-- Iterator
ValueVisitor <|-- JsonAppender
```