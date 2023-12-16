# Treidi-Proyecto rotatorio 2024-1 DID (Backend)

---

ℹ️ Summary

Utilizamos los servicios de AWS para el desarrollo de una tienda en linea.

---

📄 Background

El proyecto utilzia el servicio de dynamoDB incluido en AWS para almacenar los datos de los productos de la tienda, este servicio esta alojado en un contenedor de localstack para poder realizar las pruebas de su correcta funcionalidad.

Helpful Links:
[Documentación de LocalStack](https://docs.localstack.cloud/overview/)
[AWS CLI dynamoDB](https://docs.aws.amazon.com/cli/latest/reference/dynamodb/)

---

🎯 Problem
Los productos manejados por la tienda en linea pertenecen a una gran variedad de categorías cada una con una serie de características particular a cada una, el uso de dynamoDB, una base de datos no relacional, nos permite almacenar fácilmente esta variedad de productos sin la necesidad de definir una tabla para cada categoría con características distintas.

El uso de localStack nos permite verificar la funcionalidad del proyecto sin preocuparnos por tarifas de uso de AWS.

---

🏗️ Design

- LocalStack: El contenedor de localStack nos d acceso local a diferentes servicios de AWS.
- DynamoDB: Base de datos documental usada para almacenar los productos de la tienda.
- JavaScript: Utilizamos el SDK de AWS para javascript para integrar el frontend y el backend.

Tabla de productos.
![Screenshot 2023-12-15 213409](https://github.com/Patricio2002/treidi/assets/112033177/12cca697-3c80-4056-8c28-a792a6ed29b1)

Ejemplo de producto.
![Screenshot 2023-12-15 213525](https://github.com/Patricio2002/treidi/assets/112033177/b697fd12-3973-4a66-8e2c-7777736682a5)

---

✅ Done Definition

- Creación exitosa del contenedor de localstack.
- Inserción y consulta exitosa de productos a la base da datos.

Test plan:
Positive Tests:
La pagina web tiene acceso a la base de datos.
La consulta de productos regresa los datos esperados a la pagina web.

Negative Tests:
La pagina web no tiene acceso a la base de datos,causado por errores en la configuración de seguridad de CORS.
La pagina web no recibe los datos de producto esperados.

