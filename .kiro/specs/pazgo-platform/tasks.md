# Implementation Plan: PAZGO Platform

## Overview

Este plan cubre la implementación completa de la plataforma PAZGO en 8 fases: infraestructura base, autenticación, catálogo de productos, motor del cotizador inteligente, frontend del cotizador, panel de administración, páginas públicas y calidad/notificaciones.

## Tasks

- [ ] 1. Inicializar monorepo con estructura de carpetas (apps/web, apps/api, packages/shared)
  - Configurar workspace con npm/pnpm workspaces
  - Configurar TypeScript base con paths compartidos
  - Configurar ESLint y Prettier con reglas comunes
  - **Archivos**: `package.json`, `tsconfig.base.json`, `.eslintrc.js`

- [ ] 2. Configurar base de datos PostgreSQL con Prisma
  - Instalar y configurar Prisma ORM en apps/api
  - Crear schema inicial con modelos: Vertical, Brand, ProductCategory, Product
  - Crear migraciones iniciales
  - Configurar conexión con pool de conexiones
  - **Archivos**: `apps/api/prisma/schema.prisma`, `apps/api/prisma/migrations/`

- [ ] 3. Configurar Redis para caché y sesiones
  - Instalar ioredis en apps/api
  - Crear módulo de caché con helpers get/set/invalidate
  - Configurar TTL por defecto de 5 minutos para catálogo
  - **Archivos**: `apps/api/src/lib/cache.ts`

- [ ] 4. Configurar servidor Fastify con estructura de plugins
  - Instalar Fastify con plugins: cors, helmet, rate-limit, jwt
  - Configurar estructura de rutas por dominio (catalog, quote, auth, admin)
  - Configurar manejo global de errores con formato estándar
  - Configurar variables de entorno con validación Zod
  - **Archivos**: `apps/api/src/server.ts`, `apps/api/src/plugins/`, `apps/api/src/routes/`

- [ ] 5. Configurar proyecto Next.js con Tailwind CSS
  - Inicializar Next.js 14 con App Router y TypeScript
  - Configurar Tailwind CSS con design tokens de PAZGO (colores, tipografía)
  - Configurar Zustand para estado global del cotizador
  - Configurar cliente HTTP (axios/fetch) con interceptores de auth
  - **Archivos**: `apps/web/`, `apps/web/tailwind.config.ts`, `apps/web/src/store/`


---

## Fase 2: Autenticación y Usuarios

- [ ] 6. Implementar modelos de usuario y roles en Prisma
  - Agregar modelos User, Role, RefreshToken al schema
  - Crear migración para tablas de autenticación
  - **Archivos**: `apps/api/prisma/schema.prisma`

- [ ] 7. Implementar AuthService con JWT
  - Implementar register(), login(), refreshToken(), logout(), validateToken()
  - Hashear contraseñas con bcrypt (cost factor 12)
  - Emitir access token (15 min) y refresh token (7 días)
  - Almacenar refresh tokens en base de datos para revocación
  - **Archivos**: `apps/api/src/services/auth.service.ts`

- [ ] 8. Crear rutas de autenticación
  - POST /auth/register, POST /auth/login, POST /auth/refresh, POST /auth/logout
  - Validar inputs con esquemas Zod
  - Configurar cookie httpOnly para refresh token
  - **Archivos**: `apps/api/src/routes/auth.routes.ts`

- [ ] 9. Implementar middleware de autorización RBAC
  - Crear decorador/hook de Fastify para verificar roles
  - Implementar guards para rutas de admin y sales_agent
  - **Archivos**: `apps/api/src/middleware/auth.middleware.ts`

- [ ] 10. Crear páginas de autenticación en el frontend
  - Página de registro con formulario validado
  - Página de login con manejo de errores
  - Componente de perfil de usuario en header
  - **Archivos**: `apps/web/src/app/(auth)/login/`, `apps/web/src/app/(auth)/register/`

---

## Fase 3: Catálogo de Productos

- [ ] 11. Completar schema de Prisma para catálogo
  - Agregar modelos: LaborRate, TechnicalSpecsTemplate, DiscountRule
  - Crear migraciones
  - **Archivos**: `apps/api/prisma/schema.prisma`

- [ ] 12. Implementar CatalogService
  - Implementar getProducts() con filtros y paginación
  - Implementar getProductById(), getProductsByBrand(), getProductsByVertical()
  - Implementar searchProducts() con búsqueda full-text
  - Integrar caché Redis con invalidación por producto
  - **Archivos**: `apps/api/src/services/catalog.service.ts`

- [ ] 13. Crear rutas del catálogo
  - GET /catalog/products (con query params: vertical, brand, category, search, page, pageSize)
  - GET /catalog/products/:id
  - GET /catalog/brands
  - GET /catalog/verticals
  - **Archivos**: `apps/api/src/routes/catalog.routes.ts`

- [ ] 14. Crear seed de datos iniciales
  - Seed de verticales (Seguridad, Redes, Eléctrico)
  - Seed de marcas (Hikvision, ZKTeco)
  - Seed de categorías de productos
  - Seed de productos de ejemplo (5-10 por marca)
  - Seed de tarifas de mano de obra iniciales
  - **Archivos**: `apps/api/prisma/seed.ts`

- [ ] 15. Implementar páginas del catálogo en el frontend
  - Página de tienda por marca con grid de productos y filtros
  - Componente ProductCard con imagen, nombre, SKU y precio
  - Página de detalle de producto con galería y especificaciones
  - Botón "Agregar al Cotizador" con feedback visual
  - **Archivos**: `apps/web/src/app/(shop)/tienda/`, `apps/web/src/components/catalog/`


---

## Fase 4: Motor del Cotizador

- [ ] 16. Implementar lógica de validación de cotización
  - Implementar validateQuoteRequest() con reglas por vertical y tipo
  - Cubrir casos: items vacíos, specs faltantes, campos requeridos por vertical
  - **Archivos**: `apps/api/src/services/quoter/validator.ts`

- [ ] 17. Implementar calculateLaborLines()
  - Lógica para vertical Redes: costo por punto + costo por metro
  - Lógica para vertical Eléctrico: cambio de contador, renovación de cableado, ambos
  - Lógica para vertical Seguridad: instalación de cámaras y puntos de acceso
  - Implementar estimateCableMeters() con fórmula por tipo de edificio
  - **Archivos**: `apps/api/src/services/quoter/labor-calculator.ts`

- [ ] 18. Implementar calculateQuote() principal
  - Orquestar cálculo de líneas de producto (Opciones A y C)
  - Orquestar cálculo de líneas de mano de obra (Opciones B y C)
  - Implementar calculatePackageDiscount() con escala de descuentos
  - Calcular IVA sobre base imponible post-descuento
  - Verificar invariantes: total = taxableBase * 1.19
  - **Archivos**: `apps/api/src/services/quoter/quote-calculator.ts`

- [ ] 19. Escribir tests de propiedad para el motor de cotización (PBT)
  - Propiedad: total siempre positivo para cualquier cotización válida
  - Propiedad: descuento nunca excede 15% del subtotal
  - Propiedad: total = taxableBase * (1 + TAX_RATE) siempre
  - Propiedad: descuento > 0 implica type = 'full_solution'
  - Usar fast-check para generación de datos arbitrarios
  - **Archivos**: `apps/api/src/services/quoter/__tests__/quote-calculator.property.test.ts`

- [ ] 20. Implementar QuoterService completo
  - Implementar calculateQuote(), saveQuote(), getQuoteById()
  - Implementar generateQuoteNumber() con formato PAZ-{AÑO}-{SEQ}
  - Implementar lógica de expiración (validUntil = createdAt + 30 días)
  - **Archivos**: `apps/api/src/services/quoter.service.ts`

- [ ] 21. Crear rutas del cotizador
  - POST /quote/calculate (cálculo en tiempo real, sin persistir)
  - POST /quote/save (persiste cotización con datos de contacto)
  - GET /quote/:id (recuperar cotización guardada)
  - GET /quote/:id/pdf (descargar PDF)
  - Aplicar rate limiting específico: 20 req/min en /quote/calculate
  - **Archivos**: `apps/api/src/routes/quote.routes.ts`

- [ ] 22. Implementar generación de PDF con Puppeteer
  - Crear template HTML para cotización formal con logo PAZGO
  - Implementar generateQuotePDF() que renderiza el template
  - Subir PDF generado a S3 y guardar URL en la cotización
  - Implementar job asíncrono con BullMQ para generación en background
  - **Archivos**: `apps/api/src/services/pdf.service.ts`, `apps/api/src/jobs/pdf-generation.job.ts`

---

## Fase 5: Frontend del Cotizador

- [ ] 23. Implementar store Zustand del cotizador
  - Estado: vertical seleccionada, tipo de servicio, items, technicalSpecs, resultado
  - Acciones: setVertical, setQuoteType, addItem, removeItem, updateQuantity, setSpecs, reset
  - Persistencia en sessionStorage para no perder datos al navegar
  - **Archivos**: `apps/web/src/store/quoter.store.ts`

- [ ] 24. Crear componente de flujo del cotizador (stepper)
  - Paso 1: Selección de vertical (3 tarjetas visuales)
  - Paso 2: Selección de tipo A/B/C con descripción de cada opción
  - Paso 3: Formulario de datos técnicos (dinámico según vertical)
  - Paso 4: Resumen de cotización con desglose
  - Paso 5: Formulario de contacto y confirmación
  - Navegación hacia atrás sin perder datos
  - **Archivos**: `apps/web/src/app/(quoter)/cotizador/`, `apps/web/src/components/quoter/`

- [ ] 25. Implementar formularios de datos técnicos por vertical
  - Formulario de Redes: puntos de red, metros de cable, tipo de edificio, pisos
  - Formulario de Eléctrico: tipo de servicio, amperaje, m², circuitos
  - Formulario de Seguridad: número de cámaras, puntos de acceso, tipo de edificio
  - Validación en tiempo real con react-hook-form + Zod
  - **Archivos**: `apps/web/src/components/quoter/forms/`

- [ ] 26. Implementar visualización del resumen de cotización
  - Tabla de líneas de producto con cantidades editables
  - Tabla de líneas de mano de obra con desglose (labor / materiales / trámite)
  - Sección de descuento con porcentaje y monto
  - Totales: subtotal, descuento, base imponible, IVA, total
  - Cálculo en tiempo real al modificar cantidades
  - **Archivos**: `apps/web/src/components/quoter/QuoteSummary.tsx`


---

## Fase 6: Panel de Administración

- [ ] 27. Implementar rutas de administración de productos
  - POST /admin/products (crear producto)
  - PUT /admin/products/:id (actualizar producto)
  - PATCH /admin/products/:id/status (activar/desactivar)
  - DELETE /admin/products/:id/images/:imageId (eliminar imagen)
  - Proteger con guard de rol `admin`
  - **Archivos**: `apps/api/src/routes/admin/products.routes.ts`

- [ ] 28. Implementar rutas de administración de tarifas
  - GET /admin/labor-rates (listar tarifas con filtros)
  - POST /admin/labor-rates (crear tarifa)
  - PUT /admin/labor-rates/:id (actualizar tarifa)
  - PATCH /admin/labor-rates/:id/deactivate (desactivar tarifa)
  - **Archivos**: `apps/api/src/routes/admin/labor-rates.routes.ts`

- [ ] 29. Crear panel de administración en el frontend
  - Dashboard con métricas: cotizaciones del día, productos activos, tarifas vigentes
  - CRUD de productos con subida de imágenes a S3
  - CRUD de tarifas de mano de obra con desglose por componente
  - Lista de cotizaciones con filtros por estado y fecha
  - **Archivos**: `apps/web/src/app/(admin)/admin/`

---

## Fase 7: Páginas Públicas y UX

- [ ] 30. Implementar página de inicio (Home)
  - Hero section con propuesta de valor de PAZGO
  - Sección de tres verticales con acceso directo a tienda y cotizador
  - Sección de marcas destacadas (Hikvision, ZKTeco)
  - CTA principal hacia el cotizador inteligente
  - **Archivos**: `apps/web/src/app/page.tsx`

- [ ] 31. Implementar página de Servicios de Ingeniería
  - Descripción de servicios de redes (cableado Cat6)
  - Descripción de servicios eléctricos con tabla de precios orientativos
  - Descripción de instalación de seguridad electrónica
  - CTA hacia el cotizador por cada servicio
  - **Archivos**: `apps/web/src/app/(public)/servicios/`

- [ ] 32. Implementar historial de cotizaciones del usuario
  - Lista de cotizaciones del usuario autenticado con estado y fecha
  - Acceso a detalle y descarga de PDF de cada cotización
  - Indicador visual de cotizaciones próximas a vencer (< 5 días)
  - **Archivos**: `apps/web/src/app/(dashboard)/mis-cotizaciones/`

---

## Fase 8: Notificaciones y Calidad

- [ ] 33. Implementar servicio de email transaccional
  - Email de confirmación de cotización con PDF adjunto (usando Resend)
  - Email de recordatorio cuando la cotización está próxima a vencer (25 días)
  - Template HTML responsive con branding PAZGO
  - **Archivos**: `apps/api/src/services/email.service.ts`, `apps/api/src/jobs/quote-reminder.job.ts`

- [ ] 34. Implementar tests de integración del cotizador
  - Test: flujo completo Opción A (producto → cotización → PDF)
  - Test: flujo completo Opción B (specs técnicas → cotización → email)
  - Test: flujo completo Opción C (producto + specs → descuento → cotización)
  - Test: cotización anónima vs cotización autenticada
  - **Archivos**: `apps/api/src/routes/__tests__/quote.integration.test.ts`

- [ ] 35. Configurar pipeline CI/CD y variables de entorno de producción
  - Configurar GitHub Actions con jobs: lint, test, build, deploy
  - Documentar variables de entorno requeridas en `.env.example`
  - Configurar health check endpoint GET /health
  - **Archivos**: `.github/workflows/ci.yml`, `apps/api/.env.example`, `apps/web/.env.example`

---

## Task Dependency Graph

```json
{
  "waves": [
    {
      "wave": 1,
      "tasks": ["1", "2", "3", "4", "5"],
      "description": "Infraestructura base del proyecto"
    },
    {
      "wave": 2,
      "tasks": ["6", "7", "8", "9", "10"],
      "description": "Autenticación y usuarios",
      "dependsOn": ["1", "2", "4", "5"]
    },
    {
      "wave": 3,
      "tasks": ["11", "12", "13", "14", "15"],
      "description": "Catálogo de productos",
      "dependsOn": ["2", "3", "4", "5", "9"]
    },
    {
      "wave": 4,
      "tasks": ["16", "17", "18", "19", "20", "21", "22"],
      "description": "Motor del cotizador (backend)",
      "dependsOn": ["11", "12", "13"]
    },
    {
      "wave": 5,
      "tasks": ["23", "24", "25", "26"],
      "description": "Frontend del cotizador",
      "dependsOn": ["20", "21", "15"]
    },
    {
      "wave": 6,
      "tasks": ["27", "28", "29"],
      "description": "Panel de administración",
      "dependsOn": ["9", "12", "20"]
    },
    {
      "wave": 7,
      "tasks": ["30", "31", "32"],
      "description": "Páginas públicas y dashboard de usuario",
      "dependsOn": ["15", "24", "26"]
    },
    {
      "wave": 8,
      "tasks": ["33", "34", "35"],
      "description": "Notificaciones, tests de integración y CI/CD",
      "dependsOn": ["20", "21", "22"]
    }
  ]
}
```

## Notes

- Las tareas de la Fase 1 son prerequisito bloqueante para todas las demás fases.
- La tarea 19 (PBT) debe ejecutarse antes de integrar el motor de cotización en las rutas (tarea 21).
- Las tareas de frontend (23-26) pueden desarrollarse en paralelo con las rutas de API (21-22) una vez que los contratos de tipos estén definidos en `packages/shared`.
- Los valores de tarifas de mano de obra en el seed (tarea 14) son orientativos y deben ser revisados por el equipo comercial antes del lanzamiento.
- La generación de PDF (tarea 22) es asíncrona; el usuario recibe la cotización guardada inmediatamente y el PDF llega por email cuando el job termina.
