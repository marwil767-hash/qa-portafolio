# Pruebas de API — Urban Grocers

Pruebas manuales de la API con Postman y Swagger. El Excel del proyecto reúne los casos de prueba y los resultados.

- **UG-1:** validación de paquetes (BUG-01, BUG-02: respuestas 500 ante productsList que no es arreglo, quantity ausente o de tipo incorrecto).
- **UG-2:** cálculo de costo de entrega. Casos TC-01 a TC-08 (límites de horario, campo requerido, tipo de dato, estructura inválida) y 4 bugs documentados (horas fuera de rango devuelven `true`, falta `deliveryTime` devuelve 200, peso como texto, `count` como objeto).
- **UG-3:** carrito y pedido. Casos TC-01 a TC-08 y 3 bugs documentados.

Las capturas con tokens de autenticación visibles se excluyeron.
