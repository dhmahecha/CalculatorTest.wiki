### Operaciones 

| Recurso | HTTP method | URL |Parametros Entrada|
| ------------- |:-------------:|-------------|-------------|
|Listar personas|GET|http[s]://url_servidor:[puerto]/persons/||
|Crear persona|POST|http[s]://url_servidor:[puerto]/persons/|{"personName": {"firstName": "[cadena de texto]","lastName": "[cadena de texto]"},"idType": "[valor del enum de tipo IdType]","gender": "[valor del enum de tipo gender]","email": "[cadena de texto]","phone": [cadena de texto],"mobile": [cadena de texto],"birthdate" : "[YYYY-MM-ddTHH:mm:ss.SSSZ]","identification" : "[cadena de texto]"}|