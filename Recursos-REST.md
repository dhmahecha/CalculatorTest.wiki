### Operaciones 

| Recurso | HTTP method | URL |Path params|Body|
| ------------- |:-------------:|-------------|-------------|-------------|
|get_session|GET|http[s]://host:[puerto]/calculator/v1/sessions|id:string(identificador de la sesión)||
|add_operand|POST|http[s]://host:[puerto]/calculator/v1/sessions/{id}/operands||operand:double(operando)|
|add_operand|POST|http[s]://host:[puerto]/calculator/v1/sessions/{id}/operations||calculator:Calculator(esquema de tipo calculadora)|