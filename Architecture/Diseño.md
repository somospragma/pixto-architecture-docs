# Diseño de Arquitectura — Integración Visa Accept

> Documento de diseño técnico y de arquitectura para integrar **Visa Accept** en una app móvil **React Native**, con backend **Java + Spring Boot** y base de datos **SQL Server**.
> Complementa a `requisitos.md` (restricciones) y `Especificaciones.md` (contexto funcional).

---

## Control de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-07-13 | Arquitectura Banrural | Versión inicial. Diseño técnico y de arquitectura de la integración: vistas C4, puente React Native, secuencias, modelo de datos, seguridad y ADRs. |

---

## Índice de Contenidos

1. [Alcance y objetivos](#1-alcance-y-objetivos)
2. [Vista de contexto (C4 nivel 1)](#2-vista-de-contexto-c4-nivel-1)
3. [Vista de contenedores y componentes (C4 nivel 2/3)](#3-vista-de-contenedores-y-componentes-c4-nivel-23)
4. [Diseño del puente React Native ↔ SDK nativo (decisión central)](#4-diseño-del-puente-react-native--sdk-nativo-decisión-central)
5. [Diagramas de secuencia](#5-diagramas-de-secuencia)
6. [Modelo de datos (SQL Server)](#6-modelo-de-datos-sql-server)
7. [Diseño de APIs (Backend Spring Boot)](#7-diseño-de-apis-backend-spring-boot)
8. [Arquitectura de seguridad](#8-arquitectura-de-seguridad)
9. [Vista de despliegue y ambientes](#9-vista-de-despliegue-y-ambientes)
10. [Concerns transversales](#10-concerns-transversales)
11. [Registro de decisiones de arquitectura (ADRs)](#11-registro-de-decisiones-de-arquitectura-adrs)
12. [Requisitos no funcionales](#12-requisitos-no-funcionales)
13. [Riesgos y próximos pasos](#13-riesgos-y-próximos-pasos)

---

## 1. Alcance y objetivos

Diseñar la arquitectura de integración del SDK nativo de Visa Accept (v26.03.00) dentro de una app React Native, resolviendo:

1. El **puente nativo** entre React Native y el SDK nativo (iOS/Android).
2. El **servicio de cifrado JWE/JWS** en Spring Boot que alimenta los callbacks del SDK.
3. El **modelo de datos** en SQL Server y la obtención segura del PAN.
4. La **arquitectura de seguridad** (gestión de secretos, tokenización, PCI).
5. Los **flujos de extremo a extremo** (enrolamiento, venta, reembolso).

### Objetivos de calidad (drivers)

| Driver | Meta |
|--------|------|
| Seguridad | Nunca exponer PAN ni secretos en la capa JS; cumplir PCI-DSS; cifrado JWE/JWS obligatorio. |
| Portabilidad | Aislar el SDK nativo tras una interfaz estable para React Native. |
| Mantenibilidad | Actualización anual del SDK sin reescribir la capa JS. |
| Disponibilidad | Degradación controlada en dispositivos no elegibles. |
| Trazabilidad | Correlación de errores (`correlationId`) extremo a extremo. |

---

## 2. Vista de contexto (C4 nivel 1)

```mermaid
flowchart TB
    Seller(["👤 Micro-Vendedor"])
    Buyer(["👤 Comprador"])

    subgraph Device["📱 Dispositivo móvil del vendedor"]
        RNApp["App Banca Móvil<br/>(React Native)"]
        SDK["VA SDK nativo<br/>(iOS / Android)"]
        TTP["App Tap to Pay Ready"]
    end

    subgraph Bank["🏦 Plataforma del Emisor (Banrural)"]
        API["APIs Visa Accept<br/>(Spring Boot)"]
        Core["Core / Sistema de Tarjetas"]
        DB[("SQL Server")]
        Vault["Gestor de Secretos<br/>(Vault / KMS)"]
    end

    Visa["🏢 Red y Backend Visa"]

    Seller --> RNApp
    Buyer -. tarjeta/wallet .-> SDK
    RNApp <--> SDK
    SDK <--> TTP
    SDK <--> Visa
    RNApp <--> API
    SDK -. callbacks vía bridge .-> RNApp
    API --> Core
    API --> DB
    API --> Vault
    API <--> Visa
```

**Responsabilidades:**

- **App React Native:** UX del contenedor, descubrimiento, orquestación del ciclo de vida y del `launch()` del SDK, autenticación del usuario.
- **VA SDK:** UI propia de aceptación, seguridad de dispositivo, NFC, comunicación con la red Visa.
- **APIs Spring Boot:** cifrado/firma JWE-JWS, provisión de Customer Data y PAN Data, gestión del `customerId`.
- **SQL Server:** perfiles de vendedor, referencias de tarjetas elegibles, auditoría. **No** almacena PAN completo.
- **Gestor de Secretos:** custodia de `AppID` y Shared Secrets por ambiente.
- **Red Visa:** tokenización, autorización, liquidación, reglas de riesgo y disputas.

---

## 3. Vista de contenedores y componentes (C4 nivel 2/3)

```mermaid
flowchart LR
    subgraph RN["App React Native"]
        JSLayer["Capa JS<br/>(pantallas, navegación)"]
        VAModule["VisaAcceptModule<br/>(módulo puente)"]
    end

    subgraph Native["Capa Nativa (bridge)"]
        AndroidBridge["Android: VisaAcceptBridge<br/>(Kotlin, VisaAcceptUIFactory)"]
        iOSBridge["iOS: VisaAcceptBridge<br/>(Swift, VisaAcceptUIFactory)"]
        DataProvider["DataProvider nativo<br/>(onRequestEncPayload / onRequestEncPanData)"]
    end

    subgraph SB["Backend Spring Boot"]
        Ctrl["VisaAcceptController<br/>(REST)"]
        EncSvc["EncryptionService<br/>(JWE/JWS - Nimbus)"]
        CardSvc["CardDataService"]
        SellerSvc["SellerService"]
        NonceSvc["NonceVerificationService"]
        KeyProv["KeyProvider<br/>(Vault/KMS)"]
    end

    subgraph Data["Persistencia"]
        DB[("SQL Server")]
        CoreAPI["Core / Sistema de Tarjetas"]
    end

    JSLayer --> VAModule
    VAModule --> AndroidBridge
    VAModule --> iOSBridge
    AndroidBridge --> DataProvider
    iOSBridge --> DataProvider
    DataProvider -->|HTTPS + token| Ctrl
    Ctrl --> NonceSvc --> KeyProv
    Ctrl --> CardSvc
    Ctrl --> SellerSvc
    Ctrl --> EncSvc --> KeyProv
    CardSvc --> CoreAPI
    SellerSvc --> DB
    CardSvc --> DB
```

### 3.1 Componentes del backend

| Componente | Responsabilidad |
|-----------|-----------------|
| `VisaAcceptController` | Endpoints REST para Customer Data y PAN Data cifrados; validación de request. |
| `NonceVerificationService` | Verifica firma del JWS del nonce y su vigencia (`iat`/`exp`). |
| `CardDataService` | Obtiene tarjetas elegibles (SQL Server) y el PAN completo (Core, on-demand, en memoria). |
| `SellerService` | Gestiona `customerId`, estado del vendedor y persistencia en SQL Server. |
| `EncryptionService` | Construye el JWE (A256GCMKW/A256GCM) y firma el JWS (HS256) con Nimbus JOSE. |
| `KeyProvider` | Recupera Shared Secrets y `AppID` desde el gestor de secretos según ambiente. |

---

## 4. Diseño del puente React Native ↔ SDK nativo (decisión central)

El SDK es nativo y **gestiona su propia UI**. La estrategia es un **Native Module + (opcionalmente) Native UI host**, exponiendo a JS una API mínima e imperativa.

### 4.1 API expuesta a JavaScript

```typescript
// VisaAcceptModule (TypeScript)
interface VisaAcceptModule {
  checkEligibility(config: LaunchConfig): Promise<EligibilityResult>;
  launch(config: LaunchConfig): Promise<void>;   // abre la UI nativa del SDK
  logout(): Promise<void>;
  getSellerStatus(): Promise<SellerStatus>;
}

interface LaunchConfig {
  appId: string;
  environment: 'Sandbox' | 'Production';
  locale: string;      // definido en Onboarding Form
  timeZoneId: string;
  customerId: string;
  backendAuthToken: string;  // token de sesión para que el bridge llame al backend
}
```

Eventos emitidos hacia JS (vía `DeviceEventEmitter` / `NativeEventEmitter`):

- `onSellerStatusChanged(status)`
- `onError({ code, correlationId })`
- `onCorrelationIdGenerated(correlationId)`

### 4.2 Decisión clave: el `dataProvider` vive en la capa NATIVA, no en JS

Los callbacks `onRequestEncPayload` y `onRequestEncPanData` deben devolver un `String` (en Android de forma síncrona). Enrutarlos a JS y de vuelta introduce asincronía y **expondría payloads sensibles a la capa JavaScript**. Por ello:

> **ADR-001:** El `DataProvider` se implementa en la capa nativa (Kotlin/Swift). Ante cada callback, el bridge llama **directamente** al backend Spring Boot (HTTPS con `backendAuthToken`), obtiene el JWE/JWS y lo retorna al SDK. La capa JS nunca ve el nonce, el PAN ni los payloads cifrados.

Ventajas: evita el problema de sincronía del bridge en Android, minimiza superficie de exposición (PCI) y mantiene la capa JS delgada.

### 4.3 Consideraciones por plataforma

| Aspecto | Android | iOS |
|---------|---------|-----|
| Empaquetado | `.aar` en `libs/`, dependencias Gradle, ProGuard/R8 rules `com.visa.**`. | `.xcframework` con "Embed & Sign". |
| Instancia única | Registrar `VisaAcceptApplicationObserver` en `ProcessLifecycleOwner`; una sola instancia. | Una sola instancia; init costoso. |
| Compat SO | `overrideLibrary` + check `SDK_INT >= S` en runtime. | `if #available(iOS 17.4, *)`. |
| Callback | `onRequestEncPanData` retorna `String` (síncrono → llamada bloqueante en hilo de fondo). | `async -> String` (encaja con async/await). |

---

## 5. Diagramas de secuencia

### 5.1 Inicialización y verificación de elegibilidad

```mermaid
sequenceDiagram
    participant JS as App RN (JS)
    participant BR as Bridge nativo
    participant SDK as VA SDK
    participant API as Backend SB

    JS->>API: Autenticación / obtener customerId + authToken
    API-->>JS: customerId, authToken
    JS->>BR: checkEligibility(config)
    BR->>SDK: createInstance() + checkEligibility()
    SDK-->>BR: eligibilityFailures (vacío / VA_ERROR_8XX)
    alt No elegible
        BR-->>JS: EligibilityResult(no elegible)
        JS->>JS: Ocultar/deshabilitar feature
    else Elegible
        BR-->>JS: EligibilityResult(ok)
        JS->>BR: launch(config)
        BR->>SDK: instance.launch()
        SDK->>SDK: Muestra UI nativa
    end
```

### 5.2 Provisión de Customer Data cifrada (`onRequestEncPayload`)

```mermaid
sequenceDiagram
    participant SDK as VA SDK
    participant BR as DataProvider nativo
    participant API as VisaAcceptController
    participant N as NonceVerificationService
    participant C as CardDataService
    participant E as EncryptionService
    participant K as KeyProvider

    SDK->>BR: onRequestEncPayload(signedNonce)
    BR->>API: POST /customer-data {signedNonce} + authToken
    API->>N: verificar firma + vigencia (iat/exp)
    N->>K: getSignatureSecret(env)
    K-->>N: signatureSecret
    N-->>API: nonce válido, payload extraído
    API->>C: getEligibleCards(customerId)
    C-->>API: cards[] (KYB, prefix, last4, type, id)
    API->>E: crear JWE + firmar JWS(customerData)
    E->>K: getEncryptionSecret(env) / getSignatureSecret(env)
    K-->>E: secrets
    E-->>API: JWS final
    API-->>BR: { encryptedPayload }
    BR-->>SDK: String (JWS)
```

### 5.3 Provisión de PAN Data cifrada (`onRequestEncPanData`)

```mermaid
sequenceDiagram
    participant SDK as VA SDK
    participant BR as DataProvider nativo
    participant API as VisaAcceptController
    participant N as NonceVerificationService
    participant C as CardDataService
    participant Core as Core / Sist. Tarjetas
    participant E as EncryptionService

    SDK->>BR: onRequestEncPanData(signedNonce, selectedPanId)
    BR->>API: POST /pan-data {signedNonce, selectedPanId} + authToken
    API->>N: verificar nonce (firma + vigencia)
    N-->>API: nonce válido
    API->>C: getPanData(customerId, selectedPanId)
    C->>Core: consultar PAN completo (on-demand, en memoria)
    Core-->>C: accountNumber, exp, brand, type
    C-->>API: panData (sin persistir)
    API->>E: crear JWE + firmar JWS(panData)
    E-->>API: JWS final
    API-->>BR: { encryptedPayload }
    BR-->>SDK: String (JWS)
    Note over API,Core: El PAN nunca se persiste en SQL Server (PCI-DSS)
```

### 5.4 Venta Tap to Pay

```mermaid
sequenceDiagram
    participant Seller as Vendedor
    participant SDK as VA SDK
    participant Buyer as Comprador
    participant Visa as Red Visa
    participant BR as Bridge
    participant JS as App RN

    Seller->>SDK: Ingresa monto + ítem
    SDK->>SDK: Activa pantalla tap (30s)
    Buyer->>SDK: Acerca tarjeta / wallet (NFC)
    SDK->>Visa: Autorización
    Visa-->>SDK: Aprobada / Declinada
    alt Aprobada
        SDK->>SDK: Confirmación + animación de marca
        SDK->>Buyer: Oferta de recibo (email/SMS)
    else Error (70X)
        SDK->>Seller: Prompt de reintento
    end
    SDK->>BR: onSellerStatusChanged / onCorrelationIdGenerated
    BR->>JS: emit evento
```

---

## 6. Modelo de datos (SQL Server)

> Principio: **no persistir PAN completo**. Solo referencias mínimas y datos operativos. El PAN se obtiene on-demand del Core.

```mermaid
erDiagram
    SELLER ||--o{ ELIGIBLE_CARD : "tiene"
    SELLER ||--o{ SELLER_STATUS_HISTORY : "registra"
    SELLER ||--o{ VA_AUDIT_LOG : "genera"

    SELLER {
        bigint SellerId PK
        varchar CustomerId UK "1-50, ID único Visa"
        nvarchar SellerNameTag "hasta 30 chars"
        varchar Status "notRegistered/active/suspended/closed"
        varchar SubStatus "newSeller/existingSeller/fraud/dispute"
        datetime EnrollmentDate
        datetime DeactivationDate "nullable, purga a 30 días"
        varchar CoreCustomerRef "vínculo al core bancario"
    }

    ELIGIBLE_CARD {
        bigint CardId PK
        bigint SellerId FK
        varchar CardExternalId UK "id/panId enviado al SDK"
        varchar CardPrefix "4-16 dígitos, BIN"
        varchar Last4 "4 dígitos"
        varchar CardType "Debit/Prepaid"
        varchar CardBrand "Visa"
        bit KYB
        varchar Status "eligible/replaced/invalid"
        varchar CoreCardRef "referencia al core (no PAN)"
    }

    SELLER_STATUS_HISTORY {
        bigint HistoryId PK
        bigint SellerId FK
        varchar FromStatus
        varchar ToStatus
        datetime ChangedAt
    }

    VA_AUDIT_LOG {
        bigint LogId PK
        bigint SellerId FK
        varchar CorrelationId
        varchar ErrorCode "VA_ERROR_XXX"
        varchar Operation "customer-data/pan-data/launch"
        datetime CreatedAt
    }
```

**Notas de diseño de datos:**

- `CardExternalId` corresponde al `id` en Customer Data y al `panId` en PAN Data (deben coincidir).
- `CoreCardRef`/`CoreCustomerRef` son punteros al sistema de tarjetas; el PAN se resuelve en tiempo de ejecución.
- `DeactivationDate` soporta la política de purga a 30 días tras el cierre de cuenta.
- `VA_AUDIT_LOG` habilita el soporte con Visa mediante `correlationId` (no se registran datos sensibles).

---

## 7. Diseño de APIs (Backend Spring Boot)

Endpoints internos consumidos **solo por el bridge nativo** (no expuestos a la capa JS). Autenticación por token de sesión y mTLS recomendado.

| Método | Endpoint | Entrada | Salida | Descripción |
|--------|----------|---------|--------|-------------|
| POST | `/api/visa-accept/customer-data` | `{ signedNonce }` + auth | `{ encryptedPayload }` | Genera Customer Data cifrada (lista de tarjetas + customerId + nonce). |
| POST | `/api/visa-accept/pan-data` | `{ signedNonce, selectedPanId }` + auth | `{ encryptedPayload }` | Genera PAN Data cifrada de la tarjeta seleccionada. |
| GET | `/api/visa-accept/seller/{customerId}` | auth | `{ status, cards[] }` | Estado del vendedor y credenciales elegibles. |
| POST | `/api/visa-accept/seller` | `{ customerId, sellerNameTag }` | `201` | Persiste vendedor tras enrolamiento exitoso. |

**Contrato de payloads (referencia):**

- Customer Data: `{ cards:[{KYB, cardBrand, cardPrefix, cardType, id, last4digits}], customerId, nonce }`
- PAN Data: `{ accountNumber, cardBrand, cardType, expirationMonth, expirationYear, last4, nonce, panId }`

El backend valida que **todos los campos requeridos estén presentes y no vacíos** antes de cifrar (ver R-CRY / R-DAT en `requisitos.md`).

---

## 8. Arquitectura de seguridad

```mermaid
flowchart TB
    subgraph Trust1["Zona no confiable (dispositivo)"]
        JS["Capa JS<br/>(sin secretos, sin PAN)"]
        SDKn["VA SDK"]
    end
    subgraph Trust2["Zona confiable (backend emisor)"]
        API["APIs SB"]
        Vault["Gestor de Secretos<br/>AppID + Shared Secrets<br/>(Sandbox / Production)"]
        Core["Core de Tarjetas"]
    end
    JS -. sin datos sensibles .-> API
    SDKn -. JWS/JWE .-> API
    API --> Vault
    API --> Core
```

| Control | Diseño |
|---------|--------|
| Gestión de secretos | `AppID`, Signature Secret y Encryption Secret en Vault/KMS, separados por ambiente. Nunca en el binario ni en JS. |
| Rotación | Procedimiento de rotación de Shared Secrets ≥ cada 3 años, coordinado con Visa (impacto en producción). |
| Cifrado | JWE `A256GCMKW`/`A256GCM` + JWS `HS256` (Nimbus JOSE). Texto plano prohibido. |
| Nonce | Validación de firma y vigencia (`iat`/`exp`, recomendado 5–8 min, máx 42). |
| PCI-DSS | PAN nunca persistido; resuelto en memoria; endpoints con mTLS + token; logs sin datos sensibles. |
| Integridad de dispositivo | `checkEligibility()`; bloqueo en root/jailbreak/hook/tamper (VA_ERROR_10X/8XX). |
| Ofuscación | ProGuard/R8 en Android; se recomienda ofuscar el código de la app anfitriona. |

---

## 9. Vista de despliegue y ambientes

```mermaid
flowchart LR
    subgraph Dev["Distribución de apps"]
        TF["TestFlight (iOS)"]
        GB["Google Beta (Android)"]
    end
    subgraph Envs["Ambientes Visa"]
        Sandbox["Sandbox<br/>(Shared Secrets test)"]
        Prod["Production<br/>(Shared Secrets prod)"]
    end
    App["App RN + SDK<br/>(mismos binarios)"]
    App -->|environment=Sandbox| Sandbox
    App -->|environment=Production| Prod
    TF --> App
    GB --> App
```

- **Mismos binarios** del SDK para ambos ambientes; el ambiente se selecciona en `LaunchConfig` (case-sensitive).
- Distribución **solo** vía TestFlight/Google Beta (no side-loading).
- Coordinar allowlisting de `AppID`/dispositivos con Visa durante pruebas.

---

## 10. Concerns transversales

| Concern | Diseño |
|---------|--------|
| Manejo de errores | Mapear `VA_ERROR_XXX` a acciones UX; los 8XX deshabilitan el feature; propagar `correlationId` a `VA_AUDIT_LOG`. |
| Observabilidad | El SDK no emite logs de debug; capturar `correlationId` y errores en backend para soporte con Visa. |
| Degradación | Ocultar el punto de entrada en SO < mínimo, sin NFC o dispositivo no elegible. |
| Versionado | Plan de actualización anual del SDK; el bridge aísla cambios de la capa JS. |
| Localización | `locale` y `timeZoneId` provienen del Onboarding Form / perfil. |
| Tamaño de app (Android) | Evaluar Dynamic Feature Module si se supera el límite de Google Play. |

---

## 11. Registro de decisiones de arquitectura (ADRs)

| ID | Decisión | Justificación |
|----|----------|---------------|
| ADR-001 | El `DataProvider` (callbacks de cifrado) se implementa en la capa nativa y llama directo al backend. | Evita asincronía del bridge en Android y no expone PAN/nonce/JWE a JS (PCI). |
| ADR-002 | No persistir PAN completo en SQL Server; resolverlo on-demand desde el Core. | Reduce alcance PCI-DSS y superficie de riesgo. |
| ADR-003 | Una única instancia del SDK gestionada por el bridge. | Recomendación de rendimiento de Visa (init + login costosos). |
| ADR-004 | Secretos y `AppID` en Vault/KMS separados por ambiente; nunca en cliente. | Requisito de seguridad y de rotación de secretos. |
| ADR-005 | Bridge como capa de aislamiento entre RN y SDK. | Permite actualizar el SDK anualmente sin tocar la capa JS. |
| ADR-006 | Endpoints de cifrado consumidos solo por el bridge (no por JS), con mTLS + token. | Minimiza superficie expuesta y refuerza confianza servidor-a-servidor. |

---

## 12. Requisitos no funcionales

| NFR | Objetivo de diseño |
|-----|--------------------|
| Rendimiento | Instancia única del SDK; endpoints de cifrado de baja latencia (dentro de la ventana de vigencia del nonce). |
| Seguridad | PCI-DSS, cifrado JWE/JWS, gestión de secretos, integridad de dispositivo. |
| Disponibilidad | Degradación controlada; manejo explícito de errores 4XX/5XX/6XX/7XX/8XX. |
| Mantenibilidad | Aislamiento del SDK tras el bridge; ADRs documentados. |
| Portabilidad | Paridad funcional iOS/Android en la API expuesta a JS. |
| Cumplimiento | Confidencialidad del material Visa; políticas de retención (purga 30 días). |

---

## 13. Riesgos y próximos pasos

**Riesgos:**

1. La sincronía del callback en Android exige llamadas bloqueantes en hilo de fondo bien gestionadas (timeouts vs. ventana del nonce).
2. Actualización anual del SDK puede introducir cambios de firma/dependencias.
3. Dependencia de Google Play Services (no soportado en ciertos dispositivos Huawei).

**Próximos pasos sugeridos:**

- Especificar el contrato detallado del bridge (TypeScript + interfaces nativas) y una PoC del flujo `onRequestEncPanData`.
- Detallar el esquema físico SQL Server (índices, retención) y el contrato con el Core para resolución de PAN.
- Diseñar el runbook de rotación de Shared Secrets y el plan de certificación con Visa (Test Plan).
