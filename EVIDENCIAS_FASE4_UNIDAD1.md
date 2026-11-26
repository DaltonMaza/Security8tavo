# Evidencias Fase 4 — Unidad 1

**Proyecto:** Helios  
**Repositorio:** `DaltonMaza/Security8tavo`  
**Fase:** Análisis Estático SAST y endurecimiento de contenedores Docker  
**Guías de referencia:** APE 01 y APE 02  
**Fecha de ejecución:** 24 de noviembre de 2026  
**Responsables:** [Completar]

> Se separan los análisis ejecutados localmente de los pendientes de credenciales o de ejecución en GitHub. Las capturas y los logs originales se pueden adjuntar en los espacios indicados.

## 1. Alcance y contexto técnico

El repositorio es un monorepo JavaScript con:

| Componente | Tecnología | Ubicación | Uso |
|---|---|---|---|
| Interfaz web | Next.js 15.5.28, React 18, JavaScript/JSX | `code/front-end_PIS6TO` | Aplicación web |
| API | Node.js, Express 4, Mongoose | `code/back-end_PIS6TO` | API HTTP y acceso a MongoDB |
| Simulador | Node.js, Aedes y MQTT.js | `code/simulacion_mqtt` | Herramientas locales de prueba MQTT |

No existían Dockerfiles antes de esta fase. Se prepararon imágenes independientes para la interfaz y la API. El simulador MQTT no se incluye en las imágenes de producción: es una herramienta local y su configuración de ejemplo permite acceso anónimo al broker cuando no se configura autenticación.

### 1.1 SAST aplicado a JavaScript/Node.js

Semgrep con reglas para JavaScript y Node.js puede identificar patrones asociados, entre otros, a:

- Inyección en consultas, comandos y plantillas; uso peligroso de `eval` o APIs dinámicas.
- XSS y manejo inseguro de contenido HTML, especialmente en código de interfaz.
- SSRF, traversal de rutas, redirecciones inseguras y exposición de datos sensibles.
- Uso débil o incorrecto de criptografía, JWT, cookies y funciones de autenticación.
- Configuraciones inseguras, secretos codificados y APIs de Node.js con uso riesgoso.

SAST inspecciona el código sin ejecutar la aplicación. Puede producir falsos positivos o no detectar rutas de ataque cuya peligrosidad depende de configuración, datos reales, autenticación, permisos, dependencias o infraestructura. Tampoco sustituye SCA (`npm audit`), DAST, revisión manual ni pruebas de seguridad. Cada resultado debe validarse en contexto y conservar la evidencia.

Integrar SAST en cada `push` y `pull_request` permite detectar patrones inseguros antes de integrar cambios. En esta configuración, el job falla si Semgrep informa hallazgos bajo las reglas seleccionadas (`--error`) y conserva el reporte SARIF como artefacto. El criterio de bloqueo y las excepciones deben revisarse periódicamente para evitar aceptar falsos positivos sin justificación.

## 2. Ejecución SAST

### 2.1 Ejecución local

Desde la raíz del repositorio, instalar Semgrep en un entorno virtual y ejecutar el análisis legible:

```bash
python3 -m venv .venv-sast
source .venv-sast/bin/activate
python -m pip install --upgrade pip semgrep==1.186.0

semgrep scan --config p/javascript --config p/nodejs .
```

Para guardar un reporte JSON reutilizable:

```bash
semgrep scan \
  --config p/javascript \
  --config p/nodejs \
  --json \
  --output semgrep-report.json \
  .
```

Para producir SARIF con el mismo comportamiento de bloqueo que CI:

```bash
semgrep scan \
  --config p/javascript \
  --config p/nodejs \
  --sarif \
  --output semgrep.sarif \
  --error \
  .
```

El workflow está en [`.github/workflows/sast.yml`](./.github/workflows/sast.yml). Se ejecuta en cada `push` y `pull_request`; el artefacto `semgrep-sarif` contiene el SARIF cuando el análisis lo genera.

### 2.2 Evidencia de ejecución

- **Commit/branch analizado:** [Completar con `git rev-parse --short HEAD` y branch]
- **Versión local de Semgrep:** 1.186.0
- **Fecha/hora:** 24 de noviembre de 2026
- **Resultado local:** 0 hallazgos; 68 reglas ejecutadas sobre 82 archivos JavaScript; análisis completado sin errores.
- **Alcance omitido por Semgrep:** un archivo mayor de 1 MB; el CLI analizó los archivos rastreados por Git.
- **Estado del workflow GitHub Actions:** configurado; pendiente de ejecutar en un `push`/`pull_request`.
- **Enlace al run de GitHub Actions:** [Pegar URL después del push/PR]
- **Reporte local:** se generaron JSON y SARIF durante la validación; el workflow conserva el SARIF como artefacto `semgrep-sarif`.

**Captura de pantalla del workflow y del resultado:**


**Log de terminal (comando y salida):**

```text
$ semgrep scan --config p/javascript --config p/nodejs --json --output semgrep-report.json .
Ran 68 rules on 82 files: 0 findings.
Exit code: 0
```

## 3. Registro y priorización SAST

### 3.1 Matriz de hallazgos

| ID / Regla | Severidad | Ubicación (Archivo:Línea) | Descripción del riesgo | Prioridad (Alta/Media/Baja) | Acción correctiva / Remediación |
|---|---|---|---|---|---|
| [Regla o ID] | [Crítica/Alta/Media/Baja/Info] | [ruta:línea] | [Impacto y condición de explotación] | [Alta/Media/Baja] | [Cambio, prueba y evidencia de cierre] |
| [Regla o ID] | [Crítica/Alta/Media/Baja/Info] | [ruta:línea] | [Impacto y condición de explotación] | [Alta/Media/Baja] | [Cambio, prueba y evidencia de cierre] |

### 3.2 Criterios para priorizar

1. **Alta:** vulnerabilidad confirmada, explotable en una ruta accesible o expuesta, con impacto crítico/alto (por ejemplo, ejecución de código, autenticación/autorización, exposición de secretos o datos, inyección con acceso a datos). Atender primero los hallazgos críticos y los altos con explotación plausible.
2. **Media:** impacto o explotabilidad condicionados por permisos, configuración, interacción adicional o alcance limitado; mitigación planificada con responsable y fecha.
3. **Baja:** impacto limitado, patrón de baja confianza o defensa en profundidad. Registrar la decisión, no descartarlo silenciosamente.

La prioridad no se deriva solo de la severidad de la regla: validar flujo de datos, entrada controlable, barreras existentes, accesibilidad, privilegios y consecuencias. Si se acepta un falso positivo, documentar por qué, evidencia y fecha de revisión.

## 4. Endurecimiento Docker

Se agregaron dos imágenes independientes:

- [Dockerfile de frontend](./code/front-end_PIS6TO/Dockerfile): build multi-stage Next.js, salida `standalone`, imagen `node:22-bookworm-slim`, usuario `node` sin privilegios y puerto `3000`.
- [Dockerfile de API](./code/back-end_PIS6TO/Dockerfile): instalación reproducible con `npm ci --omit=dev`, imagen `node:22-bookworm-slim`, usuario `node` y puerto `3000`.
- Cada contexto tiene su propio `.dockerignore`, que excluye `.git`, dependencias instaladas, archivos `.env`, claves y artefactos de build.

La imagen Debian slim se eligió en vez de Alpine para reducir superficie manteniendo compatibilidad con dependencias nativas de Node.js como `bcrypt`. El runtime actualiza los paquetes Debian durante el build; en esta ejecución `apt-get upgrade` no encontró paquetes que actualizar. El tag de la imagen base se actualiza con el tiempo: para una versión de release se recomienda fijar también el digest validado y mantener un proceso periódico de actualización. Las variables sensibles no se incorporan a la imagen; deben inyectarse en runtime mediante un gestor de secretos.

`NEXT_PUBLIC_URL_API` se incorpora en el build porque Next.js sustituye las variables públicas durante la compilación. Debe ser la URL HTTPS pública de la API, terminar con `/` si los consumidores concatenan rutas, y no contener secretos.

### 4.1 Construcción de imágenes

Ejecutar desde la raíz del repositorio; sustituir el dominio de ejemplo por el endpoint accesible desde el navegador del usuario:

```bash
docker build \
  -f code/back-end_PIS6TO/Dockerfile \
  -t helios-api:phase4 \
  code/back-end_PIS6TO

docker build \
  -f code/front-end_PIS6TO/Dockerfile \
  --build-arg NEXT_PUBLIC_URL_API=https://api.ejemplo.edu/ \
  -t helios-frontend:phase4 \
  code/front-end_PIS6TO
```

La API requiere configuración de runtime para conectarse. No pasar secretos con `ARG` o `ENV` durante el build:

```bash
docker run --rm \
  -e PORT=3000 \
  -e DB_URL='[inyectar desde gestor de secretos]' \
  -e JWT_SECRET='[inyectar desde gestor de secretos]' \
  -e FRONT_URL='https://app.ejemplo.edu' \
  -e MQTT_BROKER_URL='mqtts://broker.ejemplo.edu:8883' \
  -p 127.0.0.1:3001:3000 \
  helios-api:phase4
```

No publicar la API en todas las interfaces salvo que la arquitectura lo requiera; el ejemplo limita el bind local. En producción, configurar red privada, TLS y credenciales reales mediante el orquestador. `EXPOSE` documenta el puerto del proceso, pero no publica por sí solo el puerto del host.

Para iniciar la interfaz localmente:

```bash
docker run --rm -p 127.0.0.1:3000:3000 helios-frontend:phase4
```

### 4.2 Resultado de construcción y prueba de ejecución

| Imagen | Resultado | Digest local | Usuario | Puerto expuesto |
|---|---|---|---|---|
| `helios-api:phase4` | Build correcto; prueba bcrypt de hash/compare correcta | `sha256:1ae92549b481905678490eb11cc381a645dc3fd3066d0de0f0c35fc07298897b` | `node` | `3000/tcp` |
| `helios-frontend:phase4` | Build Next.js correcto; prueba HTTP local devolvió `200` | `sha256:f249ae76f913ab3354a72208e89166a5cd512e6a10a4f3de3b649452168f0868` | `node` | `3000/tcp` |

**Capturas de construcción y prueba funcional:**

## 5. Escaneo de vulnerabilidades de imágenes

### 5.1 Trivy

Una vez instalado Trivy y construidas las dos imágenes:

```bash
trivy image --severity HIGH,CRITICAL helios-api:phase4
trivy image --severity HIGH,CRITICAL helios-frontend:phase4
```

Para hacer que el comando devuelva estado distinto de cero ante hallazgos altos/críticos:

```bash
trivy image --severity HIGH,CRITICAL --exit-code 1 helios-api:phase4
trivy image --severity HIGH,CRITICAL --exit-code 1 helios-frontend:phase4
```

### 5.2 Docker Scout

Con Docker Scout instalado y autenticado donde corresponda:

```bash
docker scout cves helios-api:phase4
docker scout cves helios-frontend:phase4
```

Para filtrar severidad alta/crítica y usar el escaneo como gate:

```bash
docker scout cves --only-severity critical,high --exit-code 1 helios-api:phase4
docker scout cves --only-severity critical,high --exit-code 1 helios-frontend:phase4
```

### 5.3 Resultado de Trivy y ficha de remediación

Trivy 0.76.2 escaneó ambas imágenes el 24 de noviembre de 2026. Los resultados del umbral `HIGH,CRITICAL` son recuentos de entradas de paquetes, no de CVE únicos:

| Imagen | Escaneo inicial | Después de las correcciones |
|---|---:|---:|
| `helios-api:phase4` | 84 altas, 5 críticas | 54 altas, 1 crítica |
| `helios-frontend:phase4` | 70 altas, 7 críticas | 53 altas, 1 crítica |

#### Hallazgo corregido

| Campo | Registro |
|---|---|
| Imagen / digest | API y frontend; ver digests de la sección 4.2 |
| Escáner / versión / fecha | Trivy 0.76.2 / 24-11-2026 |
| Hallazgo | CVE-2025-23061 y CVE-2026-125120 |
| Severidad / paquete afectado | Crítica / Mongoose |
| Ubicación | `/app/node_modules/mongoose` |
| Riesgo y exposición | Avisos de inyección en Mongoose; se debe proteger el procesamiento de consultas y filtros de la aplicación. |
| Corrección aplicada | Mongoose actualizado desde API `8.4.4` / frontend `8.5.1` a `8.24.11`; se actualizaron lockfiles, se reconstruyeron ambas imágenes y se reescaneó. También se actualizaron Next.js `14.2.3` a `15.5.28`, `bcrypt` a `6.0.0` y dependencias compatibles de API (`npm audit fix --omit=dev`). |
| Validación de cierre | Los CVE indicados dejaron de aparecer en el reporte post-remediación de severidad alta/crítica. El build de Next.js y una prueba hash/compare de bcrypt finalizaron correctamente. |
| Evidencia | Reportes Trivy de pre y post-remediación; digests y pruebas funcionales en la sección 4.2. |

#### Hallazgo crítico residual

| Campo | Registro |
|---|---|
| Imagen / digest | Ambas imágenes reconstruidas |
| Escáner / versión / fecha | Trivy 0.76.2 / 24-11-2026 |
| Hallazgo | CVE-2023-45853 |
| Severidad / paquete afectado | Crítica / `zlib1g` |
| Ubicación | Sistema base Debian 12, versión `1:1.2.13.dfsg-1` |
| Riesgo y exposición | Trivy describe un desbordamiento de enteros y heap en `zipOpenNewFileInZip4_6`; la aplicabilidad al uso de la aplicación debe confirmarse. |
| Justificación / acción | Trivy reportó estado `will_not_fix` y no indicó `FixedVersion`; `apt-get upgrade` no encontró paquetes que actualizar. No se considera corregido ni aceptado: verificar la ficha Debian, actualizar la base cuando exista una corrección aplicable y reescanear. |
| Validación | Sigue apareciendo como la única entrada crítica en ambas imágenes. Mantener el gate de release bloqueado hasta revisar y aprobar formalmente este riesgo. |
| Evidencia | JSON post-remediación de Trivy; versión de la base de vulnerabilidades: 24-11-2026. |

Los resultados post-remediación todavía contienen hallazgos altos; deben revisarse y priorizarse antes de cualquier release. En API, la actualización de `bcrypt` eliminó del reporte el hallazgo de `tar` transitivo, y el `npm audit fix --omit=dev` elevó `proxy-addr` a `2.0.8`.

**Registro de ejecución Trivy:**


**Registro de ejecución Docker Scout:**


### 5.4 Estado residual de dependencias

El inventario [`APE1/FASE4/software-supply-chain-auditoria.txt`](./APE1/FASE4/software-supply-chain-auditoria.txt) ya advertía sobre vulnerabilidades de dependencias. En esta fase se corrigieron algunas vulnerabilidades confirmadas en imagen, pero el build de API todavía reportó avisos `npm audit` en dependencias como `xlsx`, `morgan` y `nodemailer`. Estos requieren revisión y remediación independiente; no quedan resueltos por el hardening del contenedor.

**Acciones pendientes:** verificar con Debian el estado de CVE-2023-45853 para `zlib1g`; revisar los hallazgos altos restantes de Trivy; autenticar Docker Scout y comparar sus resultados; conservar los reportes completos post-remediación. No declarar las imágenes libres de vulnerabilidades.

## 6. Conclusiones técnicas

- SAST queda automatizado para cambios de JavaScript/Node.js con Semgrep en `push` y `pull_request`.
- Se proponen imágenes multi-stage de frontend y API, con usuario no root, contexto reducido y puerto mínimo por proceso.
- Semgrep localizó 0 hallazgos con las reglas ejecutadas, pero no sustituye otras pruebas ni cubre el archivo omitido por tamaño.
- Se corrigieron dependencias críticas verificadas por Trivy, pero permanecen hallazgos altos y CVE-2023-45853 por imagen. El resultado actual no es un pase limpio de seguridad.
- Docker Scout aún no se ejecutó por falta de autenticación local; la evidencia final APE debe adjuntar su reporte y la decisión sobre el hallazgo residual de `zlib1g`.

