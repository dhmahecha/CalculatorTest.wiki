### Operations

| Recurso | HTTP method | URL | Path params | Body | Response |
| ------------- |:-------------:|-------------|-------------|-------------|-------------|
|get_session|GET|http[s]://host:[puerto]/calculator/v1/sessions|id:string(identificador de la sesión)||respuesta:Respuesta(esquema de tipo respuesta)|
|add_operand|POST|http[s]://host:[puerto]/calculator/v1/sessions/{id}/operands||operand:double(operando)|respuesta:Respuesta(esquema de tipo respuesta)|
|add_operand|POST|http[s]://host:[puerto]/calculator/v1/sessions/{id}/operations||calculator:Calculator(esquema de tipo calculadora)|respuesta:Respuesta(esquema de tipo respuesta)|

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

A continuación se adjunta el contrato en especificación OpenApi 3.1:

[OpenApi 3.1 contract](https://drive.google.com/file/d/1S_J6RUD54__-rs9UJ9_qqlofipWx14io/view?usp=sharing)