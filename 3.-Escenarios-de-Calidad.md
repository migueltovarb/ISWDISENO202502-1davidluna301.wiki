## Escenarios de Calidad del Sistema TotalPaper

|RQF |Atributo de calidad |Estímulo |Fuente |Ambiente |Respuesta esperada |Medida de éxito |Prioridad |
|-----|-----|-----|-----|-----|-----|-----|-----|
|01 |Rendimiento |Búsqueda con término de 3 caracteres |Usuario autenticado |Producción |Resultados en < 1 segundo |Latencia < 1000ms |Alta |
|02 |Precisión |Búsqueda por código exacto |Consultor |Producción |Producto correcto mostrado |100% de precisión en búsquedas |Alta |
|03 |Integridad |Producto con datos incompletos |Administrador |Producción |Validación y mensaje de error |Prevención del 100% de datos inválidos |Alta |
|04 |Usabilidad |Crear pedido con 10+ productos |Vendedor |Producción |Interfaz responsiva y fluida |Tiempo de creación < 3 minutos |Alta |
|05 |Trazabilidad |Consulta de pedidos |Vendedor |Producción |Listado completo y preciso |100% de trazabilidad |Alta |
|06 |Rendimiento |Exportación de pedido |Vendedor |Producción |Exportación en < 10 segundos |Tiempo autenticación < 10000ms |Alta |
|07 |Integridad |Pedido sin código de vendedor |Sistema |Producción |Bloqueo y notificación de error |0% de pedidos sin vendedor |Alta |