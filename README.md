# Order System AOP

Sistema de gestión de pedidos desarrollado con **Spring Core** y **Spring AOP**, siguiendo una arquitectura profesional y aplicando conceptos avanzados de programación orientada a aspectos.  
Este proyecto forma parte del **Proyecto 2** del temario de Spring, construido sobre la base del **Proyecto 1 (Spring Core)**.

---

## 📌 Objetivo del Proyecto

Implementar un sistema real donde se apliquen:

- Inversión de Control (IoC)
- Inyección de Dependencias (DI)
- Estereotipos de Spring (`@Component`, `@Service`, `@Controller`)
- Ciclo de vida de beans (`@PostConstruct`, `@PreDestroy`)
- Programación Orientada a Aspectos (AOP)
- Pointcuts reutilizables
- Logging transversal
- Validación transversal
- Medición de tiempo de ejecución

El propósito es demostrar cómo AOP permite separar las **preocupaciones transversales** (logging, validación, métricas) de la lógica de negocio.

---

## 🧱 Arquitectura del Proyecto
src/main/java/org/devtaller/proyecto/ 
│ ├── aspect/ │   ├── LoggingAspect.java │   ├── ValidationAspect.java │   └── Pointcuts.java │ ├── controller/ │   └── OrderController.java │ ├── service/ │   ├── OrderService.java │   └── impl/OrderServiceImpl.java │ ├── model/ │   └── Order.java │ ├── exception/ │   └── InvalidParameterException.java │ └── config


---

## ⚙️ Tecnologías Utilizadas

- **Java 17**
- **Spring Boot 3**
- **Spring Core**
- **Spring AOP**
- **Spring Web**
- **Maven**
- **Lombok (opcional)**

---

## 🧩 Características Principales

### 🔍 AOP (Aspect-Oriented Programming)
- `@Before` → Logging de entrada  
- `@After` → Logging de salida  
- `@AfterReturning` → Logging del valor devuelto  
- `@AfterThrowing` → Logging de errores  
- `@Around` → Medición de tiempo de ejecución  
- Pointcuts reutilizables para:
  - Capa de servicio  
  - Capa de controlador  
  - Métodos con parámetros Long  

### 🛡️ Validación Transversal
- IDs nulos o inválidos  
- Parámetros null  
- Excepciones personalizadas  

### 🧩 Lógica de Negocio Limpia
- El servicio no contiene validaciones repetitivas  
- Los aspectos manejan todo lo transversal  
- Arquitectura escalable y mantenible  

---

## 🚀 Cómo Ejecutar

1. Clonar el repositorio  
2. Importar como proyecto Maven  
3. Ejecutar la clase principal de Spring Boot  
4. Consumir los endpoints desde Postman, Thunder Client o navegador

---

## 📡 Endpoints Disponibles

### Crear pedido

Body:
```json
{
  "customerName": "Juan Pérez",
  "description": "Laptop Lenovo",
  "totalAmount": 2500.0
}
```
Actualizar pedido
PUT /api/orders/{id}

Buscar pedido
GET /api/orders/{id}

Eliminar pedido
DELETE /api/orders/{id}

### 🧪 Casos de Prueba AO
✔ Logging completo
POST /api/orders

Genera:
• 	BEFORE
• 	AROUND (inicio)
• 	AFTER
• 	RETURN
• 	AROUND (fin con tiempo)

### ❌ ID inválido
GET /api/orders/0

Genera:
- ValidationAspect → InvalidParameterException
- LoggingAspect → AFTER THROWING


### ❌ Actualizar ID inexistente
PUT /api/orders/999

Genera:
- ValidationAspect → OK
- Servicio lanza RuntimeException
- LoggingAspect → AFTER THROWING

### 📄 Ejemplo de Logs Reale
➡️ [BEFORE] Ejecutando: OrderServiceImpl.createOrder(..)

⏳ [AROUND] Iniciando: OrderServiceImpl.createOrder(..)

⬅️ [AFTER] Finalizó: OrderServiceImpl.createOrder(..)

✅ [RETURN] Método: OrderServiceImpl.createOrder(..)

⏱️ [AROUND] Finalizó: OrderServiceImpl.createOrder(..) | Tiempo: 4 ms





















