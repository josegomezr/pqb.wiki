# API

El paquete por ahora expone 4 objetos (`Select`, `Delete`, `Create`, `Update`) que brindan la interfaz mínima para generar el SQL que cubra las 4 operaciones elementales (`Crear`, `Leer`, `Editar` y `Eliminar`).
Todos los Objetos exponen un metodo `result()` que produce la consulta SQL como cadena (`str`).

## `pqb.Select`

* `constructor(*args : [str])`:  
    Constructor e inicializador.
    - `args`: Campos para la proyección.
        Los campos son convertidos a alias y escapados cuando el nombre tiene presente ` as ` (nótese el espacio antes y despues de la clausula `as`).

* `from_(table : [str], alias : [str|None] )`:  
    Especifica la clausula `FROM` de la consulta, *aka* el origen de datos.
    - `table`: Especifica el origen de datos.
    - `alias`: Especifica un alias para el origen de datos.

* `where(field : [str|dict], value = [any|None], operator = [str|None])`:  
    Especifica condiciones para la consulta (clausula WHERE). 
    - `field`: Especifica el campo para la comparación.
        Si `field` es de tipo `str`, entonces `value` es obligatorio. De lo contrario si `field` es de tipo `dict`, entonces se agrega sucesivamente cada par clave-valor como condiciones. Sucesivas llamadas harán que las condiciones se unen con el operador lógico `AND`.
    - `value`: Especifica el valor de la comparación.
    - `operator`: Especifica el operador para la comparación.
        Si se omite se asume que el operador es `=`.

* `where_or(field : [str|dict], value = [any|None], operator = [str|None])`:  
    Especifica condiciones para la consulta (tal como `where`), la diferencia es que las llamadas sucesivas a este método son unidas con el operador logico `OR`.

* `group_by(*fields : [str])`:  
    Especifica los campos usados por la clausula `GROUP BY` para el agrupamiento.  
    - `fields`: especifica los campos usados para el agrupamiento.

* `order_by(field : [str], orientation [str])`:  
    Especifica los criterios usados por la clausula `ORDER BY` para el ordenamiento.
    - `field`: especifica el campo para ordenar
    - `orientation`: Define la orientación del ordenamiento (ascendente o descendente). por defecto `'ASC'`

### Ejemplos
```python
# Un ejemplo simple:
pqb.Select('a', 'b', 'c').from_('V').where('a', 'b').result()
# Produce:
# SELECT a, b, c FROM V WHERE a = 'b'
```
```python
# Un ejemplo mas complejo
pqb.Select().from_('V').where({
	'alpha': 'beta',
	'gamma': 'delta',
}).where_or({
	'pi': 'omega'
}).result()
# Produce:
SELECT * FROM V WHERE alpha = 'beta' AND gamma = 'delta' OR pi = 'omega'
```