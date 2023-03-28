# Diagrama de clases
![image](https://user-images.githubusercontent.com/68755819/227957827-05b64f45-9110-44a9-8995-d30140e51416.png)

# Diagrama de arquitectura
![Arquitectura](https://user-images.githubusercontent.com/68755819/228112419-5c7d9c75-176e-498d-a082-e5b0ebd5efde.png)

# Funcionalidades adicionales
## Filtro de zapatos por marca
Los usuarios pueden filtrar los zapatos por marca utilizando un menú desplegable. Las opciones del menú se generan dinámicamente a partir de las marcas existentes en la base de datos.

## Filtro de zapatos por tipo
Los usuarios pueden filtrar los zapatos por tipo utilizando un menú desplegable. Las opciones del menú incluyen "en subasta" y "en compra inmediata". Estas opciones se almacenan en la base de datos como una columna booleana llamada "is_bid".

## Barra de búsqueda para zapatos por marca y modelo
Los usuarios pueden buscar zapatos por marca y modelo utilizando una barra de búsqueda. Al ingresar los términos de búsqueda, se realizan consultas en la base de datos para encontrar los zapatos que coincidan con los criterios.

## Generación de la orden de compra en PDF
Cuando un usuario realiza una compra, se genera una orden de compra en formato PDF. La orden de compra incluye la información de la compra y se puede descargar desde el sitio web. Esto permite que los usuarios tengan una copia de su orden de compra para referencia futura.