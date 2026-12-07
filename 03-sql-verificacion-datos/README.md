# Verificación de datos con SQL

Pruebas de la API de Urban Grocers verificando el efecto real en la base de datos.

- **BUG -01:** la API responde 200 y guarda el producto 9999, que no existe en el catálogo; la base de datos lo confirma.
- **BUG - 2:** la API responde 500 ante datos inválidos (productsList no es arreglo, falta quantity, quantity con tipo incorrecto) y la base de datos queda sin cambios.

Cada bug incluye capturas de la llamada y de la consulta SQL, y un caso de control con un producto válido.
