# Especificaciones Funcionales — Visa Accept

> Documento de contexto funcional del producto **Visa Accept**.
> Describe los actores, escenarios y casos de uso, diagramas de casos de uso, un **Capability Map** y un **Business Model Canvas**, para enmarcar la integración en la app móvil (React Native), el backend (Java + Spring Boot) y la base de datos (SQL Server).

Basado en la documentación de `docs/` (Guía de Implementación Técnica del SDK 26.03.00 y Guía UX/UI v1.0). Ver `requisitos.md` para restricciones técnicas.

---

## Control de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-07-13 | Arquitectura Banrural | Versión inicial. Contexto funcional de Visa Accept: actores, casos de uso, diagramas, Capability Map y Business Model Canvas. |

---

## Índice de Contenidos

1. [Visión funcional](#1-visión-funcional)
2. [Actores](#2-actores)
3. [Diagrama de contexto de casos de uso (visión general)](#3-diagrama-de-contexto-de-casos-de-uso-visión-general)
4. [Casos de uso por dominio](#4-casos-de-uso-por-dominio)
5. [Especificaciones detalladas de casos de uso clave](#5-especificaciones-detalladas-de-casos-de-uso-clave)
6. [Capability Map](#6-capability-map)
7. [Business Model Canvas — Visa Accept](#7-business-model-canvas--visa-accept)
8. [Trazabilidad con requisitos](#8-trazabilidad-con-requisitos)

---

## 1. Visión funcional

Visa Accept convierte el teléfono del micro-vendedor en una terminal de aceptación de pagos (**Tap to Pay** y **Pay by Link**), integrada dentro de una app anfitriona (banca móvil del emisor). Permite aceptar pagos con tarjetas Visa de débito y prepago, con liquidación casi en tiempo real a la cuenta del vendedor, controles de límites del programa y protecciones al consumidor (incluidas disputas).

El ciclo funcional se organiza en 6 dominios:

```mermaid
flowchart LR
    A[1. Discover] --> B[2. Enroll] --> C[3. Sell] --> D[4. Manage Sales]
    D --> E[5. Lifecycle Management]
    F[0. Configuración de Programa] -.-> A
    style F fill:#eef,stroke:#88a
```

| Dominio | Propósito |
|---------|-----------|
| 0. Configuración de Programa | Onboarding del cliente/emisor con Visa (BINs, umbrales, T&C, KYB). |
| 1. Discover | Descubrimiento del programa dentro de la app anfitriona. |
| 2. Enroll | Registro del vendedor, selección de credencial, KYB, T&C, name tag. |
| 3. Sell | Aceptación de pagos (Tap to Pay / Pay by Link) y recibos. |
| 4. Manage Sales | Consulta de ventas, búsqueda, detalle, reembolsos y graduación. |
| 5. Lifecycle Management | Reemplazo de tarjeta, suspensión, cierre/reapertura de cuenta. |

---

## 2. Actores

### 2.1 Actores primarios (humanos)

| Actor | Descripción |
|-------|-------------|
| **Micro-Vendedor (Seller)** | Tarjetahabiente Visa débito/prepago que usa su dispositivo como terminal para aceptar pagos. |
| **Comprador (Buyer)** | Cliente que paga al vendedor mediante tarjeta contactless, wallet o Pay by Link. |
| **Agente de Soporte** | Personal del emisor que atiende incidencias, KYB, reemplazo de tarjetas y estados de cuenta. |
| **Implementation Manager (Visa)** | Coordina el onboarding, la configuración y la certificación. |

### 2.2 Actores secundarios / de sistema

| Actor | Descripción |
|-------|-------------|
| **App Anfitriona (React Native)** | App de banca móvil que embebe el SDK y orquesta la navegación. |
| **VA SDK** | Componente nativo que gestiona la UI y la lógica de aceptación/seguridad. |
| **Backend del Emisor (Spring Boot)** | Expone endpoints de cifrado JWE/JWS y provee datos de tarjeta y `customerId`. |
| **Base de Datos (SQL Server)** | Persiste `customerId`, catálogo de tarjetas elegibles y metadatos del vendedor. |
| **Red / Backend de Visa** | Tokeniza credenciales, procesa autorizaciones, liquida fondos y aplica controles de riesgo. |
| **App Tap to Pay Ready** | App de soporte requerida en el dispositivo para seguridad y mantenimiento del pago. |

---

## 3. Diagrama de contexto de casos de uso (visión general)

```mermaid
flowchart LR
    Seller[["👤 Micro-Vendedor"]]
    Buyer[["👤 Comprador"]]
    Support[["👤 Soporte"]]
    Visa[["🏢 Red Visa"]]

    subgraph SYS["Sistema Visa Accept (SDK + App Anfitriona + Backend)"]
        direction TB
        UC1("Descubrir programa")
        UC2("Enrolarse como vendedor")
        UC3("Iniciar sesión / login")
        UC4("Aceptar pago Tap to Pay")
        UC5("Cobrar con Pay by Link")
        UC6("Enviar recibo")
        UC7("Gestionar ventas y reembolsos")
        UC8("Gestionar ciclo de vida de cuenta")
        UC9("Reemplazar tarjeta")
    end

    Seller --> UC1
    Seller --> UC2
    Seller --> UC3
    Seller --> UC4
    Seller --> UC5
    Seller --> UC7
    Seller --> UC8
    Seller --> UC9

    Buyer --> UC4
    Buyer --> UC5
    Buyer --> UC6

    Support --> UC8
    Support --> UC9

    UC2 -.tokeniza/valida.-> Visa
    UC4 -.autoriza/liquida.-> Visa
    UC5 -.autoriza/liquida.-> Visa
    UC7 -.reembolsa.-> Visa
```

---

## 4. Casos de uso por dominio

### 4.1 Discover

```mermaid
flowchart LR
    Seller[["👤 Vendedor Potencial"]]
    Existing[["👤 Vendedor Enrolado"]]
    subgraph D["Discover"]
        D1("Descubrir Visa Accept en la app")
        D2("Educarse sobre el programa y beneficios")
        D3("Acceder al punto de entrada de aceptación")
    end
    Seller --> D1 --> D2
    Existing --> D3
```

- **D1 Descubrir Visa Accept:** tile de descubrimiento visible para usuarios autenticados, personalizable por el emisor.
- **D2 Educarse:** carrusel informativo con beneficios, umbrales dinámicos según perfil y progreso automático.
- **D3 Acceso del vendedor existente:** punto de acceso claro y no branded para iniciar la aceptación de pagos.

### 4.2 Enroll

```mermaid
flowchart LR
    Seller[["👤 Vendedor"]]
    Backend[["⚙️ Backend Emisor"]]
    Visa[["🏢 Red Visa"]]
    subgraph E["Enroll"]
        E1("Verificar elegibilidad de dispositivo")
        E2("Seleccionar credencial elegible")
        E3("Completar KYB (mercado específico)")
        E4("Aceptar Términos y Condiciones")
        E5("Crear Seller Name Tag")
        E6("Descargar app Tap to Pay Ready")
        E7("Habilitar NFC")
        E8("Confirmar enrolamiento (Welcome)")
    end
    Seller --> E1 --> E2
    E2 -. requiere .-> E3
    E2 --> E4 --> E5 --> E6 --> E7 --> E8
    E2 -.PAN cifrado.-> Backend
    E2 -.tokeniza.-> Visa
```

- **E1:** `checkEligibility()` antes de `launch()`; si falla (VA_ERROR_8XX) se deshabilita la funcionalidad.
- **E2:** el emisor entrega la lista de credenciales elegibles; las credenciales nunca se almacenan (Visa tokeniza).
- **E3 KYB:** solo mercados que lo requieren; redirección a destino de registro preconfigurado.
- **E5:** hasta 30 caracteres alfanuméricos con restricciones de caracteres especiales.
- **Disparador:** el flujo de nuevo vendedor se activa automáticamente cuando el `customerId` no existe en el backend de Visa.

### 4.3 Sell

```mermaid
flowchart LR
    Seller[["👤 Vendedor"]]
    Buyer[["👤 Comprador"]]
    Visa[["🏢 Red Visa"]]
    subgraph S["Sell"]
        S1("Iniciar venta (monto + ítem)")
        S2("Aceptar pago Tap to Pay")
        S3("Cobrar con Pay by Link (QR / email / SMS)")
        S4("Confirmar pago")
        S5("Enviar recibo (email / SMS)")
        S6("Reintentar en caso de error")
    end
    Seller --> S1 --> S2
    S1 --> S3
    Buyer --> S2
    Buyer --> S3
    S2 --> S4
    S3 --> S4
    S4 --> S5
    S2 -.error.-> S6
    S4 -.autoriza.-> Visa
```

- **S1:** monto e ítem requeridos; puede surgir error por límite mensual, tamaño o conteo de transacción (VA_ERROR_70X).
- **S2:** pantalla activa 30s; soporta tarjetas contactless y wallets; animación de red según credencial del comprador.
- **S3 Pay by Link:** alternativa cuando el tap no está disponible; enlace dinámico con monto/ítems y limitado en tiempo; soporta Click to Pay.
- **S5:** el comprador elige método de recibo con detección de formato.

### 4.4 Manage Sales

```mermaid
flowchart LR
    Seller[["👤 Vendedor"]]
    Buyer[["👤 Comprador"]]
    Visa[["🏢 Red Visa"]]
    subgraph M["Manage Sales"]
        M1("Ver ventas del mes y progreso de límites")
        M2("Buscar / filtrar transacciones")
        M3("Ver detalle de venta")
        M4("Iniciar reembolso total o parcial")
        M5("Reenviar recibo")
        M6("Explorar graduación a adquirencia")
        M7("Recibir notificaciones Pay by Link")
    end
    Seller --> M1 --> M2 --> M3
    M3 --> M4
    M3 --> M5
    M1 --> M6
    M7 --> M3
    M4 -.reembolsa.-> Visa
    Buyer -. presenta tarjeta .-> M4
```

- **M1:** barras de progreso alertan cercanía a umbrales (configuración por perfil maestro).
- **M4 Reembolso:** requiere información de la tarjeta del comprador (tap o vía link); casos: periodo expirado (VA_ERROR_707), monto excede disponible (VA_ERROR_708).
- **M6 Graduación:** enlaces preconfigurados hacia adquirencia tradicional.

### 4.5 Lifecycle Management

```mermaid
flowchart LR
    Seller[["👤 Vendedor"]]
    Support[["👤 Soporte"]]
    subgraph L["Lifecycle Management"]
        L1("Reemplazar tarjeta (nueva / no válida)")
        L2("Gestionar cuenta suspendida (fraude / disputa)")
        L3("Cerrar cuenta de vendedor")
        L4("Reabrir cuenta de vendedor")
        L5("Cerrar sesión (logout)")
    end
    Seller --> L1
    Seller --> L3 --> L4
    Seller --> L5
    Support --> L2
    Support --> L1
```

- **L1:** alerta permanente en el dashboard hasta seleccionar nueva tarjeta; aplica KYB en ciertos mercados.
- **L3/L4:** al cerrar, los datos se borran a los 30 días; puede reabrirse con el mismo `customerId`.
- **Estados** (`onSellerStatusChanged`): `notRegistered`, `active(newSeller)`, `active(existingSeller)`, `suspendedFraud`, `suspendedDispute`, `suspendedPendingClosure`, `closed`.

---

## 5. Especificaciones detalladas de casos de uso clave

### UC-ENROLL — Enrolamiento de nuevo vendedor

| Campo | Detalle |
|-------|---------|
| **ID** | UC-ENROLL |
| **Actor principal** | Micro-Vendedor |
| **Actores secundarios** | App Anfitriona, VA SDK, Backend Emisor, Red Visa |
| **Precondiciones** | Usuario autenticado en la app; dispositivo elegible; `customerId` inexistente en backend de Visa; credenciales elegibles disponibles. |
| **Disparador** | El vendedor inicia el flujo de aceptación por primera vez. |
| **Flujo principal** | 1. App verifica elegibilidad del dispositivo. 2. SDK solicita Customer Data (`onRequestEncPayload`); backend cifra/firma y devuelve JWE/JWS. 3. Vendedor selecciona credencial elegible. 4. SDK solicita PAN Data (`onRequestEncPanData`); backend cifra/firma. 5. (KYB si aplica). 6. Aceptar T&C. 7. Crear Seller Name Tag. 8. Descargar app Tap to Pay Ready. 9. Habilitar NFC. 10. Confirmación de enrolamiento. |
| **Postcondiciones** | Vendedor activo; `customerId` almacenado en el backend del emisor; credencial tokenizada por Visa. |
| **Flujos alternativos** | Dispositivo no elegible → deshabilitar feature. Nombre ya tomado (VA_ERROR_410) → solicitar otro. Dispositivo ya registrado (VA_ERROR_409). |

### UC-SELL-TAP — Aceptar pago con Tap to Pay

| Campo | Detalle |
|-------|---------|
| **ID** | UC-SELL-TAP |
| **Actor principal** | Micro-Vendedor |
| **Actores secundarios** | Comprador, VA SDK, Red Visa |
| **Precondiciones** | Vendedor activo; NFC habilitado; app Tap to Pay Ready instalada; dentro de límites del programa. |
| **Flujo principal** | 1. Vendedor ingresa monto e ítem. 2. Se activa la pantalla de tap (30s). 3. Comprador acerca su tarjeta/wallet. 4. Autorización en la red Visa. 5. Confirmación con animación de marca. 6. Se ofrece recibo por email/SMS. |
| **Postcondiciones** | Transacción registrada; liquidación casi en tiempo real a la cuenta del vendedor. |
| **Flujos alternativos** | Límite mensual/monto/conteo excedido (VA_ERROR_701/702/703). Tarjeta no soportada (705). Declinada (706) → reintentar. NFC no disponible → prompt / Pay by Link. |

### UC-SELL-LINK — Cobrar con Pay by Link

| Campo | Detalle |
|-------|---------|
| **ID** | UC-SELL-LINK |
| **Actor principal** | Micro-Vendedor / Comprador |
| **Flujo principal** | 1. Vendedor genera QR o envía enlace por email/SMS. 2. Comprador abre el enlace (dinámico, con monto/ítems, limitado en tiempo). 3. Comprador ingresa datos de pago (Click to Pay si aplica). 4. Confirmación de pago. 5. Vendedor recibe notificación de estado. |
| **Flujos alternativos** | Enlace expirado → regenerar. Pago fallido → opción de reintento. Estado "payment pending" mientras el comprador completa datos. |

### UC-REFUND — Iniciar reembolso

| Campo | Detalle |
|-------|---------|
| **ID** | UC-REFUND |
| **Actor principal** | Micro-Vendedor |
| **Precondiciones** | Venta existente dentro del periodo de reembolso; información de tarjeta del comprador disponible. |
| **Flujo principal** | 1. Abrir detalle de la venta. 2. Elegir reembolso total o parcial e ingresar monto. 3. Comprador presenta tarjeta (tap) o se solicita por link. 4. Confirmación con animación de marca. 5. Opción de enviar recibo. |
| **Flujos alternativos** | Periodo expirado (VA_ERROR_707). Monto excede disponible (708). Error de red / genérico → reintentar. |

---

## 6. Capability Map

Mapa de capacidades de negocio de Visa Accept (nivel 1 → nivel 2). Sombreado según responsable predominante.

```mermaid
flowchart TB
    subgraph L1A["Onboarding e Identidad del Vendedor"]
        A1[Descubrimiento del programa]
        A2[Verificación de elegibilidad]
        A3[Selección de credencial]
        A4[KYB / cumplimiento]
        A5[Gestión de Seller Name Tag]
        A6[Gestión de Customer ID]
    end
    subgraph L1B["Aceptación de Pagos"]
        B1[Tap to Pay / Contactless]
        B2[Pay by Link / QR]
        B3[Click to Pay]
        B4[Autorización de transacción]
    end
    subgraph L1C["Movimiento de Dinero"]
        C1[Liquidación casi en tiempo real]
        C2[Aplicación de límites y umbrales]
    end
    subgraph L1D["Gestión de Ventas"]
        D1[Consulta y búsqueda de ventas]
        D2[Detalle de transacción]
        D3[Reembolsos total / parcial]
        D4[Recibos email / SMS]
        D5[Graduación a adquirencia]
    end
    subgraph L1E["Ciclo de Vida de la Cuenta"]
        E1[Reemplazo de tarjeta]
        E2[Suspensión fraude / disputa]
        E3[Cierre / reapertura]
        E4[Notificaciones de estado]
    end
    subgraph L1F["Seguridad y Cumplimiento"]
        F1[Tokenización de credenciales]
        F2[Cifrado JWE/JWS de payloads]
        F3[Detección de dispositivo root/hook/tamper]
        F4[Gestión de llaves y rotación]
        F5[Disputas y protección al consumidor]
    end
    subgraph L1G["Configuración y Gestión de Programa"]
        G1[Onboarding Form / BINs]
        G2[Parámetros de riesgo y umbrales]
        G3[Certificación y pruebas]
        G4[Actualización de versión del SDK]
    end
```

**Asignación de responsabilidad por capacidad (RACI simplificado):**

| Capacidad | App RN | Backend SB | SQL Server | VA SDK | Red Visa |
|-----------|:------:|:----------:|:----------:|:------:|:--------:|
| Descubrimiento / navegación | R | | | | |
| Elegibilidad de dispositivo | C | | | R | |
| Cifrado JWE/JWS | | R | C | C | |
| Gestión de Customer ID | C | R | R | | C |
| Tokenización de credenciales | | | | C | R |
| Tap to Pay / Pay by Link | C | | | R | R |
| Autorización / liquidación | | | | C | R |
| Límites y umbrales | | | | C | R |
| Reembolsos | C | | | R | R |
| Ciclo de vida de cuenta | C | C | C | R | R |
| Configuración de programa | | C | | | R |

> R = Responsable de ejecución · C = Contribuye. La aplicación de reglas de negocio (límites, riesgo, disputas) reside en la Red Visa; la app y el backend orquestan y proveen datos.

---

## 7. Business Model Canvas — Visa Accept

```mermaid
flowchart TB
    subgraph Row1[" "]
        KP["🤝 Socios Clave<br/>- Visa (red, tokenización, riesgo)<br/>- Emisor / Banco (BIN sponsor)<br/>- Procesadores / Channel Partners<br/>- Google / Apple (SO, NFC, stores)<br/>- Proveedor de app anfitriona"]
        KA["⚙️ Actividades Clave<br/>- Integrar SDK nativo en app<br/>- Cifrado JWE/JWS backend<br/>- Onboarding y certificación<br/>- Operación y soporte<br/>- Gestión de límites/riesgo"]
        VP["🎁 Propuesta de Valor<br/>- Terminal de pago en el móvil<br/>- Alta en minutos con débito/prepago<br/>- Bajo costo de aceptación (MDR bajo)<br/>- Liquidación casi en tiempo real<br/>- Protección al consumidor / disputas<br/>- Insights de negocio"]
        CR["💬 Relación con Clientes<br/>- Autoservicio en la app<br/>- Soporte del emisor<br/>- Notificaciones y alertas<br/>- Guía de graduación"]
        CS["🎯 Segmentos de Clientes<br/>- Micro-vendedores (tarjetahabientes Visa débito/prepago)<br/>- Compradores contactless / wallet<br/>- Emisores y partners que ofrecen la app"]
    end
    subgraph Row2[" "]
        KR["🔑 Recursos Clave<br/>- VA SDK (iOS/Android)<br/>- Shared Secrets / AppID<br/>- Red y backend de Visa<br/>- Dispositivo con NFC + keystore<br/>- Datos de tarjeta y Customer ID"]
        CH["📢 Canales<br/>- App de banca móvil (React Native)<br/>- Tap to Pay Ready app<br/>- QR / email / SMS (Pay by Link)<br/>- Visa Developer Portal"]
    end
    subgraph Row3[" "]
        COST["💸 Estructura de Costos<br/>- Desarrollo e integración (3-4 meses)<br/>- Fees de BIN Add/Edit/Delete<br/>- Mantenimiento y actualización anual del SDK<br/>- Operación de soporte y certificación"]
        REV["💰 Fuentes de Ingreso<br/>- MDR / comisiones por transacción<br/>- Volumen de aceptación de nuevos vendedores<br/>- Graduación a adquirencia tradicional<br/>- Engagement y retención en la app del emisor"]
    end
    KP --- KA --- VP --- CR --- CS
    KR --- CH
    COST --- REV
```

### Detalle por bloque

| Bloque | Contenido |
|--------|-----------|
| **Segmentos de clientes** | Micro-vendedores con tarjeta Visa débito/prepago; compradores que pagan contactless/wallet/link; emisores y partners que distribuyen la capacidad vía su app. |
| **Propuesta de valor** | Aceptación de pagos presenciales sin hardware adicional, alta inmediata, MDR bajo, acceso rápido a fondos, protecciones tradicionales de Visa e insights de negocio. Dos niveles: Basic y Premium. |
| **Canales** | App anfitriona (banca móvil), app de soporte Tap to Pay Ready, Pay by Link (QR/email/SMS) y Visa Developer Portal para el equipo técnico. |
| **Relación con clientes** | Experiencia de autoservicio guiada por el SDK, soporte del emisor, notificaciones de estado y ruta de graduación. |
| **Fuentes de ingreso** | Comisiones por aceptación (MDR), crecimiento de volumen transaccional, graduación a adquirencia y mayor engagement en la app del emisor. |
| **Recursos clave** | SDK nativo de Visa, credenciales de acceso (AppID + Shared Secrets), red y servicios backend de Visa, dispositivos elegibles (NFC + keystore) y datos de tarjeta/Customer ID del emisor. |
| **Actividades clave** | Integración del SDK (incluye puente React Native), servicio de cifrado JWE/JWS, onboarding/certificación, operación, soporte y gestión de límites/riesgo. |
| **Socios clave** | Visa, emisor/banco (sponsor de BIN), procesadores y channel partners, Google/Apple (SO, NFC, stores) y el proveedor de la app anfitriona. |
| **Estructura de costos** | Esfuerzo de integración (3–4 meses), fees por gestión de BIN, mantenimiento con actualización anual del SDK, y costos de soporte y certificación. |

---

## 8. Trazabilidad con requisitos

Los escenarios de este documento se apoyan en las restricciones descritas en `requisitos.md`:

- Enrolamiento y venta dependen del cifrado JWE/JWS del backend (R-CRY-01..07) y del modelo de datos Customer/PAN (R-DAT-01..06).
- La elegibilidad y el modo de operación dependen de las restricciones de dispositivo y SO (R-SEC-01..10, R-COMPAT).
- La integración en React Native requiere el puente nativo señalado como principal decisión arquitectónica (sección 13 de `requisitos.md`).
