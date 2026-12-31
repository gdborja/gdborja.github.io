# Plan de cumplimiento y ciberseguridad para una pyme TIC

**Autor:** [Tu nombre] · Máster de FP en Seguridad en Tecnologías de la Información · Módulo de Normativa

> Caso práctico académico. La empresa **AtlánticoTI** y sus datos son ficticios. Versiones de las normas revisadas a diciembre de 2026.

## Índice

1. [Mapa normativo](#1-mapa-normativo)
2. [Las normas en detalle](#2-las-normas-en-detalle)
3. [El caso práctico](#3-el-caso-práctico)
4. [Análisis de riesgos](#4-análisis-de-riesgos)
5. [Declaración de aplicabilidad](#5-declaración-de-aplicabilidad-extracto)
6. [Continuidad de negocio](#6-continuidad-de-negocio)
7. [Simulacro de ransomware](#7-simulacro-ransomware-un-viernes-por-la-tarde)
8. [Plan de implantación](#8-plan-de-implantación)
9. [Conclusiones](#9-conclusiones)

## 1. Mapa normativo

| Norma | Materia | ¿Certificable? | Uso en este proyecto |
| --- | --- | --- | --- |
| ISO/IEC 27001:2022 | Seguridad de la información (SGSI) | Sí | Eje del plan |
| ISO/IEC 27002:2022 | Controles de seguridad | No | Selección de controles |
| ISO 31000:2018 | Gestión del riesgo | No | Método de análisis |
| ISO 22301:2019 | Continuidad de negocio | Sí | Recuperación |
| ISO 37301:2021 | Compliance | Sí | Obligaciones legales |
| ISO 37001:2025 | Antisoborno | Sí | Contratación pública |
| UNE 19601:2025 | Compliance penal (norma española) | Sí | Prevención de delitos |
| ISO 26000:2010 | Responsabilidad social | No | Ética y partes interesadas |

```mermaid
flowchart TD
    A[ISO 37301<br>Compliance] --> B[UNE 19601<br>Penal]
    A --> C[ISO 37001<br>Antisoborno]
    D[ISO 31000<br>Riesgo] --> E[ISO/IEC 27001<br>Seguridad]
    D --> A
    E --> F[ISO/IEC 27002<br>Controles]
    E --> G[ISO 22301<br>Continuidad]
```

El diagrama muestra cómo las relaciono en este proyecto; no es una jerarquía oficial.

### Estructura común

Las normas de sistemas de gestión (27001, 22301, 37301 y 37001) comparten una estructura de alto nivel, lo que permite integrarlas en un solo sistema:

| Cláusula | Pregunta que responde | Fase PHVA |
| --- | --- | --- |
| 4. Contexto | ¿Quiénes somos y quién nos exige qué? | Planificar |
| 5. Liderazgo | ¿Se compromete la dirección? | Planificar |
| 6. Planificación | ¿Qué riesgos y objetivos tenemos? | Planificar |
| 7. Apoyo | ¿Con qué recursos, competencias y documentos? | Hacer |
| 8. Operación | ¿Cómo lo ejecutamos? | Hacer |
| 9. Evaluación del desempeño | ¿Funciona? | Verificar |
| 10. Mejora | ¿Qué corregimos? | Actuar |

## 2. Las normas en detalle

### ISO/IEC 27001:2022 · Seguridad de la información

**Objetivo:** proteger la **confidencialidad, integridad y disponibilidad** de la información mediante un sistema basado en el riesgo.

- **Qué exige:** definir el alcance, evaluar y tratar los riesgos, fijar objetivos, auditar internamente y revisar el sistema desde la dirección.
- **Anexo A:** 93 controles de referencia. Se eligen según el riesgo y se justifican en la **Declaración de Aplicabilidad**.
- **Enmienda de 2024:** obliga a considerar si el cambio climático es relevante para el sistema.
- **En AtlánticoTI:** es la base sobre la que se integran las demás y ayuda a cumplir el ENS, aunque no lo sustituye.

### ISO/IEC 27002:2022 · Controles de seguridad

**Objetivo:** explicar cómo aplicar los controles. La 27001 dice qué debe cumplir el sistema; la 27002 orienta sobre cómo.

| Tema | Controles | Ejemplo |
| --- | --- | --- |
| Organizativos (5) | 37 | Control de acceso, proveedores, incidentes |
| Personas (6) | 8 | Concienciación y formación |
| Físicos (7) | 14 | Perímetros y monitorización |
| Tecnológicos (8) | 34 | Copias, registros, criptografía |

Frente a la versión anterior, pasa de 114 a 93 controles e incorpora 11 nuevos, como inteligencia de amenazas, seguridad en la nube y prevención de fuga de datos.

### ISO 31000:2018 · Gestión del riesgo

**Objetivo:** dar un método común para decidir con incertidumbre. Ofrece principios, un marco y un proceso:

1. Definir alcance, contexto y criterios.
2. Identificar, analizar y valorar los riesgos.
3. Tratarlos: evitar, reducir, compartir o aceptar.
4. Hacer seguimiento, comunicar y registrar durante todo el proceso.

### ISO 22301:2019 · Continuidad de negocio

**Objetivo:** seguir prestando los servicios críticos durante una interrupción y recuperarse en un plazo aceptable.

- **Piezas clave:** análisis de impacto (BIA), evaluación de riesgos, estrategias, planes y ejercicios.
- **Métricas:** RTO (tiempo de recuperación) y RPO (pérdida de datos admisible).
- **Estado:** vigente la edición de 2019 con su enmienda de 2024; hay una tercera edición en preparación.

### ISO 37301:2021 · Sistema de gestión de compliance

**Objetivo:** identificar las obligaciones de la organización, cumplirlas y demostrarlo. Sustituye a la ISO 19600, que solo daba directrices.

- **Piezas clave:** registro de obligaciones, evaluación de riesgos de incumplimiento, función de compliance, canal para plantear inquietudes y cultura de cumplimiento.
- **En AtlánticoTI:** un registro único con RGPD, ENS, contratos y Código Penal, con un responsable por obligación.

### ISO 37001:2025 · Antisoborno

**Objetivo:** prevenir, detectar y responder al soborno.

- **Piezas clave:** política antisoborno, función antisoborno, diligencia debida sobre terceros, controles financieros y no financieros, y canal de denuncias.
- **Transición:** los certificados según la versión de 2016 tienen hasta febrero de 2027 para adaptarse.
- **En AtlánticoTI:** registro de regalos e invitaciones y declaración de conflictos de interés en licitaciones.

### UNE 19601:2025 · Compliance penal

**Objetivo:** prevenir delitos en la organización, en línea con el artículo 31 bis del Código Penal.

- **Piezas clave:** mapa de riesgos penales, órgano de compliance, controles, canal de denuncias, régimen disciplinario y verificación periódica.
- **Límite:** tener el certificado no garantiza la exención de responsabilidad; la valora un juez.

### ISO 26000:2010 · Responsabilidad social

**Objetivo:** orientar un comportamiento ético y sostenible. No contiene requisitos ni es certificable.

- **Principios:** rendición de cuentas, transparencia, comportamiento ético y respeto a las partes interesadas, la legalidad, la normativa internacional de comportamiento y los derechos humanos.
- **Materias fundamentales:** gobernanza, derechos humanos, prácticas laborales, medio ambiente, prácticas justas de operación, consumidores y comunidad.

## 3. El caso práctico

**AtlánticoTI** es una empresa de Tenerife con 25 personas. Presta soporte, alojamiento en la nube y mantenimiento de aplicaciones a ayuntamientos y empresas privadas, y trata datos personales por encargo de sus clientes.

**Alcance:** servicios de alojamiento y soporte, sistemas que los sostienen, personal y proveedores que intervienen.

| Parte interesada | Qué espera |
| --- | --- |
| Ayuntamientos | Disponibilidad, cumplimiento del ENS y aviso de incidentes |
| Ciudadanía | Protección de sus datos |
| Dirección | Continuidad del negocio y menor riesgo legal |
| Plantilla | Normas claras y formación |
| Proveedores | Requisitos de seguridad definidos |

| Obligación | Cómo le afecta |
| --- | --- |
| RGPD y LOPDGDD | Contratos de encargado, medidas de seguridad y aviso de brechas |
| ENS (RD 311/2022) | Aplica a los servicios al sector público. Se supone categoría MEDIA, que requiere auditoría de certificación |
| Código Penal, art. 31 bis | Posible responsabilidad penal de la persona jurídica |
| Ley 2/2023 | Con 25 personas no tiene obligación general de canal de denuncias; se propone como buena práctica |
| Directiva NIS2 | España no la había transpuesto en diciembre de 2026. Por tamaño quedaría en principio fuera; revisar al publicarse la ley |

## 4. Análisis de riesgos

Probabilidad (P) e impacto (I) de 1 a 5. Riesgo = P × I. Se acepta hasta 8. El residual es una estimación tras aplicar los controles.

| ID | Riesgo | Inherente | Tratamiento | Residual | Responsable |
| --- | --- | --- | --- | --- | --- |
| R1 | Ransomware en el alojamiento | 4 × 5 = 20 | Reducir: 8.7, 8.8, 8.13 | 2 × 4 = 8 | Sistemas |
| R2 | Robo de credenciales por phishing | 4 × 4 = 16 | Reducir: 6.3, 8.5 | 2 × 3 = 6 | Seguridad |
| R3 | Acceso indebido a datos personales | 3 × 4 = 12 | Reducir: 5.15, 8.15 | 2 × 3 = 6 | Seguridad |
| R4 | Caída del proveedor de nube | 2 × 5 = 10 | Reducir: 5.23, 5.30 | 2 × 3 = 6 | Operaciones |
| R5 | Soborno en una licitación | 2 × 5 = 10 | Reducir: controles ISO 37001 | 1 × 5 = 5 | Compliance |

## 5. Declaración de aplicabilidad (extracto)

Es un extracto ilustrativo; la declaración completa debe tratar los 93 controles.

| Control | Nombre | ¿Aplica? | Justificación | Evidencia |
| --- | --- | --- | --- | --- |
| 5.15 | Control de acceso | Sí | R3 | Matriz de permisos revisada |
| 5.23 | Seguridad en servicios en la nube | Sí | R4 | Evaluación del proveedor |
| 5.24 | Preparación ante incidentes | Sí | ENS y RGPD | Procedimiento de respuesta |
| 5.30 | Preparación TIC para la continuidad | Sí | R4 | Informe de pruebas |
| 6.3 | Concienciación y formación | Sí | R2 | Registro de asistencia |
| 8.5 | Autenticación segura | Sí | R2 | Informe de cobertura MFA |
| 8.7 | Protección contra malware | Sí | R1 | Consola antimalware |
| 8.8 | Gestión de vulnerabilidades técnicas | Sí | R1 | Informes de escaneo y parches |
| 8.13 | Copias de seguridad | Sí | R1 | Pruebas de restauración |
| 8.15 | Registro de eventos | Sí | R3 | Registros centralizados |
| 8.24 | Uso de criptografía | Sí | Datos personales | Política de cifrado |

## 6. Continuidad de negocio

| Servicio | RTO | RPO | Estrategia |
| --- | --- | --- | --- |
| Alojamiento de aplicaciones municipales | 4 h | 1 h | Réplica en otra región y copias inmutables |
| Soporte a usuarios | 8 h | 24 h | Teletrabajo y telefonía alternativa |
| Facturación interna | 72 h | 24 h | Restauración desde copia diaria |

El plan se prueba dos veces al año, con al menos una restauración real de copias.

## 7. Simulacro: ransomware un viernes por la tarde

1. **Contener:** aislar los equipos sin apagarlos, para conservar evidencias.
2. **Activar el comité de crisis:** dirección, seguridad, sistema y protección de datos.
3. **Avisar al cliente:** la empresa, como encargada, informa sin dilación indebida. El ayuntamiento, como responsable, notifica a la AEPD en un máximo de 72 horas salvo que sea improbable un riesgo para las personas.
4. **Notificar el incidente:** por los cauces del ENS al CCN-CERT, en coordinación con el cliente.
5. **Recuperar:** restaurar desde copias verificadas respetando RTO y RPO.
6. **Aprender:** analizar la causa raíz, corregir y actualizar la matriz de riesgos.

## 8. Plan de implantación

| Fase | Meses | Acciones | Evidencia |
| --- | --- | --- | --- |
| Planificar | 1 a 3 | Alcance, política, roles y riesgos | Política firmada y matriz |
| Hacer | 4 a 8 | MFA, copias inmutables, formación y canal | Registros y pruebas |
| Verificar | 9 a 10 | Auditoría interna y revisión por dirección | Informe y acta |
| Actuar | 11 a 12 | Acciones correctivas y preparar certificación | Plan de acciones |

| Indicador | Meta |
| --- | --- |
| Cuentas con MFA | 100 % |
| Plantilla formada | Al menos 90 % |
| Corrección de vulnerabilidades críticas | Menos de 7 días |
| Simulacros recuperados dentro del RTO | 100 % |

## 9. Conclusiones

La prioridad es el **ENS**, obligatorio para prestar estos servicios a los ayuntamientos, apoyado en la **ISO/IEC 27001** como sistema de gestión. Después se incorporan la continuidad (ISO 22301) y el compliance (ISO 37301, ISO 37001 y UNE 19601).

**Competencias trabajadas:** distinguir obligaciones legales de normas voluntarias, analizar riesgos, seleccionar controles, planificar la continuidad y responder a un incidente.
