# 📋 Requerimientos del Sistema

## ✅ Requerimientos Funcionales (10%)

| Nº | Requerimiento Funcional |
|----|--------------------------|
| 1  | El sistema debe permitir registrar productos con nombre, código único, precio unitario y cantidad disponible. |
| 2  | El sistema debe permitir consultar la información de productos previamente registrados. |
| 3  | El sistema debe permitir actualizar el precio o la cantidad de un producto existente. |
| 4  | El sistema debe calcular automáticamente el valor total de un producto como (precio unitario × cantidad). |
| 5  | El sistema debe actualizar el valor total cada vez que se modifique el precio o la cantidad de un producto. |
| 6  | El sistema debe delegar el cálculo del valor total a un microservicio independiente. |
| 7  | El sistema debe comunicarse internamente mediante peticiones HTTP REST entre servicios. |
| 8  | El sistema debe almacenar los productos y sus datos en archivos JSON. |
| 9  | El sistema debe mantener consistencia entre los datos del producto y su valor total calculado. |

---

## ✅ Requerimientos No Funcionales (10%)

| Nº | Requerimiento No Funcional |
|----|-----------------------------|
| 1  | El sistema debe estar basado en una arquitectura de microservicios. |
| 2  | El sistema debe separar claramente la responsabilidad de cada servicio, de modo que uno gestione productos y otro realice el cálculo. |
| 3  | El sistema debe desarrollarse utilizando Node.js para el servicio de productos y Python para el servicio de cálculo. |
| 4  | El sistema debe utilizar Docker para contenerizar cada microservicio. |
| 5  | El sistema debe ser orquestado mediante Docker Compose para facilitar su ejecución conjunta. |
| 6  | El sistema debe responder a solicitudes CRUD en un tiempo menor a 2 segundos. |
| 7  | El sistema debe exponer sus funcionalidades a través de APIs REST estandarizadas. |
| 8  | El sistema debe contar con documentación clara y completa (README, instrucciones de despliegue, etc.). |
| 9  | El sistema debe implementar pruebas unitarias en los servicios críticos. |
| 10 | El sistema debe manejar errores de forma adecuada, como entradas inválidas o fallos de comunicación entre servicios. |

# 📖 Historias de Usuario

## 1. Registro de productos

**Como** administrador de inventario  
**Quiero** registrar nuevos productos con sus detalles básicos (nombre, código, precio, cantidad)  
**Para** mantener actualizado el catálogo de productos

---

## 2. Cálculo automático del valor total

**Como** analista financiero  
**Quiero** que el sistema calcule automáticamente el valor total del inventario por producto  
**Para** tener información precisa y actualizada para la toma de decisiones financieras

---

## 3. Consulta de productos

**Como** gerente de operaciones  
**Quiero** consultar la información completa de los productos incluyendo su valor total  
**Para** tomar decisiones informadas sobre compras, ventas y reposición de inventario

---

## 4. Separación de servicios

**Como** desarrollador del sistema  
**Quiero** que el sistema esté dividido en servicios independientes (productos y cálculo)  
**Para** facilitar el mantenimiento, escalabilidad y reutilización del código

---

## 5. Despliegue automático

**Como** responsable de infraestructura  
**Quiero** poder levantar todo el sistema automáticamente con Docker Compose  
**Para** asegurar que todos los servicios funcionen correctamente en cualquier entorno

---

## 6. Validación del rendimiento

**Como** usuario del sistema  
**Quiero** que las operaciones de registro, consulta y actualización respondan rápidamente  
**Para** evitar retrasos al interactuar con el sistema durante el uso diario

# 🎯 Atributos de Calidad y ASR's

A continuación se listan los atributos de calidad identificados para el sistema y los requisitos arquitectónicamente significativos (ASR’s) que justifican decisiones clave en la arquitectura:

| Atributo de Calidad | Descripción | ASR (Architecturally Significant Requirement) |
|---------------------|-------------|-----------------------------------------------|
| **Modularidad** | Capacidad del sistema de estar dividido en componentes independientes que se encargan de responsabilidades distintas. | El sistema debe separar el cálculo del valor total en un microservicio independiente del servicio de gestión de productos. |
| **Escalabilidad** | Habilidad del sistema para adaptarse al aumento de carga o usuarios sin perder rendimiento. | Cada microservicio debe estar contenerizado con Docker para poder escalarse individualmente según la demanda. |
| **Mantenibilidad** | Facilidad para modificar el sistema sin introducir errores o afectar otras partes. | El sistema debe estar documentado y dividido en servicios independientes para facilitar el mantenimiento y la evolución del software. |
| **Interoperabilidad** | Capacidad de interactuar y comunicarse con otros sistemas o servicios. | Los microservicios deben comunicarse a través de APIs REST usando HTTP y JSON como formato estándar. |
| **Disponibilidad** | Capacidad del sistema de estar disponible cuando se requiere, minimizando tiempos de caída. | El sistema debe poder recuperarse ante errores de comunicación entre servicios, implementando manejo de errores y posibles reintentos. |
| **Rendimiento** | Tiempo de respuesta del sistema ante operaciones comunes. | El sistema debe responder a operaciones CRUD en menos de 2 segundos bajo condiciones normales. |
| **Simplicidad** | Diseño claro, sin componentes innecesarios o sobreingeniería. | El sistema debe usar archivos JSON en lugar de bases de datos complejas para la persistencia, y no usar herramientas adicionales innecesarias. |
| **Portabilidad** | Capacidad del sistema para ejecutarse en distintos entornos sin cambios. | El sistema debe estar contenerizado con Docker, lo que permite ejecutarlo en cualquier máquina con Docker instalado. |

#  Diagrama UML

<img src="https://github.com/user-attachments/assets/6bd1f6fe-5666-454a-8109-4d39466e11a0" alt="Diagrama UML" width="300"/>

![89054139-f0d1-4523-bf2b-f9fcf09b73e2](https://github.com/user-attachments/assets/6bd1f6fe-5666-454a-8109-4d39466e11a0)

🧩 Explicación del Diagrama UML
1. 🟦 ProductoService (Servicio de Productos)
Este microservicio está implementado en Node.js y se encarga de gestionar los productos registrados por el usuario.

Responsabilidades:
Crear productos (POST /products)

Consultar todos los productos (GET /products)

Consultar un producto por ID (GET /products/:id)

Actualizar productos (PUT /products/:id)

Persistir los datos en products.json

Enviar datos al CalculationService para obtener el valor total

Atributos simulados (JSON):
id: string

name: string

unit_price: number

quantity: number

valueTotal: number

Métodos principales (rutas HTTP):
+createProduct()

+getAllProducts()

+getProductById()

+updateProduct()

+callCalculationService()

2. 🟩 CalculationService (Servicio de Cálculo)
Este microservicio está desarrollado en Python (Flask) y es responsable de calcular el valor total de un producto.

Responsabilidad:
Recibir unit_price y quantity

Retornar valueTotal = unit_price * quantity

Método principal:
+calculateTotal(): POST /CalculateValueTotal

---
🔄 Relación entre servicios
ProductoService depende de CalculationService para obtener el campo valueTotal.

La comunicación se realiza mediante peticiones HTTP usando axios.
