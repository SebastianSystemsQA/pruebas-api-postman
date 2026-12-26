# Pruebas de API con Postman y Newman

Colección de pruebas sobre la API pública [DummyJSON](https://dummyjson.com), con 10 requests y 33 validaciones.

## Qué se prueba
- **Autenticación:** login y uso del token en un endpoint protegido.
- **Productos:** listado con paginación, consulta por ID, creación y actualización.
- **Flujo de carrito:** creación y verificación con datos encadenados.
- **Otras validaciones:** tiempo de respuesta y producto inexistente (404).

## Técnicas usadas
Assertions en JavaScript, variables de colección, pre-request scripts y validación de JSON Schema.

## Hallazgo
DummyJSON no guarda los carritos creados, por lo que al consultarlos responde 404. Está documentado en el request 08.

## Cómo ejecutarla
```bash
npm install -g newman newman-reporter-htmlextra
newman run RamosSebastian_Coleccion.postman_collection.json -r cli,htmlextra
```

## Autor
Sebastián Ramos, Analista en Sistemas.
