# API

El paquete por ahora expone 4 objetos (`Select`, `Delete`, `Create`, `Update`) que brindan la interfaz mínima para generar el SQL que cubra las 4 operaciones elementales (`Crear`, `Leer`, `Editar` y `Eliminar`).
Todos los Objetos exponen un metodo `result()` que produce la consulta SQL como cadena (`str`).

* [pqb.Select]
* [pqb.Delete] @todo
* [pqb.Create] @todo
* [pqb.Update] @todo


[pqb.Select]: wiki/API-Select-es.md
[pqb.Delete]: wiki/API-Delete-es.md
[pqb.Create]: wiki/API-Create-es.md
[pqb.Update]: wiki/API-Update-es.md