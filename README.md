# 🔊 Monitoreo de Ruido Ambiental Urbano

**Análisis estadístico, espectral y detección de eventos atípicos**

![Python](https://img.shields.io/badge/Python-3.x-blue) ![NumPy](https://img.shields.io/badge/NumPy-✓-informational) ![Pandas](https://img.shields.io/badge/Pandas-✓-informational) ![Matplotlib](https://img.shields.io/badge/Matplotlib-✓-informational) ![Norma](https://img.shields.io/badge/ISO%201996--1%2F-2-green)

![Serie temporal de 7 días](https://github.com/alberto-lopardo/monitoreo-ruido-ambiental-urbano/blob/main/fig1_serie_7dias.png?raw=true)

> ⚠️ **Aviso:** proyecto de portafolio con datos **100 % sintéticos** generados matemáticamente. No guarda relación con proyectos reales, clientes, metodologías propietarias ni datos confidenciales de empleadores actuales o anteriores. Las normativas citadas son de conocimiento público y su aplicación es meramente ilustrativa.

## 📋 Descripción

Pipeline completo de análisis de ruido ambiental urbano sobre una campaña simulada de 7 días continuos (168 horas, resolución horaria). El proyecto reproduce el flujo de trabajo de una consultora ambiental: desde la ingesta de datos crudos del sonómetro hasta el reporte automatizado de anomalías.

El escenario modela una zona residencial/mixta con perfil de tráfico diurno realista (doble pico mañana/tarde), ruido de fondo nocturno diferenciado y tres eventos atípicos inyectados deliberadamente para validar la detección.

## 🎯 Objetivos técnicos

- Simular la generación y limpieza de datos crudos de sonómetro.
- Calcular estadísticos horarios: Leq, L10, L90, Lmax, Lmin.
- Comparar los niveles contra valores de referencia **ilustrativos** (55 dBA diurno / 50 dBA nocturno). ISO 1996 no fija límites: en un caso real se aplican los de la norma local según la zona.
- Detectar automáticamente anomalías por tres criterios independientes.
- Generar visualizaciones publicables y un reporte de consola estructurado.

## 📊 Visualizaciones generadas

| Figura | Contenido |
|---|---|
| `fig1_serie_7dias.png` | Serie temporal 7 días: Leq, Lmax, L90 y anomalías etiquetadas |
| `fig2_perfil_horario.png` | Perfil horario promedio de 24 h con banda L10–L90 |
| `fig3_espectro_tob.png` | Espectro en bandas de tercio de octava (diurno / nocturno / 24 h) |
| `fig4_heatmap.png` | Mapa de calor hora × frecuencia (espectro-temporal) |
| `fig5_dashboard.png` | Dashboard de 4 paneles: excedencia, estadísticos, curva Ln, tabla de anomalías |

## 🔍 Lógica de detección de anomalías

Se implementan tres criterios de detección. **A** y **C** comparan contra valores de referencia ilustrativos; **B** es una heurística propia para marcar eventos impulsivos, no un límite normativo (el tratamiento formal del ruido impulsivo está en ISO 1996-1). Además de los 3 eventos inyectados, el criterio A marca horas nocturnas en las que el Leq sintético supera 50 dBA.

```text
Criterio A — Superación del Leq de referencia
  Nocturno (22–07 h): Leq > 50 dBA
  Diurno   (07–22 h): Leq > 55 dBA

Criterio B — Evento impulsivo nocturno (heurística)
  (Lmax − L90) > 20 dB en período nocturno

Criterio C — Superación de Lmax absoluto nocturno
  Lmax > 65 dBA en período nocturno
```

**Eventos inyectados para validar la detección:**

- 03/10 03:00: recolección nocturna de residuos (+18 dB Lmax)
- 05/10 02:00: evento social / música amplificada (+22 dB Lmax)
- 06/10 06:00: inicio anticipado de obra (+15 dB Lmax)

## ⚙️ Tecnologías

| Librería | Uso |
|---|---|
| NumPy | Generación de señales sintéticas y operaciones vectoriales |
| Pandas | Estructura de datos, agrupación horaria, exportación CSV |
| Matplotlib | Todas las visualizaciones (serie temporal, heatmap, dashboard) |
| SciPy | Estadísticos, percentiles, interpolación |

## 🚀 Instalación y uso

```bash
# Clonar el repositorio
git clone https://github.com/alberto-lopardo/monitoreo-ruido-ambiental-urbano.git
cd monitoreo-ruido-ambiental-urbano

# Instalar dependencias
pip install numpy pandas matplotlib scipy

# Ejecutar
python monitoreo_acustico_urbano.py
```

Las figuras se guardan automáticamente junto al script. Para exportar el dataset sintético, descomenta la última línea del script.

## 📐 Normativa de referencia

- **ISO 1996-1:2016**: descripción, medición y evaluación del ruido ambiental.
- **ISO 1996-2:2017**: determinación de los niveles de ruido ambiental.
- **DS 38/11 (Chile)**: norma de emisión de ruidos molestos generados por fuentes fijas (referencia general; los valores del proyecto son ilustrativos).

## 👤 Autor

**Alberto Lopardo**, Especialista en Acústica y Análisis de Señales · [LinkedIn](https://www.linkedin.com/in/alberto-lopardo-acustica/)

*Proyecto de portafolio con datos 100 % sintéticos, sin relación con mediciones reales.*
