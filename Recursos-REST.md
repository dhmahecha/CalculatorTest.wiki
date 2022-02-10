### Operations

| Recurso | HTTP method | URL |Path params|Body|
| ------------- |:-------------:|-------------|-------------|-------------|
|get_session|GET|http[s]://host:[puerto]/calculator/v1/sessions|id:string(identificador de la sesión)||
|add_operand|POST|http[s]://host:[puerto]/calculator/v1/sessions/{id}/operands||operand:double(operando)|
|add_operand|POST|http[s]://host:[puerto]/calculator/v1/sessions/{id}/operations||calculator:Calculator(esquema de tipo calculadora)|

### Schemes
#### Calculator
|Attribute|Type|Required|Enum|
| ------------- |:-------------:|-------------|-------------|
|operation|String|true|(ADDITION, SUBSTRACTION, MULTIPLICATION, DIVISION, POWER)|
|operands|Array[double]|true||

#### Mensaje
|Attribute|Type|Required|Enum|
| ------------- |:-------------:|-------------|-------------|
|tipo|String|true|(INFO, WARNING, ERROR, FATAL)|
|codigo|Integer|true||
|mensaje|String|true||
|descripcion|String|true||

#### Respuesta
|Attribute|Type|Required|Enum|
| ------------- |:-------------:|-------------|-------------|
|resultados|Array[object]|false|(INFO, WARNING, ERROR, FATAL)|
|totalRegistros|Integer|true||
|estampaTiempo|String|true||
|mensajes|Array[Mensaje]|false||