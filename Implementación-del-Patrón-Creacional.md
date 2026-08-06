# Implementación del Patrón Creacional

## Módulo: Procesamiento de Compra (Checkout)

**Problema:**
Si dejáramos toda la lógica en la vista, la captura de datos de la petición, las validaciones (verificar que el total sea mayor a cero, que el cliente no venga vacío), la creación en la base de datos y la decisión de si mandar un correo de prueba o real estarían acopladas. Esto violaría el principio de Responsabilidad Única (SRP) y haría que el código fuera difícil de testear y mantener.

**Solución Arquitectónica:**
Aplicamos una separación de responsabilidades en capas y usamos los siguientes patrones de diseño:

- **Service Layer (Capa de Aplicación):** Extrajimos toda la lógica de negocio a la clase `CheckoutService`. De esta manera, la vista (`CheckoutView`) quedó con menos de 15 líneas; su única responsabilidad es inicializar las dependencias y delegar la ejecución al servicio.
- **Patrón Factory:** Creamos `NotificationFactory` en la capa de infraestructura (`infra/`). Esta factoría se encarga de leer la variable de entorno (`EMAIL_MODE`) y decide dinámicamente si instanciar un servicio de correos real (`EmailService`) o de pruebas (`MockEmailService`).
- **Patrón Builder:** Implementamos un `PedidoBuilder` en la capa de dominio (`domain/`). Este patrón nos permitió construir el pedido paso a paso (Fluent Interface). Toda la lógica de validación de los datos reside dentro del método `.build()`, asegurándonos de que un objeto `Pedido` siempre esté en un estado válido antes de llegar al `.save()`.

### Diagrama de Clases e Interacción

A continuación, se muestra cómo interactúan estos componentes:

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
    class NotificationFactory {
        +create() NotificationInterface
    }
    
    CheckoutView ..> NotificationFactory : Obtiene servicio (Factory)
    CheckoutView ..> CheckoutService : Inyecta dependencia al instanciar
    CheckoutService ..> PedidoBuilder : Construye y valida Pedido
```

### Snippet Clave

```python
# store/views.py
class CheckoutView(View):
    def post(self, request):
        # Factory: decide la implementación a usar (Mock/Real)
        notification = NotificationFactory.create()
        # Dependency Injection: inyectamos la dependencia en el servicio
        service = CheckoutService(notification)
        return JsonResponse(service.procesar_compra(request))

# store/services.py (CheckoutService)
# ...
    def procesar_compra(self, request):
        # ... captura de datos ...
        
        # Builder: Construcción segura y fluida del pedido
        pedido = (
            PedidoBuilder()
            .set_cliente(cliente)
            .set_direccion(direccion)
            .set_total(total)
            .build() # <-- Las validaciones ocurren aquí
        )
        pedido.save()
        
        self.notification_service.enviar_confirmacion(cliente)
        return {"mensaje": "Compra realizada correctamente"}
```
