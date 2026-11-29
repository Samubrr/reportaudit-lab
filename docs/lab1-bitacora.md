# Laboratorio 1 — Bitácora de auditoría de la cadena de suministro

- **Autor/a:** Samuel Bernabéu Ruiz.
- **Repositorio:** https://github.com/Samubrr/reportaudit-lab
- **Sistema operativo y versión de Python usados:** Ubuntu 26.04.1 LTS (WSL2 sobre Windows), Python 3.14.4.

> Completa cada sección en el momento en que la guía te lo pide, no al final.
> Una bitácora escrita "de memoria" al terminar no sirve como evidencia.

---

## Parte B — Auditoría manual (antes de usar ninguna herramienta)

| # | Función o elemento | Referencia | Qué sospechas | Dato de entrada (*source*) | Destino peligroso (*sink*) |
|---|---|---|---|---|---|
| 1 | `buscar_reportes_cliente` | Consulta SQL | Posible inyección SQL | Nombre del cliente recibido en la petición | Ejecución de consultas SQL |
| 2 | `convertir_a_pdf` | Conversión a PDF | Posible inyección de comandos | Nombre del archivo proporcionado | Ejecución de comandos del sistema |
| 3 | `cargar_configuracion` | Carga YAML | Deserialización insegura | Contenido del archivo YAML | `yaml.load()` |
| 4 | `hash_password_legacy` | Hash de contraseñas | Uso de MD5, algoritmo criptográfico débil | Contraseña del usuario | `md5()` |
| 5 | Configuración de credenciales | Clave de API | Credencial almacenada directamente en el código | Valor de `NOTIFICATION_API_KEY` | Uso de la clave para autenticarse en servicios externos |
| 6 | Configuración de credenciales | Contraseña SMTP | Credencial almacenada directamente en el código | Valor de `SMTP_PASSWORD` | Autenticación en el servidor SMTP |

**Impacto en el negocio:**

1. **Inyección SQL:** acceso o modificación no autorizada de información de clientes.
2. **Inyección de comandos:** ejecución de comandos no autorizados en el servidor.
3. **YAML inseguro:** posible ejecución de código malicioso al procesar una configuración manipulada.
4. **MD5:** posibilidad de recuperar contraseñas mediante ataques contra los hashes.
5. **Clave API expuesta:** acceso no autorizado a servicios externos.
6. **Contraseña SMTP expuesta:** acceso indebido a la cuenta de correo utilizada por el sistema.

**Evolución y corrección:** las vulnerabilidades identificadas se corrigieron en el commit `e227372`. Posteriormente, la conversión a PDF recibió dos mejoras adicionales de seguridad en los commits `2d9d579` y `480aa5f`.


---

## Matriz de detección (se completa a lo largo del laboratorio)

Marca ✓ (lo detectó, anotando la regla), ✗ (no lo detectó) o N/A (no aplica). Cuando no exista evidencia suficiente, se indica como «No verificado».

| Hallazgo | Manual (B) | SonarQube for IDE sin conexión (D) | SonarQube for IDE en Connected Mode (E) | SonarQube Cloud (F) | CodeQL (F) | Semgrep (G) | Trivy (K) |
|---|---|---|---|---|---|---|---|
| H1 Inyección SQL en `buscar_reportes_cliente` | ✓ | No verificado | No verificado | No verificado | ✓ `py/sql-injection` | No verificado* | N/A |
| H2 Inyección de comandos en `convertir_a_pdf` | ✓ | No verificado | No verificado | No verificado | ✓ `py/command-line-injection` | No verificado* | N/A |
| H3 Deserialización YAML insegura en `cargar_configuracion` | ✓ | No verificado | No verificado | No verificado | ✗ | No verificado* | N/A |
| H4 Hash MD5 en `hash_password_legacy` | ✓ | No verificado | No verificado | No verificado | ✓ `py/weak-sensitive-data-hashing` | No verificado* | N/A |
| H5 Clave de API escrita en el código | ✓ | No verificado | No verificado | No verificado | ✗ | No verificado* | N/A |
| H6 Contraseña SMTP escrita en el código | ✓ | No verificado | No verificado | No verificado | ✗ | No verificado* | N/A |

**Notas sobre los resultados:**

- **Manual:** los seis hallazgos se identificaron durante la revisión inicial del código.
- **CodeQL:** se encontraron alertas para H1, H2 y H4. No aparecen alertas correspondientes a H3, H5 y H6 en los resultados consultados. También se detectó una alerta adicional de registro de información sensible (`py/clear-text-logging-sensitive-data`), que no corresponde directamente a estos seis hallazgos.
- **Semgrep:** la ejecución realizada sobre el código ya corregido terminó con `Passed`. Esto no permite confirmar si habría detectado los problemas en la versión vulnerable original.
- **Trivy:** se ejecutó con el escáner de vulnerabilidades (`--scanners vuln`), por lo que no se utilizó para detectar estos problemas de código o secretos.
- **SonarQube for IDE y SonarQube Cloud:** no se dispone de resultados verificables para relacionar sus reglas con estos seis hallazgos.

\* No se puede marcar Semgrep como detectado o no detectado porque no tenemos una ejecución documentada sobre la versión vulnerable original.

**Conclusión de la matriz** (Parte K): ¿alguna herramienta lo detectó todo? ¿Qué
te dice eso sobre depender de una sola herramienta?
**Conclusión de la matriz (Parte K):**

Ninguna de las herramientas analizadas detectó por sí sola todos los hallazgos identificados durante la auditoría manual. CodeQL detectó tres de los seis problemas (H1, H2 y H4), mientras que no se dispone de evidencias suficientes para confirmar la detección de los restantes por las demás herramientas.

Esto demuestra que no es recomendable depender de una única herramienta de análisis de seguridad. Cada herramienta tiene un alcance y unas capacidades diferentes, por lo que es necesario combinar análisis estático, análisis de dependencias, detección de secretos y revisión manual para obtener una evaluación más completa de la seguridad del proyecto.

---

## Parte J — SBOM: el iceberg medido

| Dato | Valor |
|---|---|
| Dependencias directas (`requirements.in`) | 2: Flask y PyYAML |
| Componentes Python en el SBOM | 8 bibliotecas: blinker 1.9.0, click 8.1.7, flask 3.1.3, itsdangerous 2.2.0, jinja2 3.1.6, markupsafe 3.0.3, pyyaml 6.0.3 y werkzeug 3.1.9 |
| Otros componentes que aparezcan en el SBOM (si los hay) y de dónde salen | 10 componentes correspondientes a acciones de GitHub Actions utilizadas en los workflows del repositorio. También aparecen 3 componentes de tipo `file` identificados por Syft. |
| Formato y versión de especificación del SBOM (`bomFormat`, `specVersion`) | CycloneDX, versión 1.7 (`bomFormat: CycloneDX`, `specVersion: 1.7`) |

**Resumen:** el SBOM contiene 21 componentes en total: 18 de tipo `library` y 3 de tipo `file`. Entre las bibliotecas se encuentran las 8 dependencias Python identificadas.

---

## Parte J — Triage de vulnerabilidades de dependencias (Grype)

El análisis inicial de Grype identificó 13 avisos de seguridad asociados a las dependencias Python de ReportAudit, distribuidos entre tres paquetes:

- 7 asociados a Werkzeug 3.0.1.
- 5 asociados a Jinja2 3.1.2.
- 1 asociado a Flask 3.0.0.

El informe completo también contiene hallazgos correspondientes a otros componentes y herramientas del entorno, por lo que esta tabla se limita a las vulnerabilidades de las dependencias Python de la aplicación.

En cuanto al origen de las dependencias:

- Flask 3.0.0 era una dependencia directa, declarada en `requirements.in`.
- PyYAML 6.0.3 también era directa, pero no aparecía entre los hallazgos.
- Werkzeug y Jinja2 eran dependencias transitivas de Flask, según los comentarios `# via` de `requirements.txt`.


### Tabla de triage

| Paquete | Versión | ¿Directa o transitiva? (`# via`) | CVE / GHSA | Severidad | Corregida en | ¿Explotable en ReportAudit? ¿Por qué? | Decisión |
|---|---|---|---|---|---|---|---|
| Werkzeug | 3.0.1 | Transitiva (`# via flask`) | GHSA-2g68-c3qc-8985 | High | 3.0.3 | No afectada según la inspección: el servicio utiliza `debug=False` y no habilita el depurador interactivo. | Corregida mediante actualización a 3.1.9. |
| Werkzeug | 3.0.1 | Transitiva (`# via flask`) | GHSA-q34m-jh98-gwm2 | Medium | 3.0.6 | No se encontró procesamiento multipart ni uso de `request.form` o `request.files` en los endpoints revisados. | Corregida mediante actualización a 3.1.9. |
| Jinja2 | 3.1.2 | Transitiva (`# via flask`) | GHSA-h75v-3vvj-5mfj | Medium | 3.1.4 | No se identificó uso del filtro `xmlattr` ni llamadas explícitas a funciones de renderizado de plantillas. | Corregida mediante actualización a 3.1.6. |
| Jinja2 | 3.1.2 | Transitiva (`# via flask`) | GHSA-h5c8-rqwp-cp95 | Medium | 3.1.3 | No se identificó uso del filtro `xmlattr` ni llamadas explícitas a funciones de renderizado de plantillas. | Corregida mediante actualización a 3.1.6. |
| Werkzeug | 3.0.1 | Transitiva (`# via flask`) | GHSA-f9vj-2wh5-fj8j | Medium | 3.0.6 | No se cumplen las condiciones de plataforma indicadas: ReportAudit se ejecuta en Ubuntu mediante WSL2, no en Windows. | Corregida mediante actualización a 3.1.9. |
| Werkzeug | 3.0.1 | Transitiva (`# via flask`) | GHSA-29vq-49wr-vm6x | Medium | 3.1.6 | No se completó la comprobación de todas las condiciones específicas del aviso en el análisis inicial. | Corregida mediante actualización a 3.1.9. |
| Werkzeug | 3.0.1 | Transitiva (`# via flask`) | GHSA-hgf8-39gv-g3f2 | Medium | 3.1.4 | No se completó la comprobación de la funcionalidad afectada en el análisis inicial. | Corregida mediante actualización a 3.1.9. |
| Jinja2 | 3.1.2 | Transitiva (`# via flask`) | GHSA-q2x7-8rv6-6q7h | Medium | 3.1.5 | No se determinaron completamente las condiciones de explotación en el análisis inicial. | Corregida mediante actualización a 3.1.6. |
| Jinja2 | 3.1.2 | Transitiva (`# via flask`) | GHSA-cpwx-vrp4-4pq7 | Medium | 3.1.6 | No se determinó si la aplicación podía alcanzar la funcionalidad afectada en el análisis inicial. | Corregida mediante actualización a 3.1.6. |
| Werkzeug | 3.0.1 | Transitiva (`# via flask`) | GHSA-87hc-h4r5-73f7 | Medium | 3.1.5 | No se completó la revisión de las condiciones de explotación en el análisis inicial. | Corregida mediante actualización a 3.1.9. |
| Werkzeug | 3.0.1 | Transitiva (`# via flask`) | GHSA-g6x2-hccm-hh4m | Medium | 3.1.9 | No se completó la revisión de las condiciones de explotación en el análisis inicial. | Corregida mediante actualización a 3.1.9. |
| Jinja2 | 3.1.2 | Transitiva (`# via flask`) | GHSA-gmj6-6f8f-6699 | Medium | 3.1.5 | No se determinó si la aplicación utilizaba la funcionalidad afectada en el análisis inicial. | Corregida mediante actualización a 3.1.6. |
| Flask | 3.0.0 | Directa (`# via -r requirements.in`) | GHSA-68rp-wp8r-4726 | Low | 3.1.3 | No se completó la revisión de las condiciones de explotación en el análisis inicial. | Corregida mediante actualización a 3.1.3. |

**Resultado de la remediación:** las dependencias se actualizaron a Werkzeug 3.1.9, Jinja2 3.1.6 y Flask 3.1.3. El documento VEX actualizado contiene 13 declaraciones clasificadas como `fixed`. Además, el análisis de Grype sobre el contenido extraído de la Release `v1.0.0` obtuvo cero coincidencias.

**Comparación con Dependabot** (Parte H): ¿las alertas coinciden con Grype? Explica
cualquier diferencia.

Los resultados de Dependabot y Grype no deben considerarse idénticos, aunque ambas herramientas llegaron a registrar 13 resultados.

Grype identificó inicialmente 13 coincidencias de vulnerabilidad asociadas a las versiones antiguas de Werkzeug 3.0.1, Jinja2 3.1.2 y Flask 3.0.0. Por su parte, Dependabot registró 13 alertas, que actualmente aparecen todas cerradas, sin alertas abiertas.

No se ha verificado una correspondencia individual entre los identificadores GHSA de ambas herramientas. Las diferencias pueden deberse a sus distintas fuentes de información y mecanismos de análisis.

Tras actualizar las dependencias, el análisis de Grype sobre el contenido de la Release `v1.0.0` obtuvo cero coincidencias. Por tanto, ambas herramientas aportan información complementaria para evaluar la seguridad de las dependencias.

**Documento VEX:** [reportaudit-vex-2026-001.json](evidencias/reportaudit-vex-2026-001.json).

El documento contiene 13 declaraciones OpenVEX, todas clasificadas como `fixed`, correspondientes a las vulnerabilidades corregidas mediante la actualización de Werkzeug 3.1.9, Jinja2 3.1.6 y Flask 3.1.3. El archivo se validó con el esquema OpenVEX.

---

## Parte L y M — Antes y después

| Medida | Antes | Después |
|---|---|---|
| Hallazgos de Semgrep en `app/` | No consta un recuento inicial verificable | 0 hallazgos en la ejecución realizada sobre el código corregido (`Passed`) |
| Alertas abiertas de CodeQL (Security → Code scanning) | No consta el recuento inicial exacto | 0 alertas abiertas; 4 alertas Python aparecen como `fixed` en el historial |
| Vulnerabilidades en SonarQube Cloud (rama `main`) | No consta el recuento inicial | Se observó 1 incidencia relacionada con seguridad; no se ha confirmado si estaba clasificada como vulnerabilidad o Security Hotspot |
| Security Hotspots por revisar en SonarQube Cloud | No consta el recuento inicial | 0 pendientes de revisión; el panel mostraba un 100 % de hotspots revisados |
| Vulnerabilidades de Grype sobre el SBOM | 13 hallazgos en el análisis inicial | 0 coincidencias en el análisis del contenido de la Release `v1.0.0` |
| Alertas abiertas de Dependabot | No consta el recuento inicial exacto | 0 alertas abiertas; las 13 alertas registradas aparecen cerradas |

**Interpretación:** después de aplicar las medidas de seguridad, se redujeron los hallazgos de dependencias y las alertas abiertas de CodeQL y Dependabot. Sin embargo, no se dispone de todos los recuentos iniciales ni de una comparación equivalente para Semgrep y SonarQube Cloud. Por ello, no se puede afirmar que todas las herramientas hayan pasado de un número concreto de vulnerabilidades a cero.

---
### Q. Divulgación coordinada (simulacro)

**Primera parte: compañero como investigador y yo como responsable del producto.**

- **Informe recibido de:** `juanmi2109`.
- **Identificador del borrador de aviso:** `GHSA-hch6-pqq8-wgqg`.
- **Título:** SQL injection in `/reportes` (cliente parameter) in versions before 1.0.0.
- **Estado:** Draft (borrador privado).
- **Severidad mostrada por GitHub:** Moderate.
- **Vector CVSS:** pendiente de verificar el vector definitivo del borrador.
- **CWE:** CWE-89 — SQL Injection.
- **Paquete:** `reportaudit` (ecosistema `pip`).
- **Versiones afectadas:** `< 1.0.0`.
- **Versión corregida:** `1.0.0`.
- **Créditos:** `juanmi2109`, con el rol Reporter.
- **Comentario:** se añadió un agradecimiento en inglés al investigador en la conversación privada del borrador.
- **Evidencias:** capturas del informe recibido, aceptación como borrador, configuración del advisory y comentario de agradecimiento.

**Segunda parte: pendiente.** Falta que yo informe de una vulnerabilidad en el repositorio de Juanmi y que él gestione el aviso como responsable del producto. Por tanto, el simulacro Q.3 todavía no está completado en su totalidad.

El advisory de este repositorio se mantiene como borrador privado. No se ha solicitado un CVE ni se ha publicado el aviso.

### R. Versión 1.0.0 verificable

**R.1 — Publicación automatizada**

- Workflow: `.github/workflows/publicar-version.yml`.
- Rama de publicación: `main`.
- Etiqueta Git: `v1.0.0`.
- Resultado: ejecución correcta del workflow `Publicar versión firmada`.
- Commit del workflow: `b4eb6c7`.
- Resultado: Release publicada correctamente en GitHub.

**R.2 — Release v1.0.0**

- Enlace: https://github.com/Samubrr/reportaudit-lab/releases/tag/v1.0.0
- Archivos publicados:
  - `reportaudit-1.0.0.tar.gz`
  - `reportaudit-provenance.sigstore.json`
  - `reportaudit-sbom.cdx.json`
  - `reportaudit-sbom.sigstore.json`
  - `SHA256SUMS`

**R.3 — Verificación como cliente**

- Descarga: se descargaron los archivos de la Release mediante `gh release download v1.0.0`.
- Integridad: `sha256sum -c SHA256SUMS` devolvió `OK` para el paquete y el SBOM.
- Procedencia SLSA: `gh attestation verify reportaudit-1.0.0.tar.gz --repo "$REPO"` devolvió `Verification succeeded!`.
- SBOM CycloneDX: la verificación con `--predicate-type https://cyclonedx.org/bom` también devolvió `Verification succeeded!`.
- Prueba de manipulación: se creó una copia del paquete llamada `alterado.tar.gz` y se añadió el texto `puerta trasera`. Su huella SHA-256 cambió:
  - Original: `ffdd5c346d3b199db2b169b2040767f0c34b668295c366100f06eb3fa329fddf`
  - Alterado: `912de56f8375df7423d02ea0c22c233942ed976d79569f361491b52e45e32325`
- Verificación del archivo alterado: GitHub devolvió `HTTP 404: Not Found` al buscar una atestación para la nueva huella. La prueba detectó correctamente que el archivo modificado no tenía una atestación asociada.

**Incidencia**

- Issue #11: `Release v1.0.0 with an SBOM and signed provenance`.
- Estado: cerrada.
- Se añadió un comentario indicando la publicación y los resultados de las verificaciones.

**Conclusión**

La versión v1.0.0 se ha publicado con SBOM, sumas SHA-256 y atestaciones Sigstore. Se ha comprobado la integridad y procedencia del paquete original y se ha demostrado que una modificación posterior impide encontrar una atestación válida para el archivo alterado.

### S.2. Resultados de OpenSSF Scorecard

Tras integrar el workflow de OpenSSF Scorecard y ejecutarlo sobre la rama `main`, se ha obtenido una puntuación global de **7,0/10**, utilizando Scorecard v5.5.0.

El análisis se ha realizado sobre el commit `ac98aca5c8e5a54c6c522b72d86b506c9abc2d0a`.

Los controles con menor puntuación han sido:

| Control | Puntuación | Explicación |
|---|---:|---|
| Maintained | 0 | El repositorio todavía no alcanza los 90 días de antigüedad. |
| Pinned-Dependencies | 0 | Las acciones de GitHub Actions utilizan etiquetas de versión en lugar de hashes SHA completos. |
| Fuzzing | 0 | No se ha detectado la utilización de pruebas de fuzzing. |
| CII-Best-Practices | 0 | No se dispone del distintivo OpenSSF Best Practices. |
| License | 0 | Scorecard no ha detectado una licencia reconocida en el repositorio. |
| Contributors | 0 | No se detecta participación de contribuyentes de varias organizaciones. |

Se han obtenido también resultados positivos en controles importantes: Dangerous-Workflow, Dependency-Update-Tool, Binary-Artifacts, Token-Permissions, Vulnerabilities y Security-Policy han obtenido 10 puntos. Code-Review, SAST y CI-Tests han obtenido 9 puntos, mientras que Signed-Releases ha obtenido 8.

Los controles Branch-Protection y Packaging aparecen sin puntuación disponible.

**Conclusión:** ReportAudit obtiene una puntuación global de 7,0/10. Los resultados muestran que se han implantado correctamente varias medidas de seguridad de la cadena de suministro. Sin embargo, existen oportunidades de mejora, especialmente en el uso de dependencias fijadas mediante hashes SHA, las pruebas de fuzzing y la identificación de una licencia. El resultado de Maintained debe interpretarse teniendo en cuenta la antigüedad del repositorio y no como una vulnerabilidad de seguridad.


### S.3 — Reto élite: fijar las GitHub Actions por SHA

**Objetivo:** mejorar la seguridad del workflow de publicación fijando las GitHub Actions mediante hashes completos de sus commits, en lugar de utilizar únicamente etiquetas de versión.

**Archivo modificado:**
- `.github/workflows/publicar-version.yml`

**Acciones fijadas:**

| Acción | Versión | SHA |
|---|---|---|
| actions/checkout | v6 | `d23441a48e516b6c34aea4fa41551a30e30af803` |
| anchore/sbom-action | v0.24.3 | `66cbf4bc1f1c0d2edc94016e65bc221b6bb0ad6c` |
| actions/attest | v4 | `1e69f48acb82d1966a394da916b4c1698aa569d6` |

La acción `actions/attest` se utiliza en dos pasos y se ha fijado en ambos. Se mantienen los comentarios con las versiones originales.

**Pull Request y revisión externa:**
- PR: #31.
- Título: `ci: pin release workflow actions to commit SHAs`.
- Revisor externo: `juanmi2109`.
- Revisión: APPROVED.
- Checks: 6/6 SUCCESS.
- Estado: MERGED.
- Commit: `56f10b0`.

**Verificación mediante OpenSSF Scorecard:**
- Ejecución: `46043650135`.
- Rama: `main`.
- Estado: SUCCESS.
- Commit analizado: `a6fa3032228b2738e36e0e748035e6008ee8a6a7`.
- Puntuación global anterior: 7,0/10.
- Puntuación global posterior: 7,1/10.

**Reflexión:**

El indicador Vulnerabilities resulta especialmente útil para valorar la seguridad de las dependencias, ya que informa sobre vulnerabilidades conocidas. En ReportAudit obtuvo 10/10.

El indicador Maintained puede resultar engañoso si se interpreta sin contexto. ReportAudit obtuvo 0 porque el repositorio tenía menos de 90 días. Esto no significa que sea inseguro, sino que todavía no cumple el criterio temporal de actividad de Scorecard.

**Evidencias:**
- PR #31 aprobado y fusionado.
- Checks automáticos satisfactorios.
- Resultado posterior de OpenSSF Scorecard.
- Comparación de puntuaciones antes y después.

**Resultado específico de Pinned-Dependencies:**

- Puntuación anterior: 0/10.
- Puntuación posterior: 1/10.
- Mejora: +1 punto.
- Scorecard detecta que las acciones del workflow de publicación están fijadas, pero siguen existiendo referencias sin SHA en `cadena-suministro.yml` y `scorecard.yml`, además de comandos pip sin fijar.
- Conclusión: mejora parcial de la seguridad de la cadena de suministro. Se ha protegido el workflow de publicación, pero quedan dependencias pendientes en otros workflows.



## Preguntas de comprobación (Sección 7 de la guía)

1.Pregunta 1. ¿Qué vive en Windows, qué vive en Ubuntu (WSL2) y qué vive en GitHub en este laboratorio? ¿Por qué el proyecto se trabaja en Ubuntu?

Windows: es el sistema operativo principal desde el que utilizo el ordenador. Proporciona el entorno físico y permite ejecutar Ubuntu mediante WSL2.

Ubuntu (WSL2): es el entorno Linux donde se desarrolla y ejecuta el proyecto ReportAudit. Aquí se encuentra el repositorio de trabajo, el entorno virtual de Python y las herramientas utilizadas durante el laboratorio, como Trivy, Grype, Semgrep, Gitleaks y pip-audit.

GitHub: es la plataforma remota donde se almacena el repositorio y se gestionan las ramas, commits, Issues, Pull Requests, revisiones de código y comprobaciones automáticas mediante GitHub Actions.

El proyecto se trabaja en Ubuntu porque permite utilizar un entorno Linux real integrado con Windows, facilita la instalación y ejecución de herramientas de seguridad y proporciona un entorno más cercano al que se utiliza habitualmente en servidores y procesos de integración continua.

2.Pregunta 2. Dependencias directas y transitivas
Enunciado: Explica la diferencia entre una dependencia directa y una transitiva, con un ejemplo tomado de tu sbom.cyclonedx.json y del # via de requirements.txt.
Una dependencia directa es aquella que el proyecto necesita y declara explícitamente en su archivo requirements.in. En cambio, una dependencia transitiva es aquella que no hemos añadido directamente, sino que se instala porque otra dependencia la necesita para funcionar.

En nuestro proyecto ReportAudit tenemos como ejemplo Flask 3.0.0, que es una dependencia directa porque está declarada en requirements.in.

Sin embargo, Flask necesita otros paquetes para funcionar, como Werkzeug 3.0.1 y Jinja2 3.1.2, que son dependencias transitivas.

Esto también se puede comprobar en requirements.txt, donde aparece el comentario # via flask, indicando que esos paquetes se instalan porque Flask los necesita.

El archivo sbom.cyclonedx.json recoge estos componentes y sus versiones, mostrando que el software utiliza más paquetes de los que hemos declarado directamente. Esto representa el efecto iceberg de las dependencias: aunque solo añadamos unas pocas, nuestro proyecto puede depender de muchas más indirectamente.

3.Pregunta 3. ¿Qué son un source y un sink? Señala un ejemplo real que atraviese servicio.py y reporte_auditoria.py.
Un source es el origen de un dato que puede estar controlado por un usuario o por una fuente externa. Un sink es el punto del programa donde ese dato se utiliza en una operación que puede resultar peligrosa si no se controla correctamente.

En nuestro proyecto, un ejemplo se encuentra en la búsqueda de reportes de clientes.

En servicio.py, el dato se recibe mediante: cliente = request.args.get("cliente", "")
Este es el source, porque el nombre del cliente procede de un parámetro enviado por el usuario a través de una petición HTTP.

Después, el dato se envía a reporte_auditoria.py mediante: filas = buscar_reportes_cliente(cliente)
query = "SELECT * FROM reportes WHERE cliente = ?"
cursor.execute(query, (nombre_cliente,))

La ejecución de la consulta SQL es el sink, porque es el punto donde se utiliza el dato recibido para interactuar con la base de datos.

Originalmente, este flujo presentaba una vulnerabilidad de inyección SQL porque el dato se incorporaba directamente a la consulta. El problema se corrigió utilizando consultas parametrizadas, que separan las instrucciones SQL de los datos introducidos por el usuario.

Por tanto, identificar los sources y sinks permite seguir el recorrido de los datos y detectar posibles vulnerabilidades antes de que puedan ser explotadas.

4.Pregunta 4. ¿Por qué el cliente o'brien_ltd provocaba un fallo en la consulta original y qué demuestra sobre la inyección SQL?

El cliente o'brien_ltd provocaba un fallo porque su nombre contiene un apóstrofo ('). En la consulta original, el nombre del cliente se incorporaba directamente al texto SQL mediante concatenación o interpolación de cadenas.

Al encontrar el apóstrofo, SQL podía interpretarlo como el cierre de una cadena de texto, alterando la estructura de la consulta y provocando un error. Esto evidenciaba que los datos introducidos por el usuario se estaban tratando como parte del código SQL.

Este comportamiento demuestra una vulnerabilidad de inyección SQL: una entrada del usuario puede modificar la consulta que se ejecuta en la base de datos.

La solución fue utilizar una consulta parametrizada:
query = "SELECT * FROM reportes WHERE cliente = ?"cursor.execute(query, (nombre_cliente,))

De esta manera, el nombre del cliente se envía como un dato independiente y no puede modificar la estructura de la consulta. Así, nombres válidos que contienen apóstrofos se procesan correctamente y se reduce el riesgo de inyección SQL.

5.Pregunta 5. ¿Qué aporta el hook de Semgrep que no aportan SonarQube Cloud y CodeQL? ¿Y por qué el hook solo no basta?
La diferencia principal es cuándo y dónde se ejecutan los análisis:
La diferencia principal es cuándo y dónde se ejecutan los análisis:
- Semgrep con pre-commit: analiza los cambios localmente antes de crear un commit. Permite detectar ciertos patrones inseguros y bloquear el commit si encuentra problemas, dando una respuesta inmediata al desarrollador.
- SonarQube Cloud: analiza el código en el flujo de integración continua y aporta análisis de calidad y seguridad, además de un Quality Gate.
- CodeQL: realiza análisis estático de seguridad y busca posibles vulnerabilidades en el código, normalmente dentro de los workflows de GitHub Actions asociados a los Pull Requests.
El hook de Semgrep aporta una primera barrera preventiva en el entorno local, antes de que el código llegue al repositorio remoto. Sin embargo, no basta por sí solo porque se ejecuta en el equipo del desarrollador, puede omitirse o no estar instalado en otros equipos y sus reglas no cubren todos los tipos de vulnerabilidades. Por eso debe complementarse con análisis automáticos en GitHub, como SonarQube Cloud y CodeQL, que comprueban los cambios durante los Pull Requests.

En vuestro laboratorio se aplicó esta separación: el PR #16 incorporó .pre-commit-config.yaml con Semgrep y argumentos de bloqueo estrictos (--error); el PR #15 configuró el análisis de seguridad en los Pull Requests. Más adelante, el PR #19 confirmó que los controles de CodeQL y SonarQube Cloud funcionaban correctamente.

6.Pregunta 6. ¿Es un error que SonarQube Cloud, CodeQL, Semgrep y Trivy no detectaran exactamente lo mismo?
No. Es normal que las herramientas detecten resultados diferentes, porque utilizan motores, reglas y objetivos de análisis distintos.

- SonarQube Cloud analiza el código para encontrar problemas de calidad y seguridad. También puede señalar Security Hotspots que requieren revisión manual.
- CodeQL analiza el flujo del código para identificar posibles vulnerabilidades mediante consultas de seguridad.
- Semgrep busca patrones de código potencialmente inseguros según las reglas configuradas. En vuestro caso, se utilizó como control local mediante el hook de pre-commit.
- Trivy se centra, entre otras cosas, en analizar dependencias y detectar vulnerabilidades conocidas y secretos. No sustituye a las herramientas de análisis estático del código.
Por tanto, que una herramienta no encuentre un problema que otra sí detecta no significa necesariamente que esté funcionando mal. Puede que ese problema no esté dentro de su ámbito de análisis o que sus reglas no lo contemplen.

En los resultados posteriores también se observa que las herramientas aportan información diferente: CodeQL terminó con 0 alertas abiertas y 4 alertas Python aparecen como fixed en el historial; Grype identificó 13 vulnerabilidades asociadas a Flask, Jinja2 y Werkzeug en el análisis inicial y 0 coincidencias en el contenido de la Release v1.0.0; Trivy registró 8 paquetes Python en el informe revisado, pero no contiene resultados de vulnerabilidades. Semgrep terminó con pre-commit run --all-files en Passed.


Conclusión: ninguna herramienta garantiza por sí sola la detección de todos los problemas. Por eso es necesario combinar análisis estático, análisis de dependencias, detección de secretos y revisión manual.



7.Pregunta 7. ¿Por qué tu Pull Request de código no cerró las alertas de Dependabot, ni el PR de Dependabot cerró las de CodeQL?
Porque Dependabot y CodeQL detectan problemas diferentes y, por tanto, necesitan correcciones distintas.
- PR #19 — Correcciones de seguridad: solucionó vulnerabilidades del código de ReportAudit, como la inyección SQL, la deserialización YAML insegura y el uso de MD5. Sin embargo, estas modificaciones no actualizaban necesariamente las versiones vulnerables de las dependencias.
- PR #24 — Actualización de dependencias: incorporó actualizaciones de paquetes gestionadas por Dependabot para corregir vulnerabilidades conocidas en las dependencias. Esto no solucionaba automáticamente los problemas de seguridad existentes en el código fuente.
Por tanto:
- Dependabot necesita que se actualicen las dependencias vulnerables para cerrar sus alertas.
- CodeQL necesita que se corrija el código que provoca las vulnerabilidades para cerrar sus alertas de análisis estático.
Son dos controles complementarios: uno se centra en la seguridad de las dependencias y el otro en la seguridad del código de la aplicación.

8.Pregunta 8. ¿Qué diferencia hay entre borrar un secreto del código y corregir realmente el problema?
Borrar un secreto del código no significa que haya dejado de estar expuesto. Si se ha incluido en un commit, seguirá apareciendo en el historial de Git, aunque posteriormente se elimine del archivo.

En nuestro laboratorio, durante la Parte M se retiraron las credenciales del código y se declararon rotadas. Sin embargo, en la Parte O se comprobó que Gitleaks podía encontrarlas en commits anteriores.

La solución real consiste en:
1. Rotar o revocar las credenciales: generar nuevas claves y desactivar las antiguas para que las expuestas dejen de funcionar. Esta es la medida que realmente cierra el riesgo.
2. Eliminar los secretos del código actual: utilizar variables de entorno, como os.environ.get().
3. Analizar el historial con Gitleaks: localizar las credenciales antiguas.
4. Añadir una regla propia y una excepción justificada en .gitleaksignore: registrar únicamente los hallazgos antiguos que ya han sido rotados, sin desactivar la detección de secretos nuevos.
Por tanto, borrar el secreto del código elimina su presencia en la versión actual, pero rotar la credencial es lo que impide que alguien pueda utilizar el secreto que ya se filtró. Reescribir el historial tampoco garantiza que desaparezca de clones, forks o copias externas.


9.Pregunta 9. ¿Por qué utilizar un documento VEX es mejor que simplemente ignorar una alerta? Explica el VEX que redactaste para ReportAudit.

Un documento VEX (Vulnerability Exploitability eXchange) es mejor que ignorar una alerta porque permite justificar y dejar registrada una decisión de seguridad.

Si simplemente ignoramos una alerta, no queda constancia de por qué se ha descartado, quién tomó la decisión ni si sigue siendo válida. En cambio, el VEX documenta la vulnerabilidad, el componente afectado, el análisis realizado y el estado de remediación.

En la Parte K del laboratorio se elaboró un documento VEX para registrar el estado de las vulnerabilidades identificadas en las dependencias de ReportAudit.

El documento incluye:
- Identificador del documento (@id).
- Autor y fecha de elaboración (author y timestamp).
- Identificadores de las vulnerabilidades (vulnerability.name).
- Componentes afectados, identificados mediante sus PURL.
- Estado de cada declaración.

En nuestro caso, el archivo `docs/evidencias/reportaudit-vex-2026-001.json` contiene 13 declaraciones OpenVEX, todas clasificadas como `fixed`. Estas declaraciones corresponden a vulnerabilidades de Werkzeug, Jinja2 y Flask, abordadas mediante la actualización de sus versiones a 3.1.9, 3.1.6 y 3.1.3, respectivamente.

Así, el VEX deja constancia del estado de remediación de las vulnerabilidades en lugar de limitarse a ignorar las alertas.

10.Pregunta 10. ¿Qué comprueba el instalador de herramientas antes de ejecutar un binario y qué no puede garantizar, a la luz del caso Trivy de 2026?

El instalador del laboratorio realiza varias comprobaciones antes de ejecutar una herramienta:
1. Descarga una versión concreta y fijada de la herramienta.
2. Descarga el archivo oficial con las sumas SHA-256.
3. Calcula la huella SHA-256 del archivo descargado.
4. Compara la huella calculada con la publicada.
5. Si coinciden, instala el ejecutable en tools/. Si no coinciden, detiene la instalación.

Esto permite detectar archivos corruptos o modificados durante la descarga.

Sin embargo, no garantiza que el binario sea legítimo o seguro. El caso de Trivy de 2026 demuestra que, si un atacante compromete la publicación oficial, también puede publicar la suma SHA-256 correspondiente al binario malicioso. En ese caso, ambas huellas coincidirían aunque el archivo estuviera comprometido.

Por eso, el laboratorio fija versiones concretas y revisadas en lugar de descargar siempre la última versión. Como medida adicional, se puede verificar la firma criptográfica de la publicación.

11.Pregunta 11.El código actual de ReportAudit está limpio para Gitleaks porque se eliminaron las credenciales del código fuente y se sustituyeron por variables de entorno. Sin embargo, el historial de Git conserva los commits antiguos en los que esas credenciales estaban presentes, por lo que pueden seguir apareciendo al analizar el historial completo.

La medida que realmente cierra el riesgo es **revocar o rotar las credenciales expuestas**, para que los secretos antiguos dejen de ser válidos. Además, hay que eliminar los secretos del código, utilizar variables de entorno y analizar el historial con Gitleaks. Las exclusiones mediante `.gitleaksignore` deben justificarse y utilizarse únicamente para hallazgos antiguos ya revisados y con credenciales rotadas.

En nuestro laboratorio, después de configurar Gitleaks, el análisis mostró `31 commits scanned` y `no leaks found`, indicando que no se encontraron filtraciones pendientes según la configuración aplicada.

12.Pregunta 12.No se exigió `pip-audit` desde la Parte G porque el repositorio todavía tenía dependencias vulnerables que debían corregirse. Si se hubiera establecido como un check obligatorio desde ese momento, los Pull Requests tampoco habrían podido fusionarse, incluso aquellos necesarios para avanzar en el laboratorio.

Por eso, primero se analizaron y actualizaron las dependencias para corregir las vulnerabilidades, especialmente durante la Parte M. Posteriormente, en la Parte P, se incorporó `pip-audit` al pipeline y se configuró como un check obligatorio para los Pull Requests.

Esta estrategia se conoce como *ratchet* o trinquete: primero se alcanza un nivel de seguridad adecuado y, después, se establecen controles que impiden retroceder. Así, en nuestro repositorio, una vez corregidas las dependencias, ningún nuevo Pull Request puede introducir vulnerabilidades sin que el análisis SCA lo detecte y bloquee.

13.Pregunta 13.Dependabot y `pip-audit` sirven para detectar vulnerabilidades en las dependencias, pero funcionan de manera diferente.

Dependabot genera alertas cuando detecta que alguna dependencia del proyecto tiene una vulnerabilidad conocida y puede proponer actualizaciones para solucionarla. Estas alertas permiten conocer los problemas, pero por sí solas no impiden que se fusione un Pull Request.

En cambio, `pip-audit` se ejecuta automáticamente como parte del pipeline de GitHub Actions en cada Pull Request. Comprueba si las dependencias tienen vulnerabilidades conocidas y, si las detecta, el check SCA - pip-audit falla e impide fusionar el Pull Request mientras no se solucione el problema.

En nuestro laboratorio, Dependabot se utilizó para identificar y actualizar dependencias vulnerables, mientras que `pip-audit` se incorporó posteriormente como una puerta de seguridad obligatoria en la protección de la rama `main`.

Por tanto, **Dependabot avisa de las vulnerabilidades y ayuda a solucionarlas, mientras que `pip-audit` actúa como un control automático que impide introducir dependencias vulnerables mediante un Pull Request.**
14.Pregunta 14.El comando `gh attestation verify reportaudit-1.0.0.tar.gz --repo "$REPO"` permite comprobar que el paquete publicado tiene una atestación válida asociada a su huella digital y que su procedencia corresponde al repositorio indicado.

En nuestro laboratorio, el comando devolvió `Verification succeeded!`, confirmando que el paquete original tenía una atestación válida. También se verificó la atestación del SBOM CycloneDX.

Sin embargo, esta verificación no demuestra que el programa esté libre de vulnerabilidades o que su código sea completamente seguro; demuestra su procedencia e integridad respecto a la atestación.

No basta con utilizar `SHA256SUMS` porque únicamente permite comprobar que los archivos coinciden con las sumas SHA-256 indicadas. Si alguien modifica un archivo y también sustituye el fichero de sumas, podría generar un nuevo conjunto de hashes aparentemente correcto.

Para comprobarlo, en nuestro laboratorio modificamos una copia del paquete llamada `alterado.tar.gz`, añadiéndole el texto `puerta trasera`. Su huella SHA-256 cambió y GitHub no encontró ninguna atestación asociada al archivo modificado.

Por tanto, `SHA256SUMS` comprueba la integridad mediante hashes, mientras que las atestaciones Sigstore permiten verificar también la procedencia del artefacto y su vinculación con el proceso de publicación.

15.Pregunta 15.
Un investigador debe utilizar el canal privado para comunicar una vulnerabilidad porque, si la publica en un Issue, cualquier persona podría verla y aprovechar el fallo antes de que el proyecto tenga tiempo de solucionarlo. Esto expondría a los usuarios a posibles ataques.

En cambio, el canal privado de GitHub permite comunicar la vulnerabilidad de forma confidencial a los responsables del repositorio, facilitando una divulgación coordinada: primero se analiza y corrige el problema y después se comunica siguiendo los plazos establecidos.

El archivo `SECURITY.md` contiene la política de seguridad del proyecto. Explica cómo informar de vulnerabilidades, qué versiones están soportadas, los plazos de respuesta y el procedimiento de divulgación. También proporciona garantías a los investigadores que actúan de buena fe.

En nuestro laboratorio, creamos `SECURITY.md`, activamos la opción Private vulnerability reporting de GitHub y realizamos un simulacro de comunicación privada de una vulnerabilidad SQL Injection (CWE-89), mediante un aviso GHSA en borrador privado.

Por tanto, `SECURITY.md` establece las normas para gestionar vulnerabilidades y el canal privado permite comunicarlas sin hacerlas públicas antes de tiempo.

16.Pregunta 16.El resultado de 0 puntos en el indicador Maintained no significa que ReportAudit tenga una vulnerabilidad o que sea inseguro. En nuestro caso, Scorecard asignó esa puntuación porque el repositorio todavía no alcanzaba los 90 días de antigüedad necesarios para cumplir el criterio de actividad.

Este indicador evalúa señales de mantenimiento del repositorio, por lo que su resultado debe interpretarse teniendo en cuenta el contexto y no de forma aislada. Un proyecto nuevo puede obtener 0 puntos simplemente por no disponer todavía de suficiente antigüedad.

Esta métrica también demuestra que no debemos interpretar las puntuaciones de Scorecard como una certificación de seguridad. Scorecard evalúa prácticas y controles del proyecto, pero una puntuación alta no garantiza que no existan vulnerabilidades y una puntuación baja no implica necesariamente que el proyecto sea inseguro.

Por tanto, hay que analizar qué mide cada indicador y por qué se ha obtenido esa puntuación. En nuestro caso, Maintained refleja la juventud del repositorio, mientras que otros controles, como Vulnerabilities y Security-Policy, obtuvieron 10/10.

17.Pregunta 17. En la Práctica 2, en la pregunta B5, relacioné los requisitos de la Cyber Resilience Act (CRA) con diferentes prácticas y herramientas de seguridad que debería tener un proyecto como ReportAudit. En ese momento, la respuesta era principalmente teórica, ya que identificaba qué medidas serían necesarias para cumplir los requisitos.

Sin embargo, en la Parte T he podido comprobar que varias de esas medidas se han convertido en evidencias reales dentro del repositorio.

Entre las evidencias que ahora existen destacan:

- Un SBOM en formato CycloneDX, incluido en la Release v1.0.0 y con su correspondiente atestación.
- Análisis de seguridad SAST y SCA integrados en el pipeline.
- Correcciones de vulnerabilidades y revisiones de código mediante Pull Requests.
- Gestión de secretos mediante variables de entorno, Gitleaks y reglas de detección.
- Un archivo SECURITY.md y un canal privado para comunicar vulnerabilidades.
- Una Release v1.0.0 con sumas SHA-256 y atestaciones Sigstore para verificar su integridad y procedencia.
- Trazabilidad de los cambios mediante Issues, Pull Requests y revisiones.

No obstante, el expediente también permite identificar qué elementos siguen sin existir. Concretamente, todavía no incluye una evaluación de riesgos documentada, la documentación técnica completa del Anexo VII, la declaración UE de conformidad ni el marcado CE.

Por tanto, la Parte T demuestra la diferencia entre proponer medidas de seguridad y disponer de evidencias verificables de que se han aplicado. Aunque ReportAudit cuenta ahora con controles

## Backlog del laboratorio (Issues)

| Issue | Título | PR o evidencia de cierre |
|---|---|---|
| #1 | Adopt an international pull request template | PR #19, fusionada. Plantilla internacional incorporada y utilizada en la auditoría. |
| #2 | Run SAST (SonarQube Cloud and CodeQL) on every pull request | Workflows de CodeQL y SonarQube Cloud en GitHub Actions. Pendiente de asociar la PR de cierre exacta. |
| #3 | Block insecure commits with a Semgrep pre-commit hook | `.pre-commit-config.yaml`, con el hook de Semgrep configurado. Ejecución posterior: `Passed`. Pendiente de asociar la PR de cierre exacta. |
| #4 | Enable Dependabot alerts and security updates | Evidencia de configuración de Dependabot y 13 alertas cerradas, sin alertas abiertas. Pendiente de asociar la PR de cierre exacta. |
| #5 | Remediate the findings of the security audit | Commit `e227372` y commits adicionales `2d9d579` y `480aa5f`, con correcciones de seguridad. |
| #6 | Upgrade the vulnerable dependencies | SBOM de la Release `v1.0.0` y análisis de Grype de la Release con 0 coincidencias. |
| #7 | Publish the audit log and the before/after evidence | Bitácora del laboratorio y documento de evidencias del repositorio. Pendiente de asociar la PR de cierre exacta. |
| #8 | Detect ReportAudit credentials in the whole Git history | Informe `docs/evidencias/gitleaks-historial.json` y configuración de Gitleaks. Pendiente de asociar la PR de cierre exacta. |
| #9 | Make SCA and secret scanning required checks on main | Configuración de protección de `main` y checks obligatorios de seguridad. Pendiente de asociar la PR de cierre exacta. |
| #10 | Publish a security policy and a private vulnerability reporting channel | `SECURITY.md` y configuración de Private Vulnerability Reporting en GitHub. |
| #11 | Release v1.0.0 with an SBOM and signed provenance | [Release v1.0.0](https://github.com/Samubrr/reportaudit-lab/releases/tag/v1.0.0), con paquete, SBOM, hashes y archivos de firma. |
| #12 | Measure supply-chain maturity with OpenSSF Scorecard | PR #31, fusionada. Mejora de la puntuación de dependencias fijadas (*Pinned-Dependencies*). |
| #13 | Build the CRA evidence index | Issue abierta. Evidencia de trabajo: `docs/cra/expediente-evidencias.md`, con 12 filas documentadas. No consta su cierre. |
