# Datos Abiertos del Padrón REPSE en México / Mexico REPSE Open Data (2021–2026)

Repositorio abierto mantenido por **[RepseShield](https://repseshield.com)** con series oficiales verificadas sobre el **Padrón Público de Contratistas de Servicios Especializados u Obras Especializadas (REPSE)** de la **STPS**, auditorías de la **ASF**, oficios de transparencia (PNT), calendario de declaraciones **ICSOE (IMSS)** y **SISUB (INFONAVIT)**, y valores oficiales de la **UMA (INEGI / DOF)**.

Open-data repository maintained by **[RepseShield](https://repseshield.com/en/)** containing primary-source official figures for Mexico's **STPS REPSE Registry** (LFT Art. 15), **ASF** audit findings, **STPS** FOIA transparency responses, **ICSOE/SISUB** filing deadlines (2026–2028), and **INEGI/DOF UMA** reference values.

---

## Herramientas gratuitas y páginas canónicas / Free Public Tools & Canonical Pages

- **Verificar el REPSE de un proveedor en vivo (STPS, sin cuenta):** [repseshield.com/verificar-repse](https://repseshield.com/verificar-repse) | EN: [repseshield.com/en/verify-repse](https://repseshield.com/en/verify-repse)
- **El REPSE en cifras (análisis completo y descarga CSV):** [repseshield.com/guias/repse-en-cifras](https://repseshield.com/guias/repse-en-cifras) | EN: [repseshield.com/en/guides/repse-statistics](https://repseshield.com/en/guides/repse-statistics)
- **Expediente de transparencia por el padrón REPSE completo (folio PNT 340027100053626 / recurso STPS2628371):** [repseshield.com/guias/transparencia-padron-repse](https://repseshield.com/guias/transparencia-padron-repse)
- **Calendario ICSOE y SISUB actualizado:** [repseshield.com/guias/calendario-icsoe-sisub](https://repseshield.com/guias/calendario-icsoe-sisub) | EN: [repseshield.com/en/guides/icsoe-sisub-deadlines](https://repseshield.com/en/guides/icsoe-sisub-deadlines)
- **Diagnóstico gratuito de lista de proveedores:** [repseshield.com/diagnostico](https://repseshield.com/diagnostico) | EN: [repseshield.com/en/check-provider-list](https://repseshield.com/en/check-provider-list)

---

## Archivos del repositorio / Repository Files

| Archivo / File | Formato | Contenido / Contents |
|---|---|---|
| [`repse-en-cifras.csv`](./repse-en-cifras.csv) | CSV (UTF-8) | 75 cifras oficiales con fecha de corte, unidad, población, documento fuente, página y URL directa (misma estructura que `repseshield.com/guias/repse-en-cifras.csv`). |
| [`repse-en-cifras.json`](./repse-en-cifras.json) | JSON | Serie estructurada del tamaño del padrón (2021–2026), desglose mensual de 51,604 cancelaciones en 2025 y cifras de cumplimiento ICSOE/SISUB, sectores y entidades federativas. |
| [`icsoe-sisub-calendar.json`](./icsoe-sisub-calendar.json) | JSON | Fechas límite cuatrimestrales de **ICSOE (IMSS)** y **SISUB (INFONAVIT)** para 2026–2028, ajustadas al siguiente día hábil conforme a los Lineamientos IMSS (numeral 5.5) y LFPA Art. 28. |
| [`uma-mexico.json`](./uma-mexico.json) | JSON | Valores diarios oficiales de la **UMA** (2024–2026) con enlaces al DOF y rangos en pesos de multas REPSE (LFT Art. 1004-C: 2,000 a 50,000 UMA; LSS ICSOE: 500 a 2,000 UMA). |

---

## 1. Tamaño histórico del padrón REPSE (2021–2026) / Historical REPSE Registry Size

| Fecha de corte | Registros | Población reportada por la fuente | Fuente oficial y página |
|---|---:|---|---|
| 2021-12-31 | 86,175 | prestadoras registradas desde el 24 de mayo de 2021 (acumulado) | [STPS, Avance y Resultados 2021](https://www.gob.mx/cms/uploads/attachment/file/728808/Avance_y_Resultados_2021_PSTPS.pdf) (p. 52 del PDF) |
| 2022-06 | 116,261 | empresas en el registro, con 4,695,436 trabajadores registrados ante el IMSS | [STPS, 4º Informe de Labores](https://www.gob.mx/cms/uploads/attachment/file/753973/Cuarto_Informe_de_Labores_STPS.pdf) (p. 66 del PDF) |
| 2022-12-31 | 131,740 | contratistas inscritos, con 5,741,289 trabajadores | [ASF, auditoría 2024-0397](https://www.asf.gob.mx/Trans/Informes/IR2024b/Documentos/Auditorias/2024_0397_a.pdf) (p. 5) |
| 2023-06-30 | 143,197 | empresas registradas, con más de 5,053,251 trabajadores | [STPS, 5º Informe de Labores](https://www.gob.mx/cms/uploads/attachment/file/853461/TRABAJO_5toInformeLabores-DIGITAL.pdf) (p. 61 del PDF) |
| 2023-12-31 | 156,932 | contratistas inscritos, con 6,014,673 trabajadores | [ASF, auditoría 2024-0397](https://www.asf.gob.mx/Trans/Informes/IR2024b/Documentos/Auditorias/2024_0397_a.pdf) (p. 5) |
| 2024-06-30 | 152,104 | personas físicas y morales que se han registrado (acumulado) | [STPS, 6º Informe de Labores](https://www.gob.mx/cms/uploads/attachment/file/969652/TRABAJO_-_6to_Informe_Labores-DIGITAL_-comprimido.pdf) (p. 64 del PDF) |
| 2024-12-31 | 147,075 | contratistas inscritos, con 5,267,980 trabajadores | [ASF, auditoría 2024-0397](https://www.asf.gob.mx/Trans/Informes/IR2024b/Documentos/Auditorias/2024_0397_a.pdf) (p. 5) |
| 2025-06-30 | 135,224 | personas físicas y morales activas en el padrón | [STPS, Primer Informe de Labores 2024-2025](https://www.gob.mx/cms/uploads/attachment/file/1018772/1er_Informe_de_labores_STPS.pdf) (p. 64 del PDF) |
| 2026-06-30 | 156,717 | personas físicas y morales activas en el padrón | [STPS, Avance y Resultados 2025-2026](https://www.gob.mx/cms/uploads/attachment/file/1100404/14-PS-STPS-UPER_VAL.pdf) (p. 16 del PDF) |

---

## 2. Cancelaciones de registros REPSE (2024 y 2025) / REPSE Registry Cancellations

- **2024 (ASF, auditoría 2024-0397, p. 24):** **45,410** registros cancelados en total: **29,130** por el proceso de renovación, **16,193** por adeudos firmes fiscales o de seguridad social y **87** por actos de fiscalización de la STPS.
- **2025 (STPS, oficio 620/DGIFT/DREPSE/0644/2026, respuesta a solicitud PNT 340027100076726):** **51,604** registros cancelados mes a mes, con **13,441** personas físicas o morales que obtuvieron un nuevo registro en 2025 tras una cancelación.

| Mes (2025) | Registros cancelados |
|---|---:|
| 2025-01 | 9,479 |
| 2025-02 | 2,966 |
| 2025-03 | 17,770 |
| 2025-04 | 844 |
| 2025-05 | 1,767 |
| 2025-06 | 846 |
| 2025-07 | 9 |
| 2025-08 | 4,953 |
| 2025-09 | 8,978 |
| 2025-10 | 1,192 |
| 2025-11 | 2,281 |
| 2025-12 | 519 |
| **Total 2025** | **51,604** |

Fuente primaria del desglose 2025: [STPS oficio 620/DGIFT/DREPSE/0644/2026 (PDF)](https://repseshield.com/static/documentos/padron-repse/stps-oficio-620-DGIFT-DREPSE-0644-2026.pdf).

---

## 3. Omisión de ICSOE y SISUB (ASF, auditoría 2024-0397, pp. 12, 16 y 17)

| Cuatrimestre 2024 | Omisión ICSOE (IMSS) | Omisión SISUB (INFONAVIT) |
|---|---:|---:|
| 1.er cuatrimestre 2024 | 68.0% | 68.9% |
| 2.º cuatrimestre 2024 | 68.4% | 68.7% |
| 3.er cuatrimestre 2024 | 70.4% | 72.2% |

---

## 4. Calendario ICSOE y SISUB 2026–2027 / Quad-Monthly Deadlines

| Cuatrimestre reportado | Día legal (art. 15 A LSS / 29 Bis Ley Infonavit) | Último día hábil (ICSOE y SISUB) |
|---|---|---|
| Septiembre a diciembre de 2026 | Domingo 17 de enero de 2027 | **Lunes 18 de enero de 2027** |
| Enero a abril de 2027 | Lunes 17 de mayo de 2027 | **Lunes 17 de mayo de 2027** |
| Mayo a agosto de 2027 | Viernes 17 de septiembre de 2027 | **Viernes 17 de septiembre de 2027** |
| Septiembre a diciembre de 2027 | Lunes 17 de enero de 2028 | **Lunes 17 de enero de 2028** |

---

## 5. UMA y rango de multas REPSE (LFT Art. 1004-C)

| Año | UMA diaria (MXN) | Vigencia | Multa 2,000 UMA (MXN) | Multa 50,000 UMA (MXN) | Publicación DOF |
|---|---:|---|---:|---:|---|
| 2024 | $108.57 | 2024-02-01 a 2025-01-31 | $217,140.00 | $5,428,500.00 | [DOF 10-01-2024](https://www.dof.gob.mx/nota_detalle.php?codigo=5714085&fecha=10/01/2024) |
| 2025 | $113.14 | 2025-02-01 a 2026-01-31 | $226,280.00 | $5,657,000.00 | [DOF 10-01-2025](https://www.dof.gob.mx/nota_detalle.php?codigo=5746930&fecha=10/01/2025) |
| 2026 | $117.31 | Desde 2026-02-01 | $234,620.00 | $5,865,500.00 | [DOF 09-01-2026](https://www.dof.gob.mx/nota_detalle.php?codigo=5778072&fecha=09/01/2026) |

---

## Acerca de RepseShield / About RepseShield

**[RepseShield](https://repseshield.com)** es una plataforma de cumplimiento REPSE y gobierno de servicios especializados en México para empresas contratantes, prestadores de servicios especializados y despachos contables y laborales. Datos alojados en México (Google Cloud Querétaro).

**Cómo citar / How to cite:**
> RepseShield, «El REPSE en cifras» (2026), con datos primarios de STPS, ASF e INEGI/DOF: https://repseshield.com/guias/repse-en-cifras — Licencia [CC BY 4.0](./LICENSE).
