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

[OpenApi 3.1 contract](https://uniandes-my.sharepoint.com/personal/dh_mahecha_uniandes_edu_co/_layouts/15/download.aspx?UniqueId=43abd954b8b448e6a555f16d94ca3b8d&e=H9PNFa)