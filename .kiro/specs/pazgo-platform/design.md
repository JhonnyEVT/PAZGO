# Design Document: PAZGO Platform

## Overview

PAZGO es una plataforma web B2B orientada a PYMES que integra un catálogo de productos de seguridad electrónica, redes y servicios eléctricos con un cotizador inteligente de tres caminos (solo producto, solo mano de obra, solución integral). La plataforma permite a los clientes explorar el portafolio por marca/vertical, configurar sus necesidades técnicas y obtener una cotización detallada en tiempo real.

El diferenciador central es el **Cotizador Inteligente**, que guía al usuario a través de un flujo estructurado para determinar si necesita hardware, instalación o ambos, calculando automáticamente costos según metraje, cantidad de puntos de red o unidades de equipo, y aplicando descuentos por paquete en la opción integral.

La arquitectura sigue un modelo de aplicación web moderna con frontend React/TypeScript, backend API REST en Node.js/TypeScript, y base de datos PostgreSQL, desplegable en infraestructura cloud (AWS o equivalente).

---

## Architecture

```mermaid
graph TD
    subgraph Cliente
        A[Navegador Web - React/TypeScript]
    end

    subgraph CDN
        B[Assets Estáticos / Next.js SSR]
    end

    subgraph API Layer
        C[API Gateway / Load Balancer]
        D[Auth Service - JWT]
        E[Catalog Service]
        F[Quoter Service]
        G[Order Service]
        H[Notification Service]
    end

    subgraph Data Layer
        I[(PostgreSQL - Principal)]
        J[(Redis - Cache/Sesiones)]
        K[S3 - Imágenes/Documentos]
    end

    subgraph Externos
        L[Pasarela de Pago]
        M[Email/SMS Provider]
    end

    A --> B
    B --> C
    C --> D
    C --> E
    C --> F
    C --> G
    C --> H
    E --> I
    E --> J
    E --> K
    F --> I
    F --> J
    G --> I
    G --> L
    H --> M
```


---

## Árbol de Navegación del Sitio

```mermaid
graph TD
    HOME[🏠 Home]
    HOME --> TIENDA[🛒 Tienda por Marca]
    HOME --> SERVICIOS[🔧 Servicios de Ingeniería]
    HOME --> COTIZADOR[📋 Cotizador Inteligente]
    HOME --> NOSOTROS[ℹ️ Nosotros]
    HOME --> CONTACTO[📞 Contacto]

    TIENDA --> HIKVISION[📷 Hikvision - CCTV]
    TIENDA --> ZKTECO[🔑 ZKTeco - Control de Acceso]

    HIKVISION --> CAM_IP[Cámaras IP]
    HIKVISION --> CAM_DOMO[Cámaras Domo]
    HIKVISION --> CAM_BALA[Cámaras Bala]
    HIKVISION --> NVR[NVR / DVR]
    HIKVISION --> ACCESORIOS_HIK[Accesorios]

    ZKTECO --> LECTORAS[Lectoras Biométricas]
    ZKTECO --> CONTROLADORAS[Controladoras de Acceso]
    ZKTECO --> TORNIQUETES[Torniquetes]
    ZKTECO --> ACCESORIOS_ZTK[Accesorios]

    SERVICIOS --> REDES[🌐 Redes y Conectividad]
    SERVICIOS --> ELECTRICO[⚡ Servicios Eléctricos]
    SERVICIOS --> SEGURIDAD_SVC[🔒 Instalación de Seguridad]

    REDES --> CAT6[Cableado Cat6]
    ELECTRICO --> CONTADORES[Cambio de Contadores]
    ELECTRICO --> CABLEADO[Renovación de Cableado]

    COTIZADOR --> PASO1[Paso 1: Selección de Vertical]
    PASO1 --> PASO2[Paso 2: Tipo de Servicio A/B/C]
    PASO2 --> PASO3[Paso 3: Datos Técnicos]
    PASO3 --> PASO4[Paso 4: Resumen y Cotización]
    PASO4 --> PASO5[Paso 5: Contacto / Checkout]
```

---

## Flujo UX del Cotizador Inteligente

```mermaid
sequenceDiagram
    participant U as Usuario
    participant UI as Frontend
    participant QS as Quoter Service
    participant CS as Catalog Service
    participant DB as Base de Datos

    U->>UI: Accede al Cotizador
    UI->>U: Paso 1 - Selecciona Vertical (Seguridad / Redes / Eléctrico)

    U->>UI: Selecciona Vertical
    UI->>U: Paso 2 - Selecciona Tipo de Servicio

    alt Opción A - Solo Producto
        U->>UI: Selecciona productos del catálogo
        UI->>CS: GET /catalog/products?vertical=X
        CS->>DB: Query productos activos
        DB-->>CS: Lista de productos
        CS-->>UI: Productos con precios
        UI->>U: Muestra catálogo con precios unitarios
        U->>UI: Agrega productos al cotizador
        UI->>QS: POST /quote/calculate {items, type: "product_only"}
        QS-->>UI: Subtotal + IVA + Total
    end

    alt Opción B - Solo Mano de Obra
        U->>UI: Ingresa datos técnicos (puntos, metros, etc.)
        UI->>QS: POST /quote/calculate {specs, type: "labor_only"}
        QS->>DB: Query tarifas de mano de obra
        DB-->>QS: Tarifas vigentes
        QS-->>UI: Desglose de mano de obra
    end

    alt Opción C - Solución Integral
        U->>UI: Selecciona productos + ingresa datos técnicos
        UI->>QS: POST /quote/calculate {items, specs, type: "full_solution"}
        QS->>DB: Query productos + tarifas
        DB-->>QS: Datos completos
        QS->>QS: Aplica descuento por paquete (5-15%)
        QS-->>UI: Cotización integral con descuento aplicado
    end

    UI->>U: Paso 4 - Resumen de Cotización
    U->>UI: Solicita cotización formal / Procede al checkout
    UI->>QS: POST /quote/save {quoteData, contactInfo}
    QS->>DB: Guarda cotización
    QS-->>UI: Quote ID + PDF generado
    UI->>U: Confirmación + enlace a PDF
```


---

## Components and Interfaces

### Componente 1: CatalogService

**Propósito**: Gestiona el catálogo de productos por marca y vertical, incluyendo precios, stock e imágenes.

**Interface**:
```typescript
interface ICatalogService {
  getProducts(filters: ProductFilters): Promise<PaginatedResult<Product>>
  getProductById(id: string): Promise<Product | null>
  getProductsByBrand(brand: BrandSlug): Promise<Product[]>
  getProductsByVertical(vertical: VerticalSlug): Promise<Product[]>
  getFeaturedProducts(): Promise<Product[]>
  searchProducts(query: string, filters?: ProductFilters): Promise<PaginatedResult<Product>>
}

interface ProductFilters {
  vertical?: VerticalSlug        // 'security' | 'networks' | 'electrical'
  brand?: BrandSlug              // 'hikvision' | 'zkteco'
  category?: string
  priceMin?: number
  priceMax?: number
  inStock?: boolean
  page?: number
  pageSize?: number
}
```

**Responsabilidades**:
- Servir el catálogo paginado con filtros por vertical y marca
- Gestionar caché de productos en Redis (TTL: 5 minutos)
- Resolver URLs de imágenes desde S3

---

### Componente 2: QuoterService

**Propósito**: Motor de cotización que implementa los tres caminos (A, B, C) y aplica reglas de negocio de precios.

**Interface**:
```typescript
interface IQuoterService {
  calculateQuote(request: QuoteRequest): Promise<QuoteResult>
  saveQuote(quote: QuoteResult, contact: ContactInfo): Promise<SavedQuote>
  getQuoteById(quoteId: string): Promise<SavedQuote | null>
  generateQuotePDF(quoteId: string): Promise<Buffer>
  getLaborRates(vertical: VerticalSlug): Promise<LaborRate[]>
}

interface QuoteRequest {
  type: QuoteType                // 'product_only' | 'labor_only' | 'full_solution'
  vertical: VerticalSlug
  items?: QuoteItem[]            // Productos seleccionados (Opciones A y C)
  technicalSpecs?: TechnicalSpecs // Datos técnicos (Opciones B y C)
}

type QuoteType = 'product_only' | 'labor_only' | 'full_solution'
```

**Responsabilidades**:
- Calcular subtotales, IVA y totales
- Aplicar descuentos por paquete en Opción C
- Persistir cotizaciones con estado y expiración
- Generar PDF de cotización formal

---

### Componente 3: AuthService

**Propósito**: Gestiona autenticación de usuarios (clientes y administradores) con JWT.

**Interface**:
```typescript
interface IAuthService {
  register(data: RegisterRequest): Promise<AuthResult>
  login(credentials: LoginRequest): Promise<AuthResult>
  refreshToken(refreshToken: string): Promise<TokenPair>
  logout(userId: string, tokenId: string): Promise<void>
  validateToken(token: string): Promise<TokenPayload | null>
}

interface AuthResult {
  user: UserPublic
  tokens: TokenPair
}

interface TokenPair {
  accessToken: string    // Expira en 15 minutos
  refreshToken: string   // Expira en 7 días
}
```

---

### Componente 4: OrderService

**Propósito**: Gestiona el ciclo de vida de órdenes generadas desde cotizaciones aprobadas.

**Interface**:
```typescript
interface IOrderService {
  createOrderFromQuote(quoteId: string, userId: string): Promise<Order>
  getOrderById(orderId: string): Promise<Order | null>
  updateOrderStatus(orderId: string, status: OrderStatus): Promise<Order>
  getOrdersByUser(userId: string): Promise<Order[]>
}

type OrderStatus = 'pending' | 'confirmed' | 'in_progress' | 'completed' | 'cancelled'
```


---

## Data Models

### Esquema de Base de Datos de Productos

```typescript
// Tabla: verticals
interface Vertical {
  id: string                    // UUID
  slug: VerticalSlug            // 'security' | 'networks' | 'electrical'
  name: string                  // 'Seguridad Electrónica'
  description: string
  iconUrl: string
  isActive: boolean
  createdAt: Date
  updatedAt: Date
}

// Tabla: brands
interface Brand {
  id: string                    // UUID
  slug: BrandSlug               // 'hikvision' | 'zkteco'
  name: string                  // 'Hikvision'
  verticalId: string            // FK -> verticals.id
  logoUrl: string
  description: string
  isActive: boolean
  createdAt: Date
  updatedAt: Date
}

// Tabla: product_categories
interface ProductCategory {
  id: string                    // UUID
  brandId: string               // FK -> brands.id
  name: string                  // 'Cámaras IP', 'Lectoras Biométricas'
  slug: string
  parentCategoryId: string | null // Para subcategorías
  sortOrder: number
  isActive: boolean
}

// Tabla: products
interface Product {
  id: string                    // UUID
  sku: string                   // Código único del producto
  name: string
  description: string
  shortDescription: string
  brandId: string               // FK -> brands.id
  categoryId: string            // FK -> product_categories.id
  verticalId: string            // FK -> verticals.id
  basePrice: number             // Precio sin IVA (COP)
  taxRate: number               // 0.19 para IVA 19%
  unit: ProductUnit             // 'unit' | 'meter' | 'point'
  stockQuantity: number
  minOrderQuantity: number      // Default: 1
  weight: number | null         // kg, para cálculo de envío
  dimensions: Dimensions | null
  technicalSpecs: Record<string, string> // JSON con specs técnicas
  imageUrls: string[]           // URLs en S3
  thumbnailUrl: string
  isActive: boolean
  isFeatured: boolean
  tags: string[]
  createdAt: Date
  updatedAt: Date
}

type ProductUnit = 'unit' | 'meter' | 'point' | 'service'

interface Dimensions {
  width: number   // cm
  height: number  // cm
  depth: number   // cm
}
```

**Reglas de Validación de Productos**:
- `sku` debe ser único en toda la tabla
- `basePrice` debe ser mayor a 0
- `taxRate` debe estar entre 0 y 1
- `stockQuantity` no puede ser negativo
- `minOrderQuantity` debe ser >= 1

---

### Modelo de Datos del Cotizador

```typescript
// Tabla: labor_rates (Tarifas de Mano de Obra)
interface LaborRate {
  id: string                    // UUID
  vertical: VerticalSlug
  serviceType: string           // 'network_point', 'cable_meter', 'counter_change', 'rewiring'
  name: string                  // Descripción legible
  unit: LaborUnit               // 'per_point' | 'per_meter' | 'per_unit' | 'fixed'
  laborCost: number             // Costo mano de obra sin IVA (COP)
  materialCostEstimate: number  // Estimado de materiales (puede ser 0)
  processingFee: number         // Costo de trámite (aplica para eléctrico)
  notes: string
  isActive: boolean
  effectiveFrom: Date
  effectiveTo: Date | null
}

type LaborUnit = 'per_point' | 'per_meter' | 'per_unit' | 'fixed'

// Tabla: technical_specs_templates (Plantillas de datos técnicos por vertical)
interface TechnicalSpecsTemplate {
  id: string
  vertical: VerticalSlug
  serviceType: string
  fields: SpecField[]           // JSON con definición de campos
}

interface SpecField {
  key: string                   // 'network_points', 'cable_meters'
  label: string                 // 'Número de puntos de red'
  type: 'number' | 'select' | 'boolean' | 'text'
  required: boolean
  min?: number
  max?: number
  options?: string[]            // Para tipo 'select'
  unit?: string                 // 'metros', 'puntos', 'unidades'
  helpText?: string
}

// Tabla: quotes (Cotizaciones)
interface Quote {
  id: string                    // UUID
  quoteNumber: string           // PAZ-2024-0001 (auto-generado)
  userId: string | null         // FK -> users.id (null si es anónimo)
  sessionId: string             // Para cotizaciones anónimas
  type: QuoteType
  vertical: VerticalSlug
  status: QuoteStatus
  items: QuoteLineItem[]        // JSON array
  technicalSpecs: TechnicalSpecs | null // JSON
  laborLines: LaborLineItem[]   // JSON array
  subtotalProducts: number
  subtotalLabor: number
  discountPercent: number       // 0-15 para Opción C
  discountAmount: number
  taxableBase: number
  taxAmount: number
  total: number
  currency: string              // 'COP'
  validUntil: Date              // 30 días desde creación
  notes: string
  pdfUrl: string | null
  createdAt: Date
  updatedAt: Date
}

type QuoteStatus = 'draft' | 'sent' | 'accepted' | 'rejected' | 'expired'

interface QuoteLineItem {
  productId: string
  sku: string
  name: string
  quantity: number
  unitPrice: number
  taxRate: number
  lineTotal: number
}

interface LaborLineItem {
  laborRateId: string
  serviceType: string
  name: string
  quantity: number              // Metros, puntos, unidades
  unit: LaborUnit
  unitLaborCost: number
  unitMaterialCost: number
  unitProcessingFee: number
  lineTotal: number
}
```


---

## Datos Técnicos del Cotizador por Vertical

### Redes y Conectividad (Cableado Cat6)

```typescript
interface NetworkTechnicalSpecs {
  networkPoints: number         // Número de puntos de red (mínimo 1)
  estimatedCableMeters: number  // Metros estimados de cable Cat6
  floorCount: number            // Número de pisos del inmueble
  buildingType: BuildingType    // 'office' | 'warehouse' | 'residential' | 'commercial'
  hasExistingInfrastructure: boolean
  requiresPatchPanel: boolean
  requiresRack: boolean
  rackUnitsNeeded: number | null // Si requiresRack = true
  internetSpeed: string | null  // '100Mbps' | '500Mbps' | '1Gbps' (para recomendación de switch)
  notes: string
}

type BuildingType = 'office' | 'warehouse' | 'residential' | 'commercial'

// Fórmula de estimación de cable:
// cableEstimate = (networkPoints * avgRunLength) + (floorCount * verticalRun) + slack
// Donde:
//   avgRunLength = estimatedCableMeters / networkPoints (si se provee)
//   verticalRun = floorCount * 3.5 metros por piso
//   slack = 10% del total para terminaciones
```

### Servicios Eléctricos

```typescript
interface ElectricalTechnicalSpecs {
  serviceType: ElectricalServiceType
  // Para cambio de contador:
  currentCounterAmps?: number   // 15A | 20A | 30A | 60A | 100A
  newCounterAmps?: number
  utilityCompany?: string       // 'ENEL' | 'EPM' | 'CODENSA' | 'otro'
  requiresPermit?: boolean      // Trámite ante empresa de servicios
  // Para renovación de cableado:
  squareMeters?: number         // Área del inmueble en m²
  circuitCount?: number         // Número de circuitos a renovar
  includesBreakers?: boolean    // ¿Incluye cambio de breakers?
  includesGrounding?: boolean   // ¿Incluye instalación de tierra física?
  buildingAge?: number          // Años del inmueble (para estimación de complejidad)
  notes: string
}

type ElectricalServiceType = 'counter_change' | 'internal_rewiring' | 'both'
```

### Seguridad Electrónica (Instalación)

```typescript
interface SecurityInstallationSpecs {
  cameraCount?: number          // Número de cámaras a instalar
  accessPointCount?: number     // Número de puntos de control de acceso
  buildingType: BuildingType
  floorCount: number
  requiresCabling: boolean      // ¿Incluye cableado de red para cámaras?
  cableMeters?: number          // Si requiresCabling = true
  requiresNVR: boolean          // ¿Incluye instalación de NVR/DVR?
  requiresMonitor: boolean
  notes: string
}
```

---

## Tabla de Servicios Técnicos Eléctricos

```typescript
// Desglose de costos para servicios eléctricos
// Separando: Trámite | Mano de Obra | Materiales

interface ElectricalServicePricing {
  serviceId: string
  serviceName: string
  processingFee: ElectricalCostItem    // Trámite ante entidad
  laborCost: ElectricalCostItem        // Mano de obra técnica
  materialsCost: ElectricalCostItem    // Materiales e insumos
  totalEstimate: number
  notes: string
}

interface ElectricalCostItem {
  description: string
  baseAmount: number            // COP sin IVA
  isVariable: boolean           // Si varía según parámetros técnicos
  variableFormula?: string      // Descripción de la fórmula si es variable
}

// Ejemplo de datos de referencia (valores ilustrativos en COP):
const ELECTRICAL_PRICING_TABLE: ElectricalServicePricing[] = [
  {
    serviceId: 'counter_change_20a',
    serviceName: 'Cambio de Contador 20A',
    processingFee: {
      description: 'Trámite ante empresa de servicios públicos',
      baseAmount: 180000,
      isVariable: false
    },
    laborCost: {
      description: 'Mano de obra técnico certificado',
      baseAmount: 250000,
      isVariable: false
    },
    materialsCost: {
      description: 'Contador, acometida, materiales de conexión',
      baseAmount: 320000,
      isVariable: false
    },
    totalEstimate: 750000,
    notes: 'Incluye visita técnica previa. Tiempo estimado: 1 día hábil.'
  },
  {
    serviceId: 'rewiring_per_m2',
    serviceName: 'Renovación de Cableado Interno (por m²)',
    processingFee: {
      description: 'No aplica trámite externo',
      baseAmount: 0,
      isVariable: false
    },
    laborCost: {
      description: 'Mano de obra por metro cuadrado',
      baseAmount: 15000,
      isVariable: true,
      variableFormula: 'laborCost = 15000 * squareMeters'
    },
    materialsCost: {
      description: 'Cable, tuberías, cajas, tomas',
      baseAmount: 22000,
      isVariable: true,
      variableFormula: 'materialsCost = 22000 * squareMeters'
    },
    totalEstimate: 0, // Calculado dinámicamente
    notes: 'Precio por m². Incluye breakers si se especifica.'
  }
]
```


---

## Pseudocódigo Algorítmico con Especificaciones Formales

### Algoritmo Principal: calculateQuote()

```pascal
ALGORITHM calculateQuote(request: QuoteRequest)
INPUT:  request con {type, vertical, items?, technicalSpecs?}
OUTPUT: QuoteResult con desglose completo de costos

PRECONDITIONS:
  - request.type ∈ {'product_only', 'labor_only', 'full_solution'}
  - request.vertical ∈ {'security', 'networks', 'electrical'}
  - SI type = 'product_only' O type = 'full_solution': items NO ESTÁ VACÍO
  - SI type = 'labor_only' O type = 'full_solution': technicalSpecs NO ES NULL
  - Todos los productId en items existen en el catálogo y están activos

POSTCONDITIONS:
  - result.total = result.subtotalProducts + result.subtotalLabor
                   - result.discountAmount + result.taxAmount
  - result.discountPercent ∈ [0, 15] (solo > 0 para full_solution)
  - result.taxAmount = result.taxableBase * TAX_RATE (0.19)
  - SI type = 'product_only': result.subtotalLabor = 0
  - SI type = 'labor_only': result.subtotalProducts = 0

BEGIN
  result ← inicializarQuoteResult(request)

  // Paso 1: Calcular líneas de producto (Opciones A y C)
  IF request.type = 'product_only' OR request.type = 'full_solution' THEN
    FOR EACH item IN request.items DO
      ASSERT item.quantity > 0
      product ← catalogService.getProductById(item.productId)
      ASSERT product ≠ NULL AND product.isActive = TRUE
      
      lineTotal ← product.basePrice * item.quantity
      result.productLines.add({
        productId: item.productId,
        sku: product.sku,
        name: product.name,
        quantity: item.quantity,
        unitPrice: product.basePrice,
        taxRate: product.taxRate,
        lineTotal: lineTotal
      })
      result.subtotalProducts ← result.subtotalProducts + lineTotal
    END FOR
    ASSERT result.subtotalProducts ≥ 0
  END IF

  // Paso 2: Calcular líneas de mano de obra (Opciones B y C)
  IF request.type = 'labor_only' OR request.type = 'full_solution' THEN
    laborLines ← calculateLaborLines(request.vertical, request.technicalSpecs)
    result.laborLines ← laborLines
    result.subtotalLabor ← SUM(line.lineTotal FOR line IN laborLines)
    ASSERT result.subtotalLabor ≥ 0
  END IF

  // Paso 3: Aplicar descuento por paquete (solo Opción C)
  IF request.type = 'full_solution' THEN
    result.discountPercent ← calculatePackageDiscount(
      result.subtotalProducts,
      result.subtotalLabor
    )
    result.discountAmount ← (result.subtotalProducts + result.subtotalLabor)
                             * (result.discountPercent / 100)
  ELSE
    result.discountPercent ← 0
    result.discountAmount ← 0
  END IF

  // Paso 4: Calcular impuestos y total
  result.taxableBase ← result.subtotalProducts + result.subtotalLabor
                        - result.discountAmount
  result.taxAmount ← result.taxableBase * TAX_RATE
  result.total ← result.taxableBase + result.taxAmount

  ASSERT result.total > 0
  ASSERT result.total = result.taxableBase * (1 + TAX_RATE)

  RETURN result
END
```

**Invariante de bucle (líneas de producto)**:
- En cada iteración, `result.subtotalProducts` contiene la suma correcta de todas las líneas procesadas hasta ese punto.

---

### Algoritmo: calculateLaborLines()

```pascal
ALGORITHM calculateLaborLines(vertical, technicalSpecs)
INPUT:  vertical: VerticalSlug, technicalSpecs: TechnicalSpecs
OUTPUT: Array de LaborLineItem

PRECONDITIONS:
  - vertical ∈ {'security', 'networks', 'electrical'}
  - technicalSpecs contiene los campos requeridos para el vertical dado

POSTCONDITIONS:
  - Cada LaborLineItem tiene lineTotal = quantity * (unitLaborCost + unitMaterialCost + unitProcessingFee)
  - El array resultante no está vacío si technicalSpecs es válido

BEGIN
  lines ← []
  rates ← laborRateRepository.findActiveByVertical(vertical)

  IF vertical = 'networks' THEN
    // Cableado Cat6: costo por punto + costo por metro
    pointRate ← rates.find(r => r.serviceType = 'network_point')
    cableRate ← rates.find(r => r.serviceType = 'cable_meter')

    IF technicalSpecs.networkPoints > 0 THEN
      lines.add(buildLaborLine(pointRate, technicalSpecs.networkPoints))
    END IF

    estimatedMeters ← technicalSpecs.estimatedCableMeters
    IF estimatedMeters = 0 OR estimatedMeters = NULL THEN
      // Estimación automática si no se provee
      estimatedMeters ← estimateCableMeters(technicalSpecs)
    END IF
    lines.add(buildLaborLine(cableRate, estimatedMeters))

  ELSE IF vertical = 'electrical' THEN
    IF technicalSpecs.serviceType = 'counter_change' THEN
      counterRate ← rates.find(r => r.serviceType = 'counter_change')
      lines.add(buildLaborLine(counterRate, 1))
    END IF

    IF technicalSpecs.serviceType = 'internal_rewiring' THEN
      rewiringRate ← rates.find(r => r.serviceType = 'rewiring_per_m2')
      lines.add(buildLaborLine(rewiringRate, technicalSpecs.squareMeters))
    END IF

    IF technicalSpecs.serviceType = 'both' THEN
      // Recursión para ambos servicios
      lines ← lines + calculateLaborLines(vertical, {serviceType: 'counter_change', ...})
      lines ← lines + calculateLaborLines(vertical, {serviceType: 'internal_rewiring', ...})
    END IF

  ELSE IF vertical = 'security' THEN
    IF technicalSpecs.cameraCount > 0 THEN
      cameraInstallRate ← rates.find(r => r.serviceType = 'camera_install')
      lines.add(buildLaborLine(cameraInstallRate, technicalSpecs.cameraCount))
    END IF

    IF technicalSpecs.accessPointCount > 0 THEN
      accessInstallRate ← rates.find(r => r.serviceType = 'access_point_install')
      lines.add(buildLaborLine(accessInstallRate, technicalSpecs.accessPointCount))
    END IF
  END IF

  RETURN lines
END

PROCEDURE buildLaborLine(rate: LaborRate, quantity: number): LaborLineItem
  ASSERT rate ≠ NULL
  ASSERT quantity > 0
  lineTotal ← quantity * (rate.laborCost + rate.materialCostEstimate + rate.processingFee)
  RETURN {
    laborRateId: rate.id,
    serviceType: rate.serviceType,
    name: rate.name,
    quantity: quantity,
    unit: rate.unit,
    unitLaborCost: rate.laborCost,
    unitMaterialCost: rate.materialCostEstimate,
    unitProcessingFee: rate.processingFee,
    lineTotal: lineTotal
  }
END PROCEDURE
```

---

### Algoritmo: calculatePackageDiscount()

```pascal
ALGORITHM calculatePackageDiscount(subtotalProducts, subtotalLabor)
INPUT:  subtotalProducts: number, subtotalLabor: number
OUTPUT: discountPercent: number (0-15)

PRECONDITIONS:
  - subtotalProducts ≥ 0
  - subtotalLabor ≥ 0
  - subtotalProducts + subtotalLabor > 0

POSTCONDITIONS:
  - discountPercent ∈ {0, 5, 10, 15}
  - discountPercent = 0 solo si total < DISCOUNT_THRESHOLD_1

BEGIN
  total ← subtotalProducts + subtotalLabor

  // Escala de descuentos por volumen
  IF total < 1_000_000 THEN          // < $1M COP
    RETURN 5
  ELSE IF total < 5_000_000 THEN     // $1M - $5M COP
    RETURN 10
  ELSE                                // > $5M COP
    RETURN 15
  END IF
END
```

**Nota**: Los umbrales de descuento son configurables en tabla `discount_rules` de la base de datos.

---

### Algoritmo: estimateCableMeters()

```pascal
ALGORITHM estimateCableMeters(specs: NetworkTechnicalSpecs)
INPUT:  specs con networkPoints, floorCount, buildingType
OUTPUT: estimatedMeters: number

PRECONDITIONS:
  - specs.networkPoints > 0
  - specs.floorCount ≥ 1

POSTCONDITIONS:
  - estimatedMeters > 0
  - estimatedMeters incluye 10% de slack para terminaciones

BEGIN
  // Longitud promedio de corrida horizontal según tipo de edificio
  avgHorizontalRun ← MATCH specs.buildingType WITH
    | 'office'      → 25   // metros promedio por punto
    | 'warehouse'   → 40
    | 'residential' → 15
    | 'commercial'  → 30
    | DEFAULT       → 25
  END MATCH

  horizontalCable ← specs.networkPoints * avgHorizontalRun
  verticalRun ← (specs.floorCount - 1) * 3.5  // 3.5m por piso
  rawTotal ← horizontalCable + verticalRun
  slack ← rawTotal * 0.10  // 10% para terminaciones y errores

  estimatedMeters ← CEIL(rawTotal + slack)

  ASSERT estimatedMeters > 0
  RETURN estimatedMeters
END
```


---

## Funciones Clave con Especificaciones Formales

### validateQuoteRequest()

```typescript
function validateQuoteRequest(request: QuoteRequest): ValidationResult
```

**Precondiciones**:
- `request` no es null ni undefined
- `request.type` está definido

**Postcondiciones**:
- Retorna `{ valid: true }` si y solo si todos los campos requeridos son válidos
- Retorna `{ valid: false, errors: string[] }` con lista de errores si falla alguna validación
- No muta el objeto `request`

**Casos de validación**:
- Si `type = 'product_only'` o `type = 'full_solution'`: `items` debe tener al menos 1 elemento con `quantity > 0`
- Si `type = 'labor_only'` o `type = 'full_solution'`: `technicalSpecs` no puede ser null
- Para vertical `'networks'`: `technicalSpecs.networkPoints` debe ser >= 1
- Para vertical `'electrical'`: `technicalSpecs.serviceType` debe estar definido

---

### generateQuoteNumber()

```typescript
function generateQuoteNumber(year: number, sequence: number): string
```

**Precondiciones**:
- `year` es un año válido (>= 2024)
- `sequence` es un entero positivo

**Postcondiciones**:
- Retorna string con formato `PAZ-{YEAR}-{SEQUENCE_PADDED}`
- `SEQUENCE_PADDED` tiene mínimo 4 dígitos con ceros a la izquierda
- Ejemplo: `PAZ-2024-0042`

---

### applyTaxCalculation()

```typescript
function applyTaxCalculation(taxableBase: number, taxRate: number): TaxResult
```

**Precondiciones**:
- `taxableBase >= 0`
- `taxRate ∈ [0, 1]`

**Postcondiciones**:
- `result.taxAmount = ROUND(taxableBase * taxRate, 2)`
- `result.total = taxableBase + result.taxAmount`
- No hay efectos secundarios

---

## Ejemplo de Uso Completo

```typescript
// Ejemplo 1: Opción A - Solo Producto (Cámaras Hikvision)
const quoteRequestA: QuoteRequest = {
  type: 'product_only',
  vertical: 'security',
  items: [
    { productId: 'hik-cam-ip-4mp-001', quantity: 4 },
    { productId: 'hik-nvr-8ch-001', quantity: 1 }
  ]
}
const resultA = await quoterService.calculateQuote(quoteRequestA)
// resultA.subtotalProducts = 1_200_000
// resultA.taxAmount = 228_000
// resultA.total = 1_428_000

// Ejemplo 2: Opción B - Solo Mano de Obra (Cableado Cat6)
const quoteRequestB: QuoteRequest = {
  type: 'labor_only',
  vertical: 'networks',
  technicalSpecs: {
    networkPoints: 10,
    estimatedCableMeters: 150,
    floorCount: 2,
    buildingType: 'office',
    hasExistingInfrastructure: false,
    requiresPatchPanel: true,
    requiresRack: false
  }
}
const resultB = await quoterService.calculateQuote(quoteRequestB)
// resultB.laborLines[0] = { serviceType: 'network_point', quantity: 10, lineTotal: 800_000 }
// resultB.laborLines[1] = { serviceType: 'cable_meter', quantity: 150, lineTotal: 450_000 }
// resultB.subtotalLabor = 1_250_000
// resultB.total = 1_487_500

// Ejemplo 3: Opción C - Solución Integral con descuento
const quoteRequestC: QuoteRequest = {
  type: 'full_solution',
  vertical: 'networks',
  items: [
    { productId: 'cat6-cable-305m-001', quantity: 1 },
    { productId: 'patch-panel-24p-001', quantity: 1 }
  ],
  technicalSpecs: {
    networkPoints: 10,
    estimatedCableMeters: 150,
    floorCount: 2,
    buildingType: 'office'
  }
}
const resultC = await quoterService.calculateQuote(quoteRequestC)
// resultC.subtotalProducts = 850_000
// resultC.subtotalLabor = 1_250_000
// resultC.discountPercent = 10  (total > $1M)
// resultC.discountAmount = 210_000
// resultC.taxableBase = 1_890_000
// resultC.total = 2_249_100

// Guardar cotización y generar PDF
const savedQuote = await quoterService.saveQuote(resultC, {
  name: 'Juan Pérez',
  email: 'juan@empresa.com',
  phone: '3001234567',
  company: 'Empresa XYZ'
})
console.log(savedQuote.quoteNumber) // 'PAZ-2024-0001'
```


---

## Correctness Properties

Las siguientes propiedades deben mantenerse en todo momento:

Property 1: Integridad del total — Para toda cotización `q`, `q.total = (q.subtotalProducts + q.subtotalLabor - q.discountAmount) * (1 + TAX_RATE)`
**Validates: Requirements 2.2, 2.3, 2.4**

Property 2: Descuento solo en Opción C — Para toda cotización `q`, `q.discountPercent > 0 implica `q.type = 'full_solution'`
**Validates: Requirements 2.4**

Property 3: Consistencia de líneas — Para toda cotización `q`, `q.subtotalProducts = Σ(item.lineTotal para item en q.items)`
**Validates: Requirements 2.2, 2.4**

Property 4: Validez de precios — Para todo producto `p` en el catálogo, `p.basePrice > 0` y `p.taxRate ∈ [0, 1]`
**Validates: Requirements 1.1, 4.1**

Property 5: Unicidad de SKU — Para todo par de productos `(p1, p2)` en el catálogo, `p1.id ≠ p2.id` implica `p1.sku ≠ p2.sku`
**Validates: Requirements 4.1**

Property 6: Expiración de cotización — Para toda cotización guardada `q`, `q.validUntil = q.createdAt + 30 días`
**Validates: Requirements 2.5**

Property 7: Número de cotización único — Para todo par de cotizaciones `(q1, q2)`, `q1.id ≠ q2.id` implica `q1.quoteNumber ≠ q2.quoteNumber`
**Validates: Requirements 2.5**

Property 8: Datos técnicos requeridos — Para toda cotización `q` con `q.type ∈ {'labor_only', 'full_solution'}`, `q.technicalSpecs ≠ null`
**Validates: Requirements 2.3, 2.4**

---

## Error Handling

### Escenario 1: Producto no encontrado o inactivo

**Condición**: Un `productId` en `items` no existe o `isActive = false`
**Respuesta**: HTTP 422 con `{ error: 'PRODUCT_NOT_AVAILABLE', productId: '...' }`
**Recuperación**: El frontend muestra mensaje al usuario y elimina el ítem del cotizador

### Escenario 2: Datos técnicos insuficientes

**Condición**: `technicalSpecs` no contiene los campos mínimos requeridos para el vertical
**Respuesta**: HTTP 400 con `{ error: 'INVALID_TECHNICAL_SPECS', missingFields: [...] }`
**Recuperación**: El frontend resalta los campos faltantes en el formulario del cotizador

### Escenario 3: Tarifa de mano de obra no configurada

**Condición**: No existe `LaborRate` activa para el `serviceType` solicitado
**Respuesta**: HTTP 503 con `{ error: 'LABOR_RATE_UNAVAILABLE', serviceType: '...' }`
**Recuperación**: Se notifica al equipo de administración; el usuario recibe mensaje de "cotización manual requerida"

### Escenario 4: Cotización expirada

**Condición**: Se intenta convertir a orden una cotización con `validUntil < now()`
**Respuesta**: HTTP 410 con `{ error: 'QUOTE_EXPIRED', quoteId: '...' }`
**Recuperación**: El frontend ofrece recalcular la cotización con precios actualizados

### Escenario 5: Fallo en generación de PDF

**Condición**: El servicio de generación de PDF falla
**Respuesta**: La cotización se guarda exitosamente; `pdfUrl = null`; se encola reintento
**Recuperación**: Job en background reintenta generación hasta 3 veces; notifica por email cuando esté listo

---

## Testing Strategy

### Testing Unitario

- Probar `calculateQuote()` con los tres tipos de cotización
- Probar `calculatePackageDiscount()` con valores en cada rango de descuento
- Probar `estimateCableMeters()` con diferentes tipos de edificio y número de pisos
- Probar `validateQuoteRequest()` con casos válidos e inválidos por vertical
- Probar `generateQuoteNumber()` con secuencias y años distintos

### Testing Basado en Propiedades (Property-Based Testing)

**Librería**: fast-check (TypeScript)

```typescript
// Propiedad 1: El total siempre es positivo para cualquier cotización válida
fc.assert(fc.property(
  fc.record({ type: fc.constantFrom('product_only', 'labor_only', 'full_solution'), ... }),
  (request) => {
    const result = calculateQuote(request)
    return result.total > 0
  }
))

// Propiedad 2: El descuento nunca excede el 15% del subtotal
fc.assert(fc.property(
  validFullSolutionRequest(),
  (request) => {
    const result = calculateQuote(request)
    return result.discountAmount <= (result.subtotalProducts + result.subtotalLabor) * 0.15
  }
))

// Propiedad 3: total = taxableBase * (1 + TAX_RATE) siempre
fc.assert(fc.property(
  validQuoteRequest(),
  (request) => {
    const result = calculateQuote(request)
    return Math.abs(result.total - result.taxableBase * 1.19) < 0.01
  }
))
```

### Testing de Integración

- Flujo completo: crear cotización → guardar → generar PDF → convertir a orden
- Flujo de catálogo: filtrar por vertical → filtrar por marca → buscar por texto
- Flujo de autenticación: registro → login → refresh token → logout

---

## Consideraciones de Rendimiento

- **Caché de catálogo**: Redis con TTL de 5 minutos para listas de productos; invalidación al actualizar producto
- **Paginación**: Máximo 24 productos por página en el catálogo; cursor-based pagination para listas grandes
- **Cálculo de cotización**: Operación síncrona < 200ms; sin llamadas externas en el camino crítico
- **Generación de PDF**: Asíncrona mediante job queue (Bull/BullMQ); no bloquea la respuesta al usuario
- **Imágenes**: Servidas desde CDN (CloudFront); thumbnails de 300x300px generados automáticamente

---

## Consideraciones de Seguridad

- **Autenticación**: JWT con access token de 15 min + refresh token de 7 días almacenado en httpOnly cookie
- **Autorización**: RBAC con roles `customer`, `admin`, `sales_agent`; los precios de costo solo visibles para `admin`
- **Validación de entrada**: Sanitización y validación con Zod en todas las rutas de API
- **Rate limiting**: 100 req/min por IP en endpoints públicos; 20 req/min en `/quote/calculate`
- **CORS**: Lista blanca de dominios permitidos; no wildcard en producción
- **Datos sensibles**: Contraseñas hasheadas con bcrypt (cost factor 12); no se almacenan datos de tarjeta

---

## Dependencias

| Categoría | Tecnología | Versión | Propósito |
|-----------|-----------|---------|-----------|
| Frontend | Next.js | 14.x | Framework React con SSR/SSG |
| Frontend | TypeScript | 5.x | Tipado estático |
| Frontend | Tailwind CSS | 3.x | Estilos utilitarios |
| Frontend | Zustand | 4.x | Estado global del cotizador |
| Backend | Node.js | 20.x LTS | Runtime |
| Backend | Fastify | 4.x | Framework HTTP de alto rendimiento |
| Backend | TypeScript | 5.x | Tipado estático |
| Backend | Prisma | 5.x | ORM para PostgreSQL |
| Backend | Zod | 3.x | Validación de esquemas |
| Base de Datos | PostgreSQL | 16.x | Base de datos principal |
| Caché | Redis | 7.x | Caché y sesiones |
| Storage | AWS S3 | - | Imágenes y PDFs |
| PDF | Puppeteer | 21.x | Generación de PDFs de cotización |
| Queue | BullMQ | 4.x | Jobs asíncronos (PDF, emails) |
| Testing | Vitest | 1.x | Testing unitario e integración |
| Testing | fast-check | 3.x | Property-based testing |
| Auth | jose | 5.x | JWT signing/verification |
| Email | Resend | 2.x | Envío de emails transaccionales |
