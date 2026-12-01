# Casos de prueba de validador.sh
|Caso              |Entrada                  |Codigo esperado |
|------------------|-------------------------|----------------|
|sin argumentos    |(ninguno)                |2|
| Ruta inexistente | ./no - existe           |1|
| Directorio       | ./ datos /mi - dir      |0|
| Archivo regular  | ./ datos / archivo . txt |0|
| Archivo vacio    | ./ datos / vacio . txt   |0|
| Sin permiso      | ./ datos /sin - lectura . txt |3|
| Tipo desconocido | /dev / null               |4|

Nota: si se ejecutan como root,"sin permiso" devuelve 0 en vez de 3,
porque root puede leer cualquier archivo
