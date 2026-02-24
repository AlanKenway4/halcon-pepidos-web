1. Tipo de Arquitectura

La aplicación utilizará una arquitectura web de tres capas (3-Tier Architecture), la cual es adecuada para aplicaciones web empresariales.

Las capas son:

Capa de Presentación (Frontend)

Capa de Lógica de Negocio (Backend)

Capa de Datos (Base de Datos)

2. Capa de Presentación (Frontend)

Esta capa corresponde a la interfaz web que será utilizada por:

Clientes (consulta de pedidos)

Empleados (panel administrativo)

Funciones principales:

Consulta del estado del pedido

Visualización de evidencias fotográficas

Gestión de pedidos

Panel de administración

3. Capa de Lógica de Negocio (Backend)

Esta capa se encargará de:

Procesar los pedidos

Gestionar el ciclo de vida del pedido (Pedido, En proceso, En ruta, Entregado)

Controlar roles y permisos por departamento

Validar la información del sistema

4. Capa de Datos (Base de Datos)

La base de datos almacenará:

Usuarios y roles

Pedidos

Clientes

Evidencias fotográficas

Historial de estados de los pedidos

5. Justificación de la Arquitectura

Se selecciona la arquitectura de tres capas debido a que permite una mejor organización del sistema web, escalabilidad, mantenimiento y separación de responsabilidades entre la interfaz, la lógica del sistema y la base de datos.