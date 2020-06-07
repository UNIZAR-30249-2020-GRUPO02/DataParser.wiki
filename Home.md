Welcome to the DataParser wiki!

# DataParser
## Versión 1.0
## Estado
La aplicación obtiene datos sin procesar de una base de datos PostgreSQL/Postgis y los procesa para adecuarlos al modelo de dominio utilizado, guardándolos de nuevo.
### Parser class
Contiene la operación que trata los datos, utilizando la parte del modelo de dominio necesario (Espacio, Equipamiento, Ubicación y TipoEquipamiento), descarta los espacios no válidos y crea nuevos objetos Espacio, adecuando los campos a partir de los datos obtenidos.
