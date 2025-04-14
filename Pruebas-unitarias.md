Registrar un nuevo producto:
***
POST http://localhost:3000/products
{
  "name": "Nuevo Producto",
  "code": "C001",
  "price": 25,
  "quantity": 50
}

***
Actualizar un producto:
***
PUT http://localhost:3000/products/C001
{
  "price": 30,
  "quantity": 60
}
