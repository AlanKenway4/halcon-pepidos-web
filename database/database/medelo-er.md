Modelo Entidad-Relación (ER) – Sistema Halcón
Entidades Principales
1. Usuario

id_usuario (PK)

nombre

correo

contraseña

id_rol (FK)

2. Rol

id_rol (PK)

nombre_rol (Administrador, Ventas, Compras, Almacén, Ruta)

3. Cliente

id_cliente (PK)

nombre_razon_social

datos_fiscales

4. Pedido (Entidad Principal)

id_pedido (PK)

numero_factura

numero_cliente

fecha_hora

direccion_entrega

estado

notas

eliminado_logico

5. Evidencia

id_evidencia (PK)

tipo_foto (Carga / Entrega)

url_imagen

fecha_subida

id_pedido (FK)

Relaciones

Un Rol tiene muchos Usuarios (1:N)

Un Cliente puede tener muchos Pedidos (1:N)

Un Pedido puede tener múltiples Evidencias (1:N)