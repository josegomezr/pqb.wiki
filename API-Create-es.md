## `pqb.Create`

* `constructor(type : [str])`:  
    Constructor e inicializador.
    - `type`: recurso a crear
        Por el momento VERTEX | EDGE son los tipos validos.

* `from_(From : [str] )`:  
    Especifica el origen de un EDGE
    - `From`: Vértice origen.
* `to(to : [str] )`:  
    Especifica el destino de un EDGE
    - `to`: Vértice destino.

* `class_(_class : [str])`:  
    Especifica la clase del recurso que se va a crear. 
    - `_class`: Clase de recurso.

* `set(field : [str|dict], value = [any|None])`:  
    Especifica datos para ser guardados en el recurso.

* `content(data : [dict])`:  
    Especifica datos para ser guardados en el recurso.


### Ejemplos
```python
# Un ejemplo simple de vertice:
pqb.Create('VERTEX').class_('V').set('a', 'b').result()
# Produce:
# CREATE VERTEX V CONTENT {'a': 'b'}
```
```python
# Un ejemplo simple de lado:
pqb.Create('EDGE').class_('E').from_('#9:0').to('#9:1').result()
# Produce:
CREATE EDGE E FROM #9:0 TO #9:1
```