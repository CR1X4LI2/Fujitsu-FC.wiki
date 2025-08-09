Welcome to the Fujitsu-FC wiki!
# RoadRunner 

**Resumen ejecutivo**

RoadRunner es una plataforma híbrida (app móvil iOS/Android + web) de delivery de comida que busca optimizar tiempos y reducir costos mediante la agrupación inteligente de pedidos, entregas rápidas y rutado asistido por inteligencia artificial. También incluye filtros nutricionales avanzados, opciones de sostenibilidad y un sistema de recompensas para fidelizar clientes.

---

## 1. Visión y objetivo

**Visión:** Ser la aplicación de delivery más rápida y sustentable, con una experiencia de usuario superior.

**Objetivo:** Reducir el tiempo promedio de entrega y el costo por pedido mediante optimización logística y tecnología innovadora.

---

## 2. Alcance del proyecto

Incluye:

* App móvil para usuarios y repartidores.
* Plataforma web para restaurantes y administradores.
* Integración con pasarelas de pago y mapas.
* Sistema de asignación inteligente de pedidos.
* Seguimiento en tiempo real y comunicación en la app.

No incluye (fase inicial):

* Entregas con drones o robots.
* Integración con grandes cadenas internacionales.

---

## 3. Funcionalidades mínimas (MVP)

**Usuarios:**

* Registro e inicio de sesión.
* Búsqueda de restaurantes y platos.
* Creación de pedidos y pago.
* Seguimiento del pedido en tiempo real.
* Calificación del servicio.

**Restaurantes:**

* Recepción y aceptación de pedidos.
* Gestión de estado del pedido.

**Repartidores:**

* Recepción de pedidos.
* Rutas y navegación.
* Historial de entregas.

---

## 4. Historias de usuario

* Como usuario, quiero registrarme para hacer pedidos.
* Como usuario, quiero buscar restaurantes cercanos para elegir comida.
* Como usuario, quiero pagar mi pedido con tarjeta.
* Como repartidor, quiero aceptar pedidos cercanos.
* Como restaurante, quiero recibir y aceptar pedidos.

---

## 5. Actores

* Usuario final.
* Restaurante.
* Repartidor.
* Administrador.
* Pasarela de pago.
* Servicio de mapas.

---

## 6. Requisitos

**Funcionales:**

* Registro y gestión de cuentas.
* Búsqueda avanzada con filtros.
* Creación y gestión de pedidos.
* Seguimiento en tiempo real.
* Gestión de pedidos para restaurantes.

**No funcionales:**

* Soporte para miles de usuarios concurrentes.
* Alta disponibilidad.
* Cumplimiento de estándares de seguridad.

---

## 7. Arquitectura general

* Aplicación móvil y web para los diferentes usuarios.
* Backend central con conexión a bases de datos.
* Servicios externos para pagos y mapas.
* Sistema de notificaciones y mensajería.

---

## 8. Base de datos (conceptual)

Tablas principales:

* Usuarios.
* Restaurantes.
* Platos.
* Pedidos.
* Items de pedidos.
* Pagos.
* Repartidores.

---

## 9. Flujos clave

**Flujo de pedido:**

1. El usuario selecciona restaurante y platos.
2. Confirma y paga el pedido.
3. El restaurante recibe y acepta el pedido.
4. El sistema asigna un repartidor.
5. El repartidor recoge y entrega el pedido.

---

## 10. Diseño visual

* Pantalla inicial con buscador y promociones.
* Lista de restaurantes con información clave.
* Detalle del menú y opciones de personalización.
* Pantalla de seguimiento en mapa.
* Panel de gestión para restaurantes.

---

## 11. Innovación

* Entregas rápidas garantizadas en menos de 20 minutos para platos seleccionados.
* Inteligencia artificial para agrupar pedidos por zonas.
* Filtros nutricionales avanzados.
* Uso de envases retornables.
* Sistema de puntos y niveles para usuarios frecuentes.

---

## 12. Roadmap inicial 

1. Definición y diseño.
2. Desarrollo del núcleo de la aplicación.
3. Creación de interfaces para usuarios, restaurantes y repartidores.
4. Integración de pagos y mapas.
5. Pruebas piloto.
6. Lanzamiento público.
