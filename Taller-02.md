# 2.1 Matriz de decisión y selección
## Matriz de Decisión y Selección

Para determinar qué funcionalidad del monolito Django será candidata a ser
extraída como microservicio, se analizaron diferentes módulos del sistema
considerando tres criterios: frecuencia de cambio, consumo de recursos y
acoplamiento con el resto de la aplicación.

| Módulo / Funcionalidad | Frecuencia de Cambio | Consumo de Recursos | Acoplamiento | Decisión |
|---|---|---|---|---|
| Autenticación | Baja | Bajo | Alto | Mantener en Django |
| Catálogo de productos | Baja | Bajo | Alto | Mantener en Django |
| Checkout / Pedidos | Media | Medio/Alto | Medio | Extraer a Flask |

### Módulo seleccionado: Checkout / Pedidos

Se seleccionó el módulo de Checkout / Pedidos como candidato para la
extracción debido a que concentra una parte importante de la lógica de
negocio del sistema. Este proceso involucra diferentes operaciones
relacionadas con la gestión de pedidos y puede requerir varias operaciones
sobre los datos.

Su frecuencia de cambio es considerada media, debido a que las reglas
relacionadas con el proceso de compra pueden evolucionar. El consumo de
recursos se considera medio/alto, debido a que el proceso puede involucrar
múltiples validaciones y operaciones relacionadas con el pedido.

Finalmente, presenta un acoplamiento medio, lo que permite aislar
progresivamente esta funcionalidad del monolito Django.

Por estas razones, se propone extraer el módulo de Checkout / Pedidos a
un microservicio independiente desarrollado en Flask, manteniendo el
resto de las funcionalidades en Django. Esta separación permitirá aplicar
el Strangler Pattern, donde las funcionalidades existentes continúan
siendo atendidas por el monolito mientras la funcionalidad seleccionada es
migrada progresivamente al nuevo microservicio.

## Solución Arquitectónica

Para aplicar el patrón Strangler, se utilizará Nginx como punto de entrada
para distribuir las peticiones entre el monolito Django y el nuevo
microservicio desarrollado en Flask.

Las funcionalidades existentes continuarán siendo atendidas por Django,
mientras que la funcionalidad de Checkout / Pedidos será dirigida al
microservicio Flask mediante una nueva ruta `/api/v2/checkout/`.

### Configuración de Nginx

```nginx
# nginx.conf

server {
    listen 80;

    # Monolito Django
    location / {
        proxy_pass http://django_web:8000;
    }

    # Microservicio Checkout - Flask
    location /api/v2/checkout/ {
        proxy_pass http://flask_checkout:5000;
    }
}