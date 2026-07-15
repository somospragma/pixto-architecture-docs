# Requisitos y Restricciones para la Integración de Visa Accept

> Documento base de análisis previo a la implementación.
> Consolida los requerimientos, prerrequisitos y restricciones descritos en la documentación oficial de Visa Accept que deben considerarse **antes** de iniciar el diseño técnico y de arquitectura de la integración.

---

## Control de Cambios

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 2026-07-13 | Arquitectura Banrural | Versión inicial. Consolidación de requisitos y restricciones de la documentación de Visa Accept (Guía Técnica SDK 26.03.00 y Guía UX/UI v1.0). |

---

## Índice de Contenidos

1. [Contexto y alcance](#1-contexto-y-alcance)
2. [Requisitos contractuales y de programa (previos al desarrollo)](#2-requisitos-contractuales-y-de-programa-previos-al-desarrollo)
3. [Compatibilidad de plataforma y versiones](#3-compatibilidad-de-plataforma-y-versiones)
4. [Elegibilidad y seguridad del dispositivo](#4-elegibilidad-y-seguridad-del-dispositivo)
5. [Requisitos del backend (Java + Spring Boot): cifrado de mensajes](#5-requisitos-del-backend-java--spring-boot-cifrado-de-mensajes)
6. [Modelo de datos y responsabilidades (impacto en SQL Server)](#6-modelo-de-datos-y-responsabilidades-impacto-en-sql-server)
7. [Configuración de inicialización del SDK](#7-configuración-de-inicialización-del-sdk)
8. [Flujo de enrolamiento y ciclo de vida del vendedor](#8-flujo-de-enrolamiento-y-ciclo-de-vida-del-vendedor)
9. [Requisitos de UI/UX y marca](#9-requisitos-de-uiux-y-marca)
10. [Pruebas y certificación](#10-pruebas-y-certificación)
11. [Manejo de errores (Response Handling)](#11-manejo-de-errores-response-handling)
12. [Requisitos operativos y de mantenimiento](#12-requisitos-operativos-y-de-mantenimiento)
13. [Resumen de riesgos y decisiones arquitectónicas a resolver](#13-resumen-de-riesgos-y-decisiones-arquitectónicas-a-resolver)

---

## 1. Contexto y alcance

Este documento resume las restricciones aplicables a la integración del producto **Visa Accept** (SDK de aceptación de pagos para micro-vendedores) dentro del siguiente stack objetivo:

- **App móvil:** React Native (iOS + Android).
- **Backend:** APIs en Java + Spring Boot.
- **Base de datos:** SQL Server.

Fuentes analizadas (carpeta `docs/`):

- `VisaAccept-26.03.00-Technical Implementation Guide 1.pdf` — Guía de Implementación Técnica, Release 3.1 (efectiva 21-abr-2026), SDK versión **26.03.00**.
- `Visa Accept UX_UI Guide_V1.0.pptx` — Guía de UX/UI, Versión 1.0 (junio 2025).

> **Nota de confidencialidad:** la documentación de Visa es material confidencial y sujeto a las Visa Rules y al acuerdo de piloto. Su uso y distribución están restringidos a participantes autorizados del programa. Contenido reformulado para cumplir con las restricciones de licenciamiento.

### Sobre qué es Visa Accept

Es una solución de aceptación de pagos presenciales que convierte el dispositivo móvil del vendedor en una terminal (Tap to Pay) y habilita "Pay by Link". Permite a micro-vendedores aceptar pagos con tarjetas Visa de débito y prepago, con liquidación casi en tiempo real hacia su cuenta bancaria. La aceptación está limitada en monto y número de transacciones mediante controles del programa, y ofrece dos niveles: Basic y Premium.

---

## 2. Requisitos contractuales y de programa (previos al desarrollo)

| # | Requisito | Detalle |
|---|-----------|---------|
| R-PROG-01 | Acuerdo de participación | Debe existir el acuerdo de participación en el producto/piloto Visa **antes** de iniciar el proyecto. |
| R-PROG-02 | Implementation Manager | Visa asigna un Implementation Manager como punto de contacto único; coordina el proyecto y la configuración. |
| R-PROG-03 | Onboarding Form | Completar el "Visa Onboarding Form" con datos de la entidad, rangos de BIN, enlaces de T&C, enlaces KYC/KYB, enlaces de "graduación", umbrales del vendedor y parámetros de riesgo. |
| R-PROG-04 | Sponsorship de BIN | Si un socio de canal/procesador actúa en nombre de un emisor Visa, se requiere acuerdo firmado de sponsorship de BIN. |
| R-PROG-05 | Duración estimada | Visa estima 3–4 meses desde el kickoff hasta el go-live (dependiente de recursos y alcance). |
| R-PROG-06 | Documentación relacionada | Considerar además: Service Description Guide, UI/UX Guide, Onboarding Form y Visa Test Plan. |

---

## 3. Compatibilidad de plataforma y versiones

### 3.1 Restricción crítica para React Native

- **El SDK de Visa Accept es nativo.** Solo se distribuye para **iOS y Android nativos**:
  - iOS: `VisaAccept.xcframework`, `ThinClient.xcframework`, `VisaSensoryBranding.xcframework`.
  - Android: `VisaAccept-26.03.00.aar`, `kic-sdk-connector-25.06.10.aar`, `VisaSensoryBranding-2.3.0.aar`.
- No existe SDK ni binding oficial para React Native. **Se requerirá desarrollar un módulo nativo / puente (bridge) propio** por cada plataforma para exponer la interfaz del SDK a la capa JavaScript de React Native. Este es el principal reto arquitectónico a resolver.
- El SDK gestiona su propia UI (pantallas del flujo de venta/enrolamiento), lo que condiciona cómo se orquesta la navegación desde React Native.

### 3.2 Versiones mínimas de SO

| Plataforma | Requisito |
|-----------|-----------|
| Android | Android 12.0 (Snow Cone), **API 31**, con nivel de parche 5-mayo-2022. En dispositivos con versión inferior a Android 12 se debe **deshabilitar la funcionalidad del SDK** en la app. |
| iOS | Las APIs públicas del SDK requieren **iOS 17.4** o superior. El deployment target mínimo puede ser iOS 14.0 (para poder incluir el SDK), pero en iOS 14.0–17.3.x se debe **deshabilitar la funcionalidad**. |

### 3.3 Herramientas de build (Android)

- Gradle 8.13+ recomendado; plugin Android Gradle 8.11.1; Kotlin 2.2.21.
- `compileSdk 35`, `minSdk 31` (para el SDK); `android.useAndroidX=true` y `android.enableJetifier=true`.
- Numerosas dependencias open-source obligatorias (Jetpack Compose, Room, Lifecycle, Nimbus JOSE JWT, BouncyCastle, OkHttp, Play Integrity, ZXing, etc.).
- Reglas específicas de **ProGuard/R8** si se usa ofuscación (mantener clases `com.visa.**`, BouncyCastle, Room, Kotlin metadata, etc.).
- Para soportar dispositivos por debajo de Android 12 sin romper la instalación: usar `tools:overrideLibrary` en el `AndroidManifest.xml` + checks de runtime (`Build.VERSION.SDK_INT >= S`).
- Si la app excede el tamaño máximo de Google Play, considerar **Dynamic Feature Module** para entregar el SDK on-demand.

### 3.4 Herramientas de build (iOS)

- Xcode 26.0.1 o superior; Swift 5.
- Los tres `.xcframework` deben incluirse con la opción **"Embed & Sign"**.

---

## 4. Elegibilidad y seguridad del dispositivo

| # | Requisito | Detalle |
|---|-----------|---------|
| R-SEC-01 | Dispositivos no elegibles | El SDK **no opera** en dispositivos con root, jailbreak, hooking o depuración habilitada. La inicialización falla por diseño (`VA_ERROR_102/103/104`). |
| R-SEC-02 | Verificación previa | Se recomienda invocar `checkEligibility()` antes de `launch()` y evaluar los errores tipo `VA_ERROR_8XX`. |
| R-SEC-03 | Hardware del dispositivo | Requiere Hardware Keystore, controlador NFC (solo contactless), capacidad de cifrado ECC y seguridad de dispositivo elegible. |
| R-SEC-04 | Emuladores | Android: **no soporta emulador**, solo dispositivo real. iOS: el simulador sirve para pruebas de UI/integración, pero la funcionalidad de pago **requiere dispositivo real**. |
| R-SEC-05 | Google Play Services | En Android se requiere una versión estándar y vigente de Google Play Services. No funciona en ciertos dispositivos Huawei sin servicios de Google. |
| R-SEC-06 | Ofuscación de la app | El SDK ya está ofuscado y cifrado; Visa recomienda ofuscar y cifrar también el código fuente de la app anfitriona. |
| R-SEC-07 | Sin persistencia | El SDK **nunca persiste** datos del cliente/tarjetahabiente. Las credenciales nunca se almacenan; Visa tokeniza y mantiene solo el token. |
| R-SEC-08 | Logout | Al cerrar sesión del vendedor en la app, se debe llamar `logout()` para limpiar la caché en memoria. El SDK **no soporta múltiples cuentas de vendedor**. |
| R-SEC-09 | Sin logs de debug | El SDK no imprime logs de depuración en consola; el diagnóstico se basa en `VisaAcceptError` y el `correlationId`. |
| R-SEC-10 | Modo claro | El SDK **solo soporta light mode**. Dark mode no está disponible en iOS ni Android. |

---

## 5. Requisitos del backend (Java + Spring Boot): cifrado de mensajes

Esta es la mayor responsabilidad de implementación del lado del backend. **El texto plano no está soportado en ningún ambiente Visa.**

### 5.1 Endpoints requeridos

El servicio backend debe exponer endpoint(s) que devuelvan la información de la tarjeta **cifrada y firmada**, alineados con las interfaces actuales de la app. Estos alimentan dos callbacks del SDK:

- `onRequestEncPayload(signedNonce)` → **Customer Data** (información no de pago: lista de tarjetas registradas, `customerId`, `nonce`). Se dispara durante el onboarding de nuevo vendedor y el login de vendedor existente.
- `onRequestEncPanData(signedNonce, selectedPanId)` → **PAN Data** (PAN completo de la tarjeta seleccionada). Se dispara durante el enrolamiento de tarjeta o al reemplazar una tarjeta inválida.

### 5.2 Llaves y algoritmos

| # | Requisito | Detalle |
|---|-----------|---------|
| R-CRY-01 | Access Keys | Visa provee: `AppID` (mismo para test y prod), `Signature Secret` y `Encryption Secret` (**valores separados** para Sandbox y Production). |
| R-CRY-02 | Rotación de secretos | Los Shared Secrets deben rotarse **al menos cada 3 años** como parte de un proyecto de actualización planificado (implica actualización de configuración y coordinación por posible impacto en producción). |
| R-CRY-03 | Nonce firmado (JWS) | Entrada: nonce firmado que provee el SDK. JWS con `alg: HS256`, claims `iat` y `exp`. Expiración recomendada 5–8 min, **máx 42 min**. Verificar vigencia comparando `iat`/`exp` con la hora actual (no asumir tiempos fijos). |
| R-CRY-04 | Cifrado (JWE) | Payload cifrado en JWE con `alg: A256GCMKW` (key wrapping) y `enc: A256GCM`. CEK aleatoria de 256 bits envuelta con el Encryption Shared Secret. |
| R-CRY-05 | Firma del JWE | La serialización compacta del JWE debe firmarse como JWS con el Signature Shared Secret; ese JWS es el payload final entregado al SDK. |
| R-CRY-06 | Librería sugerida | Visa provee utilidad Java de referencia basada en **Nimbus JOSE + JWT** para operaciones JWE/JWS. |
| R-CRY-07 | Evolución del cifrado | Visa se reserva el derecho de cambiar/mejorar los métodos de cifrado en futuras versiones del SDK. |

### 5.3 Flujo que debe ejecutar el endpoint del cliente

1. Verificar la firma del JWS del nonce firmado (con Signature Shared Secret).
2. Verificar que el nonce esté activo (comparar `iat`/`exp` con hora actual).
3. Extraer el payload del nonce y usarlo en el campo `nonce` del payload de tarjeta.
4. Obtener la información de tarjeta desde la BD/API (incluyendo `source` cuando aplique a clientes Multi-Use/Channel Partner).
5. Verificar que **todos los campos requeridos estén presentes** (no pueden ir vacíos).
6. Cifrar el mensaje en formato JWE con Encryption Shared Secret.
7. Firmar el JWE como JWS con Signature Shared Secret y devolverlo.

---

## 6. Modelo de datos y responsabilidades (impacto en SQL Server)

### 6.1 Customer Data (payload)

Campos requeridos por tarjeta en el arreglo `cards`:

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `KYB` | Boolean | Sí | Indica si el compliance Know Your Business está verificado. |
| `cardBrand` | Enum | Sí | Marca de red. Actualmente **solo Visa**. |
| `cardPrefix` | String (4–16) | Sí | Primeros 4–16 dígitos del PAN; la cantidad exacta debe corresponder al rango de BIN configurado en el Onboarding Form. |
| `cardType` | Enum | Sí | `Prepaid` o `Debit`. |
| `id` | String (1–50) | Sí | ID único de la tarjeta en el sistema del cliente; el SDK lo usa como `selectedPanId`. |
| `last4digits` | String (4) | Sí | Últimos 4 dígitos del PAN. |

Campos a nivel raíz: `customerId` (String 1–50) y `nonce` (String 64).

### 6.2 PAN Data (payload)

`accountNumber` (16), `cardBrand` (Visa), `cardType` (Debit/Prepaid), `expirationMonth` (2), `expirationYear` (4), `last4` (4), `nonce` (64), `panId` (1–50, coincide con `id` de Customer Data). **Todos requeridos.**

### 6.3 Responsabilidades de datos del cliente

| # | Requisito | Detalle |
|---|-----------|---------|
| R-DAT-01 | Disponibilidad de datos de tarjeta | Revisar dónde residen los datos de cuenta/tarjeta y cómo exponerlos de forma segura para uso del SDK. |
| R-DAT-02 | Customer ID | Definir cómo crear/reusar un `customerId` único por vendedor; se almacena y se usa en cada inicialización del SDK. Visa lo captura en el enrolamiento para vincularlo al perfil del vendedor (evitar conflictos es crítico). |
| R-DAT-03 | Persistencia del Customer ID | Almacenar el `customerId` en el backend del emisor tras un enrolamiento exitoso; se reutiliza en los flujos de "Existing Seller". |
| R-DAT-04 | Credenciales elegibles | El emisor es responsable de proveer y entregar la lista de credenciales elegibles durante la inicialización del SDK. |
| R-DAT-05 | Estado KYB | El cliente debe determinar la fuente del estado KYB por cuenta elegible (requisito específico de mercado). |
| R-DAT-06 | Datos completos | Todos los datos requeridos deben estar presentes y no vacíos antes de iniciar cualquier prueba de feature. |

---

## 7. Configuración de inicialización del SDK

El SDK se inicializa con un `LaunchRequest` que incluye:

- `appId` (registrado en Visa Developer Portal).
- `environment`: `VisaAcceptEnvironment.Sandbox` o `VisaAcceptEnvironment.Production` (**case-sensitive**; mismos binarios para ambos ambientes).
- `locale` (definido en el Onboarding Form).
- `timeZoneId` / `timeZone`.
- `otherInfo` (opcional).

Consideraciones:

- Se recomienda **una sola instancia** del SDK en la app (cada nueva instancia repite init + login, añadiendo latencia).
- En Android, registrar `VisaAcceptApplicationObserver` con `ProcessLifecycleOwner` para que el SDK conozca el estado foreground/background.
- Callbacks del listener: `onSellerStatusChanged` (usar este), `onSellerRegistered` (**deprecado**), `onError`, `onCorrelationIdGenerated`.

---

## 8. Flujo de enrolamiento y ciclo de vida del vendedor

- El flujo de **nuevo vendedor** se dispara automáticamente cuando el `customerId` no existe en el backend de Visa.
- El enrolamiento incluye: selección de credencial elegible, KYB (mercados específicos), aceptación de T&C (URL independiente configurada), creación de "Seller Name Tag" (hasta 30 caracteres alfanuméricos con restricciones de caracteres especiales) y descarga de la app de soporte "Tap to Pay Ready".
- Estados de vendedor a manejar (`onSellerStatusChanged`): `notRegistered`, `active(newSeller)`, `active(existingSeller)`, `suspendedFraud`, `suspendedDispute`, `suspendedPendingClosure(finalCleanupDate)`, `closed`.
- Cierre de cuenta: los datos se borran a los 30 días; la cuenta puede reabrirse reutilizando el mismo `customerId`.
- Gestión de tarjeta: manejar reemplazo de tarjeta (nueva tarjeta disponible / tarjeta no válida) con enlaces de soporte configurados.

---

## 9. Requisitos de UI/UX y marca

| # | Requisito | Detalle |
|---|-----------|---------|
| R-UX-01 | Descubrimiento | Ubicar puntos de acceso claros y no branded en la app; las ubicaciones se revisan con Visa como parte de la certificación de implementación. |
| R-UX-02 | Personalización permitida | El SDK permite personalizar: familia de fuente, color del botón primario y forma del botón (round/square/pill). El color primario por defecto es `#1434CB`. |
| R-UX-03 | Lenguaje del programa | Usar el lenguaje definido por el programa para consistencia. |
| R-UX-04 | Branding Visa | `VisaSensoryBranding` es dependencia obligatoria (activos de marca Visa). |
| R-UX-05 | Recibos y Pay by Link | Soportar experiencias de recibo por email/SMS y flujos de Pay by Link (QR/enlace) según diseños de la guía UX. |
| R-UX-06 | NFC en tiempo de venta | Detección automática de NFC; solicitar habilitarlo si está desactivado. |

---

## 10. Pruebas y certificación

| # | Requisito | Detalle |
|---|-----------|---------|
| R-TST-01 | Prerrequisitos de prueba | Onboarding completado por Visa (AppID + Shared Secrets), desarrollo de cifrado listo, configuración de features completa, ambiente y secretos correctos seleccionados. |
| R-TST-02 | Beta en producción | Los integradores deben ejecutar pruebas beta en producción para todos los features soportados. |
| R-TST-03 | Distribución de apps de prueba | Usar TestFlight / Google Beta; **no** side-loading. |
| R-TST-04 | Tarjetas de prueba | Visa provee cuentas de prueba (vendedor y comprador) con soporte de tokenización y escenarios positivos/negativos. |
| R-TST-05 | Dispositivos reales | Requerido dispositivo real (no emulador Android). Falla por diseño con root/jailbreak/hook/dev mode. |
| R-TST-06 | Restricciones de prueba | **Prohibido**: pruebas de seguridad/volumen que puedan interrumpir el ambiente, y datos intencionalmente malformados. |
| R-TST-07 | Allowlisting | Coordinar con Visa el posible allowlisting del AppID o de dispositivos de prueba para evitar bloqueos del SDK. |
| R-TST-08 | Validación por Visa | Visa valida los resultados de Sandbox y luego confirma por escrito el paso a producción; tras pruebas en producción, confirma el go-live. |

---

## 11. Manejo de errores (Response Handling)

El SDK devuelve códigos `VA_ERROR_XXX` a través de `onError()` y expone un `correlationId` para soporte. Categorías principales a contemplar en el diseño:

- **1xx** — inicialización, seguridad de dispositivo (root/hook/tamper), versión no soportada.
- **3xx / 4xx** — sesión expirada, fallo de descifrado (secreto inválido/expirado), nonce inválido, límite de intentos, dispositivo ya registrado, nombre ya tomado, gestión de inventario.
- **5xx** — errores internos/estado del SDK.
- **6xx** — CloudPOS / Tap to Pay (NFC deshabilitado, app kernel no instalada, optimización de batería, timeouts, dispositivo/comercio bloqueado).
- **7xx** — límites de negocio (máximo mensual de transacciones/monto, tamaño de transacción excedido, tarjeta no soportada, transacción declinada, reglas de reembolso).
- **8xx** — fallos de elegibilidad que obligan a **deshabilitar toda la funcionalidad del SDK** (keystore no soportado, cifrado no disponible, NFC no disponible, Play Services desactualizado, versión de SO no soportada).

---

## 12. Requisitos operativos y de mantenimiento

| # | Requisito | Detalle |
|---|-----------|---------|
| R-OPS-01 | Actualización de versión | Actualizar el SDK **al menos una vez al año**. Versiones con más de un año desde el último "major release" podrían dejar de soportarse. |
| R-OPS-02 | Distribución del SDK | Se recibe vía email seguro/portal como archivos zip con binarios, release notes y documentación versionada. |
| R-OPS-03 | Cambios de BIN | Altas/cambios/bajas de BIN/Account Ranges tras la implementación inicial requieren un proyecto de implementación y están sujetos a fees. |
| R-OPS-04 | Soporte a clientes | Preparar operaciones de soporte para prerrequisitos de dispositivo y estados de cuenta del vendedor. |
| R-OPS-05 | Umbrales y riesgo | Configurar límites de volumen mensual, tamaño de transacción y parámetros de riesgo (opcional) en el Onboarding Form. |

---

## 13. Resumen de riesgos y decisiones arquitectónicas a resolver

1. **Puente nativo React Native:** definir la estrategia del módulo nativo (iOS/Android) para exponer el SDK a JS, incluyendo el manejo de la UI propia del SDK y el ciclo de vida de una única instancia.
2. **Servicio de cifrado en Spring Boot:** diseñar el/los endpoint(s) JWE/JWS (con Nimbus), gestión segura de Shared Secrets por ambiente y su rotación cada 3 años.
3. **Gestión del `customerId`:** definir su generación/almacenamiento en SQL Server y su vinculación con el perfil del vendedor.
4. **Fuente de credenciales elegibles y estado KYB:** definir el origen de datos y su exposición segura.
5. **Degradación por dispositivo/SO:** lógica para deshabilitar el feature en dispositivos no elegibles (SO < mínimo, sin NFC, root/jailbreak, errores 8xx).
6. **Configuración de programa:** completar Onboarding Form (BINs, umbrales, T&C, KYC/KYB, graduación) y coordinar con el Implementation Manager.
7. **Estrategia de pruebas:** dispositivos reales, distribución vía TestFlight/Google Beta y cumplimiento de las restricciones de testing de Visa.
