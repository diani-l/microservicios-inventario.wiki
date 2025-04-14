microservices-inventory/
│
├── product-service/             # Servicio de gestión de productos (Node.js)
│   ├── Dockerfile               # Contenedor de Docker para el servicio
│   ├── package.json             # Dependencias de Node.js
│   ├── index.js                 # Código principal del servicio de productos
│   └── products.json            # Archivo JSON con los productos
│
├── total-value-service/         # Servicio de cálculo del valor total (Python)
│   ├── Dockerfile               # Contenedor de Docker para el servicio
│   ├── requirements.txt         # Dependencias de Python
│   ├── app.py                   # Código principal del servicio de cálculo
│
├── docker-compose.yml           # Orquestación de Docker
├── .gitignore                   # Para excluir archivos innecesarios
└── README.md                    # Documentación

***
Servicio de Gestión de Productos (Node.js)
***
# Usar una imagen base de Node.js
FROM node:16

# Establecer el directorio de trabajo
WORKDIR /app

# Copiar los archivos de package.json y package-lock.json
COPY package*.json ./

# Instalar dependencias
RUN npm install

# Copiar el resto de los archivos
COPY . .

# Exponer el puerto que usará el servicio
EXPOSE 3000

# Comando para iniciar el servicio
CMD ["node", "index.js"]

***
 index.js
***
const express = require('express');
const fs = require('fs');
const axios = require('axios');

const app = express();
app.use(express.json());

const PRODUCTS_FILE = './products.json';

// Ruta para obtener todos los productos
app.get('/products', (req, res) => {
    fs.readFile(PRODUCTS_FILE, 'utf8', (err, data) => {
        if (err) return res.status(500).send('Error al leer los productos');
        res.json(JSON.parse(data));
    });
});

// Ruta para agregar un nuevo producto
app.post('/products', (req, res) => {
    const { name, code, price, quantity } = req.body;

    const newProduct = {
        name,
        code,
        price,
        quantity,
        totalValue: 0,  // Este valor se actualizará por el servicio de cálculo
    };

    fs.readFile(PRODUCTS_FILE, 'utf8', (err, data) => {
        if (err) return res.status(500).send('Error al leer los productos');
        
        const products = JSON.parse(data);
        products.push(newProduct);

        fs.writeFile(PRODUCTS_FILE, JSON.stringify(products, null, 2), (err) => {
            if (err) return res.status(500).send('Error al guardar el producto');
            
            // Llamada al servicio de cálculo de valor total
            axios.post('http://total-value-service:5000/calculate', newProduct)
                .then(response => {
                    newProduct.totalValue = response.data.totalValue;
                    res.json(newProduct);
                })
                .catch(error => res.status(500).send('Error al calcular el valor total'));
        });
    });
});

// Ruta para actualizar un producto
app.put('/products/:code', (req, res) => {
    const { code } = req.params;
    const { price, quantity } = req.body;

    fs.readFile(PRODUCTS_FILE, 'utf8', (err, data) => {
        if (err) return res.status(500).send('Error al leer los productos');

        let products = JSON.parse(data);
        let product = products.find(p => p.code === code);

        if (!product) return res.status(404).send('Producto no encontrado');

        product.price = price || product.price;
        product.quantity = quantity || product.quantity;

        // Llamada al servicio de cálculo de valor total
        axios.post('http://total-value-service:5000/calculate', product)
            .then(response => {
                product.totalValue = response.data.totalValue;

                fs.writeFile(PRODUCTS_FILE, JSON.stringify(products, null, 2), (err) => {
                    if (err) return res.status(500).send('Error al actualizar el producto');
                    res.json(product);
                });
            })
            .catch(error => res.status(500).send('Error al calcular el valor total'));
    });
});

// Iniciar el servidor
app.listen(3000, () => {
    console.log('Servicio de productos ejecutándose en el puerto 3000');
});

***
products.json (Ejemplo de datos iniciales)
***
[
    {
        "name": "Producto A",
        "code": "A001",
        "price": 50,
        "quantity": 100,
        "totalValue": 0
    },
    {
        "name": "Producto B",
        "code": "B001",
        "price": 30,
        "quantity": 200,
        "totalValue": 0
    }
]

***
Servicio de Cálculo del Valor Total (Python)
***
# Usar una imagen base de Python
FROM python:3.9-slim

# Establecer el directorio de trabajo
WORKDIR /app

# Copiar los archivos de requirements.txt
COPY requirements.txt ./

# Instalar las dependencias
RUN pip install -r requirements.txt

# Copiar el resto de los archivos
COPY . .

# Exponer el puerto que usará el servicio
EXPOSE 5000

# Comando para iniciar el servicio
CMD ["python", "app.py"]

***
requirements.txt
***
flask
requests

***
app.py
***
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/calculate', methods=['POST'])
def calculate_total_value():
    data = request.get_json()
    
    price = data.get('price')
    quantity = data.get('quantity')
    
    if price is None or quantity is None:
        return jsonify({'error': 'Precio y cantidad son requeridos'}), 400
    
    total_value = price * quantity
    return jsonify({'totalValue': total_value})

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)

***
Docker Compose (docker-compose.yml)
***
version: '3'
services:
  product-service:
    build:
      context: ./product-service
    ports:
      - "3000:3000"
    volumes:
      - ./product-service/products.json:/app/products.json
    depends_on:
      - total-value-service

  total-value-service:
    build:
      context: ./total-value-service
    ports:
      - "5000:5000"

***
.gitignore
***
node_modules/
__pycache__/
*.pyc
*.log

***
README.md
***
# Microservicios para Gestión de Inventario

## Descripción

Este sistema consta de dos microservicios:

1. **Servicio de productos**: Permite registrar, consultar y actualizar productos.
2. **Servicio de cálculo de valor total**: Calcula el valor total del inventario de un producto basado en el precio y la cantidad.

## Requisitos

- Docker
- Docker Compose

## Cómo usar

1. Clona el repositorio.
2. En la raíz del proyecto, ejecuta:

```bash
docker-compose up --build
