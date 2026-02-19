# API Taller Mecánico

## Descripción

API REST para la gestión operativa de un taller mecánico automotriz.  
Permite administrar clientes, vehículos, citas, mecánicos y órdenes de servicio siguiendo un flujo real de operación.

El sistema modela el proceso completo del taller:

Cliente → Vehículo → Cita → Orden de servicio → Asignación de mecánico → Cambio de estado → Cierre.

Este proyecto está diseñado como base para una futura aplicación web o móvil, aplicando buenas prácticas de arquitectura backend.

---

# Problema que resuelve

Muchos talleres pequeños gestionan citas y órdenes de servicio de forma manual (papel, Excel o WhatsApp), lo que genera:

- Doble agendamiento
- Pérdida de información
- Falta de trazabilidad
- Dificultad para medir productividad

Esta API centraliza la operación del taller y permite estructurar el flujo de trabajo de forma digital.

---

# Usuario objetivo

- Dueño del taller
- Recepcionista
- Jefe de mecánicos
- Administrador

---

# Alcance (MVP)

## Recursos principales

### Clients
- GET /clients
- POST /clients
- GET /clients/{id}
- DELETE /clients/{id}

### Vehicles
- GET /vehicles
- POST /vehicles
- GET /vehicles/{id}
- GET /clients/{id}/vehicles

### Appointments
- GET /appointments
- POST /appointments
- DELETE /appointments/{id}

### Service Orders
- GET /orders
- POST /orders
- PATCH /orders/{id}/status
- POST /orders/{id}/assign-mechanic

### Mechanics
- GET /mechanics
- POST /mechanics
- GET /mechanics/{id}

---

# Flujo Operativo

1. Se registra un cliente.
2. Se registra su vehículo.
3. Se agenda una cita.
4. Se genera una orden de servicio.
5. Se asigna un mecánico.
6. Se cambia el estado de la orden.
7. Se cierra la orden.

---

# Reglas de negocio

- No se puede agendar una cita en el pasado.
- Un cliente no puede tener dos citas en la misma fecha y hora.
- No se puede crear una orden sin una cita previa.
- Una orden debe tener al menos un mecánico asignado.
- El estado de la orden solo puede avanzar en el siguiente flujo:

  pending → in_progress → completed

- Una orden completada no puede modificarse.
- Un mecánico no puede tener más de 3 órdenes en estado `in_progress`.
- No se puede eliminar un cliente si tiene órdenes activas.

---

# Ejemplo de funcionamiento

## Endpoint 1

### POST /appointments

### Request

```json
{
  "client_id": 1,
  "vehicle_id": 2,
  "scheduled_at": "2026-03-10T10:00:00"
}
```

### Endpoint 2
**PATCH /orders/15/status**
### Request
```json
{
  "status": "in_progress"
}
```
### Response
```json
{
  "id": 15,
  "previous_status": "pending",
  "current_status": "in_progress"
}
```
