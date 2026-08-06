# Implementación del Patrón Creacional

## Módulo: Procesamiento de Compra (Checkout)

### Problema
Si toda la lógica permanecía en la vista, quedarían acopladas en un solo lugar:
la captura del request, las validaciones de negocio, la persistencia del pedido
y la decisión de enviar correo real o mock. Eso viola SRP, dificulta las pruebas
unitarias y acopla la capa de presentación a detalles de infraestructura.

### Solución arquitectónica
Separamos responsabilidades por capas y aplicamos dos patrones creacionales:

| Capa | Componente | Responsabilidad |
|------|------------|-----------------|
| Interfaz | `CheckoutView` | Crear dependencias y delegar (< 15 líneas) |
| Aplicación | `CheckoutService` | Orquestar el caso de uso |
| Dominio | `PedidoBuilder` | Construir y validar el `Pedido` |
| Infraestructura | `NotificationFactory` | Elegir implementación de notificación |

- **Service Layer:** la vista solo instancia e inyecta; no conoce validaciones ni persistencia.
- **Builder (`PedidoBuilder`):** construcción paso a paso (Fluent Interface). Las invariantes
  (cliente, dirección, total > 0) se garantizan en `.build()` antes del `.save()`.
- **Factory (`NotificationFactory`):** lee `EMAIL_MODE` y retorna `EmailService` o
  `MockEmailService`, ambos bajo `NotificationService` (DIP).

### Justificación de diseño
- **¿Por qué Builder y no un constructor simple?** El pedido tiene varios campos y
  reglas de validación; el Builder concentra esa complejidad y evita objetos inválidos.
- **¿Por qué Factory para notificaciones?** La elección Mock/Real es un detalle de
  entorno. La vista/servicio dependen de la abstracción, no de la clase concreta.
- **¿Por qué inyección de dependencias?** `CheckoutService` recibe el servicio de
  notificación; se puede testear sin enviar correos reales.

### Diagrama de clases e interacción

```mermaid
classDiagram
    class CheckoutView {
        +post(request)
    }
    class CheckoutService {
        -notification_service
        +procesar_compra(request)
    }
    class PedidoBuilder {
        -pedido: Pedido
        +set_cliente(cliente)
        +set_direccion(direccion)
        +set_total(total)
        +build() Pedido
    }
    class Pedido {
        +cliente
        +direccion
        +total
        +save()
    }
    class NotificationFactory {
        +create()$ NotificationService
    }
    class NotificationService {
        <<abstract>>
        +enviar_confirmacion(cliente)*
    }
    class EmailService
    class MockEmailService

    CheckoutView ..> NotificationFactory : create()
    CheckoutView ..> CheckoutService : inyecta dependencia
    CheckoutService --> NotificationService : usa
    CheckoutService ..> PedidoBuilder : construye Pedido
    PedidoBuilder --> Pedido : crea y valida
    NotificationFactory ..> EmailService : EMAIL_MODE=REAL
    NotificationFactory ..> MockEmailService : EMAIL_MODE=MOCK
    EmailService --|> NotificationService
    MockEmailService --|> NotificationService
```

**Flujo:** `CheckoutView.post` → `NotificationFactory.create()` → instancia
`CheckoutService` → `PedidoBuilder.build()` → `pedido.save()` →
`notification_service.enviar_confirmacion()`.

### Snippet clave

```python
# store/views.py
class CheckoutView(View):
    def post(self, request):
        notification = NotificationFactory.create()
        service = CheckoutService(notification)
        return JsonResponse(service.procesar_compra(request))

# store/services.py
def procesar_compra(self, request):
    cliente = request.POST.get("cliente")
    direccion = request.POST.get("direccion")
    total = request.POST.get("total")
    if not cliente or not direccion or not total:
        return {"error": "Todos los campos son obligatorios"}

    pedido = (
        PedidoBuilder()
        .set_cliente(cliente)
        .set_direccion(direccion)
        .set_total(total)
        .build()  # validaciones de dominio
    )
    pedido.save()
    self.notification_service.enviar_confirmacion(cliente)
    return {"mensaje": "Compra realizada correctamente"}
```
