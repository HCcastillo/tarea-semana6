# Sistema de Gestión de Restaurante

## Descripción

Este proyecto corresponde a un sistema básico de gestión de un restaurante desarrollado en Python utilizando Programación Orientada a Objetos (POO). Su objetivo es demostrar el uso de clases, objetos, encapsulación y la organización del código en diferentes módulos.

## Estructura del proyecto

```
restaurante/
│
├── main.py
├── README.md
├── modelos/
│   ├── __init__.py
│   ├── producto.py
│   ├── cliente.py
│   └── restaurante.py
```

## Clases principales

### Producto
Representa los productos que ofrece el restaurante.

Atributos:
- Nombre
- Precio
- Disponibilidad

Métodos:
- Obtener precio.
- Cambiar precio.
- Mostrar información.

### Cliente
Representa a los clientes registrados en el sistema.

Atributos:
- Nombre
- Teléfono

Métodos:
- Mostrar información del cliente.

### Restaurante
Administra los productos y clientes registrados.

Funciones principales:
- Agregar productos.
- Registrar clientes.
- Mostrar productos.
- Mostrar clientes.

## Tecnologías utilizadas

- Python 3
- Programación Orientada a Objetos
- Módulos e importaciones

## Cómo ejecutar el proyecto

1. Descargar o clonar el proyecto.
2. Abrir la carpeta en Visual Studio Code.
3. Ejecutar el archivo principal:

```bash
python main.py
```

## Conceptos aplicados

- Clases y objetos.
- Encapsulación.
- Métodos.
- Constructores (`__init__`).
- Importación de módulos.
- Organización de proyectos en paquetes.

## Autor

Hugo Castillo