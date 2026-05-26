# Requirements Document

## Introduction

PAZGO es una plataforma web B2B para PYMES que integra catálogo de productos de seguridad electrónica (Hikvision, ZKTeco), redes (cableado Cat6) y servicios eléctricos, con un cotizador inteligente de tres caminos. Los requerimientos se derivan del diseño técnico aprobado.

---

## Requirements

### 1. Catálogo de Productos

#### 1.1 Navegación por Vertical y Marca

**Como** visitante del sitio,
**quiero** explorar productos organizados por vertical tecnológica (Seguridad, Redes, Eléctrico) y por marca (Hikvision, ZKTeco),
**para** encontrar rápidamente el hardware que necesito para mi empresa.

**Criterios de Aceptación**:
- El sistema DEBE mostrar tres verticales en la navegación principal: Seguridad Electrónica, Redes y Conectividad, Servicios Eléctricos
- El sistema DEBE mostrar la tienda de Hikvision exclusivamente bajo la vertical de Seguridad Electrónica
- El sistema DEBE mostrar la tienda de ZKTeco exclusivamente bajo la vertical de Seguridad Electrónica
- El sistema DEBE mostrar productos paginados con máximo 24 ítems por página
- El sistema DEBE permitir filtrar productos por categoría dentro de cada marca
- El sistema DEBE mostrar precio unitario sin IVA y precio con IVA (19%) para cada producto
- El sistema DEBE mostrar disponibilidad de stock (disponible / agotado) en cada producto

#### 1.2 Búsqueda de Productos

**Como** visitante,
**quiero** buscar productos por nombre, SKU o descripción,
**para** encontrar un producto específico sin navegar por categorías.

**Criterios de Aceptación**:
- El sistema DEBE retornar resultados en menos de 500ms para búsquedas de texto
- El sistema DEBE buscar en nombre, SKU, descripción corta y tags del producto
- El sistema DEBE mostrar al menos el thumbnail, nombre, SKU y precio en los resultados
- El sistema DEBE mostrar "Sin resultados" con sugerencias cuando no haya coincidencias

#### 1.3 Detalle de Producto

**Como** visitante,
**quiero** ver la ficha técnica completa de un producto,
**para** evaluar si cumple mis requerimientos técnicos antes de cotizar.

**Criterios de Aceptación**:
- El sistema DEBE mostrar galería de imágenes, descripción completa y especificaciones técnicas
- El sistema DEBE mostrar el SKU del fabricante
- El sistema DEBE mostrar el precio base sin IVA y el total con IVA
- El sistema DEBE incluir un botón "Agregar al Cotizador" en la ficha de producto


---

### 2. Cotizador Inteligente

#### 2.1 Selección de Vertical y Tipo de Servicio

**Como** cliente PYME,
**quiero** iniciar una cotización seleccionando mi vertical de interés y el tipo de servicio que necesito,
**para** obtener una cotización precisa sin tener que contactar a un vendedor.

**Criterios de Aceptación**:
- El sistema DEBE presentar las tres verticales como punto de entrada del cotizador
- El sistema DEBE ofrecer tres opciones de tipo de servicio: Solo Producto (A), Solo Mano de Obra (B), Solución Integral (C)
- El sistema DEBE mostrar una descripción clara de cada opción antes de que el usuario seleccione
- El sistema DEBE permitir navegar hacia atrás entre pasos sin perder los datos ingresados

#### 2.2 Opción A – Solo Producto

**Como** cliente,
**quiero** seleccionar productos del catálogo y obtener una cotización de venta directa,
**para** comprar hardware sin servicio de instalación.

**Criterios de Aceptación**:
- El sistema DEBE permitir agregar múltiples productos con cantidades al cotizador
- El sistema DEBE calcular subtotal, IVA (19%) y total en tiempo real al modificar cantidades
- El sistema DEBE mostrar el desglose línea por línea de cada producto
- El sistema DEBE validar que la cantidad de cada ítem sea mayor a 0
- El sistema NO DEBE aplicar descuento por paquete en esta opción

#### 2.3 Opción B – Solo Mano de Obra

**Como** cliente,
**quiero** cotizar únicamente el servicio de instalación o trabajo técnico,
**para** contratar mano de obra cuando ya tengo los materiales.

**Criterios de Aceptación**:
- El sistema DEBE solicitar los datos técnicos específicos según la vertical seleccionada
- Para vertical **Redes**: el sistema DEBE solicitar número de puntos de red (mínimo 1) y metros estimados de cable Cat6
- Para vertical **Eléctrico**: el sistema DEBE solicitar tipo de servicio (cambio de contador / renovación de cableado / ambos) y los parámetros correspondientes
- Para vertical **Seguridad**: el sistema DEBE solicitar número de cámaras y/o puntos de acceso a instalar
- El sistema DEBE mostrar desglose separado de: mano de obra, materiales estimados y trámites (cuando aplique)
- El sistema DEBE estimar automáticamente los metros de cable si el usuario no los provee, usando la fórmula de estimación por tipo de edificio

#### 2.4 Opción C – Solución Integral

**Como** cliente,
**quiero** cotizar productos más instalación en un solo paquete,
**para** obtener una solución llave en mano con descuento por volumen.

**Criterios de Aceptación**:
- El sistema DEBE combinar la selección de productos (Opción A) con los datos técnicos (Opción B)
- El sistema DEBE aplicar automáticamente un descuento por paquete según el monto total:
  - Total < $1.000.000 COP: 5% de descuento
  - Total entre $1.000.000 y $5.000.000 COP: 10% de descuento
  - Total > $5.000.000 COP: 15% de descuento
- El sistema DEBE mostrar el descuento aplicado como línea separada en el resumen
- El sistema DEBE calcular el IVA sobre la base imponible después del descuento

#### 2.5 Resumen y Generación de Cotización

**Como** cliente,
**quiero** revisar el resumen de mi cotización y solicitar el documento formal,
**para** presentarlo internamente o proceder con la compra.

**Criterios de Aceptación**:
- El sistema DEBE mostrar resumen con: líneas de producto, líneas de mano de obra, descuento, base imponible, IVA y total
- El sistema DEBE solicitar datos de contacto: nombre, empresa, email y teléfono antes de guardar
- El sistema DEBE generar un número de cotización único con formato `PAZ-{AÑO}-{SECUENCIA}`
- El sistema DEBE generar un PDF de la cotización con todos los detalles
- El sistema DEBE enviar el PDF al email del cliente automáticamente
- La cotización DEBE tener validez de 30 días calendario desde su creación
- El sistema DEBE permitir descargar el PDF directamente desde la plataforma


---

### 3. Gestión de Usuarios y Autenticación

#### 3.1 Registro e Inicio de Sesión

**Como** cliente recurrente,
**quiero** crear una cuenta en la plataforma,
**para** guardar mis cotizaciones y acceder a mi historial.

**Criterios de Aceptación**:
- El sistema DEBE permitir registro con email, contraseña y datos de empresa
- El sistema DEBE validar que el email no esté registrado previamente
- El sistema DEBE hashear contraseñas con bcrypt (cost factor mínimo 12)
- El sistema DEBE emitir un access token JWT (15 min) y refresh token (7 días) al autenticar
- El sistema DEBE almacenar el refresh token en cookie httpOnly
- El sistema DEBE permitir cotizar sin cuenta (modo anónimo con sessionId)

#### 3.2 Roles y Permisos

**Como** administrador,
**quiero** gestionar el catálogo y las tarifas de mano de obra,
**para** mantener los precios actualizados.

**Criterios de Aceptación**:
- El sistema DEBE implementar tres roles: `customer`, `sales_agent`, `admin`
- Solo usuarios con rol `admin` DEBEN poder crear, editar y desactivar productos
- Solo usuarios con rol `admin` DEBEN poder modificar tarifas de mano de obra
- Solo usuarios con rol `admin` o `sales_agent` DEBEN poder ver el costo de adquisición de productos
- Los usuarios con rol `customer` SOLO DEBEN ver precios de venta al público

---

### 4. Administración del Catálogo

#### 4.1 Gestión de Productos

**Como** administrador,
**quiero** agregar y actualizar productos en el catálogo,
**para** mantener el inventario actualizado con los modelos vigentes de Hikvision y ZKTeco.

**Criterios de Aceptación**:
- El sistema DEBE permitir crear productos con: SKU único, nombre, descripción, precio, categoría, marca, vertical, imágenes y especificaciones técnicas
- El sistema DEBE validar que el SKU sea único en todo el catálogo
- El sistema DEBE permitir activar/desactivar productos sin eliminarlos
- El sistema DEBE permitir subir hasta 10 imágenes por producto
- El sistema DEBE invalidar el caché de catálogo al actualizar un producto

#### 4.2 Gestión de Tarifas de Mano de Obra

**Como** administrador,
**quiero** configurar las tarifas de mano de obra por tipo de servicio,
**para** que el cotizador calcule precios actualizados.

**Criterios de Aceptación**:
- El sistema DEBE permitir configurar tarifas por: vertical, tipo de servicio, unidad (por punto, por metro, por unidad, fijo)
- Cada tarifa DEBE tener desglose separado de: costo de mano de obra, estimado de materiales y costo de trámite
- El sistema DEBE soportar fechas de vigencia (effectiveFrom / effectiveTo) para las tarifas
- El sistema DEBE usar siempre la tarifa activa más reciente al calcular cotizaciones

---

### 5. Rendimiento y Disponibilidad

#### 5.1 Tiempos de Respuesta

**Como** usuario de la plataforma,
**quiero** que las páginas y cálculos respondan rápidamente,
**para** tener una experiencia fluida.

**Criterios de Aceptación**:
- El catálogo de productos DEBE cargar en menos de 1 segundo (con caché activo)
- El cálculo de cotización DEBE completarse en menos de 200ms
- La generación de PDF DEBE completarse en menos de 10 segundos (proceso asíncrono)
- El sistema DEBE implementar caché Redis para el catálogo con TTL de 5 minutos

#### 5.2 Seguridad de la API

**Como** operador de la plataforma,
**quiero** que la API esté protegida contra abuso,
**para** garantizar disponibilidad y seguridad de los datos.

**Criterios de Aceptación**:
- El sistema DEBE aplicar rate limiting de 100 req/min por IP en endpoints públicos
- El sistema DEBE aplicar rate limiting de 20 req/min por IP en el endpoint de cálculo de cotización
- El sistema DEBE validar y sanitizar todos los inputs con esquemas Zod
- El sistema DEBE configurar CORS con lista blanca de dominios (sin wildcard en producción)
- El sistema NO DEBE exponer información de stack traces en respuestas de error en producción


---

## Glossary

| Término | Definición |
|---------|-----------|
| **PYME** | Pequeña y Mediana Empresa — segmento objetivo de clientes de PAZGO |
| **Vertical** | Área tecnológica de negocio: Seguridad Electrónica, Redes y Conectividad, o Servicios Eléctricos |
| **Cotizador Inteligente** | Herramienta interactiva que guía al usuario por tres caminos (A, B, C) para generar una cotización personalizada |
| **Opción A** | Modalidad de cotización de solo producto (venta directa de hardware) |
| **Opción B** | Modalidad de cotización de solo mano de obra (servicio técnico sin materiales) |
| **Opción C** | Modalidad de cotización integral: producto + instalación con descuento por paquete |
| **Solución Integral** | Sinónimo de Opción C — incluye hardware y servicio de instalación |
| **Tarifa de Mano de Obra** | Precio unitario del servicio técnico por punto, metro o unidad, con desglose de labor, materiales y trámite |
| **Punto de Red** | Toma de red (jack RJ45) instalada en un inmueble, unidad base para cotización de cableado Cat6 |
| **SKU** | Stock Keeping Unit — código único de identificación de producto en el catálogo |
| **IVA** | Impuesto al Valor Agregado — 19% aplicable en Colombia sobre la base imponible |
| **Base Imponible** | Monto sobre el cual se calcula el IVA: subtotal de productos + subtotal de mano de obra - descuento |
| **Hikvision** | Marca de cámaras CCTV y sistemas de videovigilancia disponible en el catálogo PAZGO |
| **ZKTeco (ZTK)** | Marca de lectoras biométricas y controladoras de control de acceso disponible en el catálogo PAZGO |
| **Cat6** | Categoría 6 de cableado estructurado de red, estándar para instalaciones de hasta 1 Gbps |
| **NVR** | Network Video Recorder — grabador de video en red para sistemas IP de CCTV |
| **DVR** | Digital Video Recorder — grabador de video digital para sistemas analógicos de CCTV |
| **JWT** | JSON Web Token — estándar de autenticación sin estado usado para access y refresh tokens |
| **RBAC** | Role-Based Access Control — control de acceso basado en roles (customer, sales_agent, admin) |
| **TTL** | Time To Live — tiempo de vida de un registro en caché antes de ser invalidado |
