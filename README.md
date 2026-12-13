# 🫀 Cardiac ECG Simulator
### *Arquitectura Electrofisiológica en Tres Capas y Marco Pedagógico de Simulación Clínica (Prebriefing, Briefing y Debriefing) para la Enseñanza de Arritmias*

[![Zenodo DOI (All Versions)](https://zenodo.org/badge/DOI/10.5281/zenodo.24326144.svg)](https://doi.org/10.5281/zenodo.24326144)
[![Zenodo DOI v2.0.0](https://zenodo.org/badge/DOI/10.5281/zenodo.24326145.svg)](https://doi.org/10.5281/zenodo.24326145)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--8196--6291-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0008-8196-6291)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-ERLQOWcAAAAJ-4285F4?logo=google-scholar&logoColor=white)](https://scholar.google.com/citations?user=ERLQOWcAAAAJ&hl=es)
[![APA 7th Edition](https://img.shields.io/badge/Standard-APA_7th_Edition-blue.svg)](https://apastyle.apa.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Demo](https://img.shields.io/badge/Demo-probar_online-10b981)](https://lankamar.github.io/cardiac-ecg-simulator/)
[![Tests](https://github.com/lankamar/cardiac-ecg-simulator/actions/workflows/tests.yml/badge.svg)](https://github.com/lankamar/cardiac-ecg-simulator/actions/workflows/tests.yml)

> **Probalo ahora, sin instalar nada:** [simulador completo](https://lankamar.github.io/cardiac-ecg-simulator/) · [modo educativo](https://lankamar.github.io/cardiac-ecg-simulator/edu.html)

| Simulador (54 arritmias, 4 derivaciones en pantalla) | Modo educativo (mediciones en cuadros y mecanismo) |
|---|---|
| ![Simulador ECG mostrando ritmo sinusal normal en DII](docs/img/demo-simulador.png) | ![Modo educativo con mediciones de PR, QRS y QT en cuadros](docs/img/demo-educativo.png) |

## Qué problema resuelve y para quién

Quien aprende a leer un electrocardiograma en enfermería crítica o en medicina suele hacerlo con tiras estáticas impresas y clases expositivas, un formato con menor retención que la práctica activa (Ardekani et al., 2023; Tubaishat & Tawalbeh, 2015). Este simulador genera en tiempo real los trazados de 54 arritmias y el ritmo sinusal, para que el estudiante practique el reconocimiento dentro de un ciclo de simulación clínica con prebriefing y debriefing, sin exponer a pacientes durante la curva de aprendizaje.

**Destinatarios:** estudiantes y profesionales de enfermería de cuidados críticos, estudiantes de medicina y docentes de simulación clínica.

- **Autor:** Lic. Marcelo Omar Lancry Kamycki
- **Filiación Institucional:** Hospital de Clínicas «José de San Martín», Universidad de Buenos Aires (UBA) · Centro de Innovación en Tecnología y Pedagogía (CITEP–UBA)
- **ORCID:** [https://orcid.org/0009-0008-8196-6291](https://orcid.org/0009-0008-8196-6291)
- **Google Académico:** [https://scholar.google.com/citations?user=ERLQOWcAAAAJ&hl=es](https://scholar.google.com/citations?user=ERLQOWcAAAAJ&hl=es)
- **Sitio Institucional:** [https://lankamar.github.io/](https://lankamar.github.io/)
- **DOI Zenodo (Todas las versiones):** [https://doi.org/10.5281/zenodo.24326144](https://doi.org/10.5281/zenodo.24326144)
- **DOI Versión 2.0.0 (APA 7.ª ed. Verificada):** [https://doi.org/10.5281/zenodo.24326145](https://doi.org/10.5281/zenodo.24326145)
- **Paper Completo en PDF (Norma APA 7.ª ed.):** [paper/Kamycki_2026_Cardiac_ECG_Simulator.pdf](paper/Kamycki_2026_Cardiac_ECG_Simulator.pdf)
- **Guía de Simulación Clínica (Prebriefing, Briefing y Debriefing):** [docs/SIMULACION_PREBRIEFING_DEBRIEFING.md](docs/SIMULACION_PREBRIEFING_DEBRIEFING.md)

---

## Resumen Académico (Norma APA 7.ª Edición)

La interpretación rápida y precisa de arritmias cardíacas constituye una competencia crítica en enfermería de cuidados intensivos y medicina clínica; sin embargo, la enseñanza basada únicamente en clases magistrales y trazados estáticos presenta limitaciones documentadas en la retención del conocimiento y la transferencia diagnóstica (Ardekani et al., 2023; Tubaishat & Tawalbeh, 2015; Viljoen et al., 2020). Enmarcado en la Metodología de Investigación en Ciencia del Diseño (DSRM; Peffers et al., 2007), **Cardiac ECG Simulator** implementa un motor de simulación electrocardiográfica en Python de 12 derivaciones estándar que integra 54 arritmias cardíacas (además del ritmo sinusal normal) sobre una arquitectura superpuesta de tres capas fisiológicas: `SimpleLayer` (tablas de morfología), `IntermediateLayer` (modelos paramétricos) y `RealisticLayer` (ecuaciones iónicas adaptadas de Hodgkin & Huxley, 1952), contextualizada en la síntesis matemática de señales ECG (McSharry et al., 2003). Su uso educativo se articula explícitamente con los estándares internacionales de simulación clínica: **Prebriefing** (Preparación y Briefing; INACSL Standards Committee et al., 2021a), ejecución del escenario simulado y **Debriefing** estructurado mediante los marcos **PEARLS** (Eppich & Cheng, 2015) y *Debriefing with Good Judgment* (INACSL Standards Committee et al., 2021b; Rudolph et al., 2006).

---

## Ciclo Pedagógico de Simulación Clínica (INACSL 2021 + PEARLS)

1. **Prebriefing — Preparación:** Entrega previa de objetivos de aprendizaje, guía de las 54 arritmias (`docs/research/arrhythmias-54-types.md`) y criterios basales de lectura ECG (INACSL Standards Committee et al., 2021a).
2. **Prebriefing — Briefing:** Contrato de ficción, seguridad psicológica, orientación a las 12 derivaciones y a la capa activa (`simple`, `intermediate`, `realistic`), y asignación de roles (Rudolph et al., 2006).
3. **Escenario Simulado:** Generación y transición dinámica de trazados ECG en tiempo real.
4. **Debriefing Estructurado:** Sesión reflexiva en 4 fases (Reacción, Descripción, Análisis *Advocacy-Inquiry*, Resumen/Aplicación) bajo **PEARLS** (Eppich & Cheng, 2015) e **INACSL** (INACSL Standards Committee et al., 2021b).

Ver desarrollo completo en [docs/SIMULACION_PREBRIEFING_DEBRIEFING.md](docs/SIMULACION_PREBRIEFING_DEBRIEFING.md) y [docs/PROPOSITO.md](docs/PROPOSITO.md).

---

## Arquitectura Técnica de 3 Capas y Uso Rápido

- **54 Arritmias + Ritmo Sinusal Normal** (`55` entradas en `src/arrhythmias/types.py`) y **12 derivaciones estándar** (`I, II, III, aVR, aVL, aVF, V1–V6`).
- **Simple Layer** (`src/layers/simple_layer.py`): tablas morfológicas (`< 1 ms` de latencia).
- **Intermediate Layer** (`src/layers/intermediate_layer.py`): modelos paramétricos (`10–100 ms`).
- **Realistic Layer** (`src/layers/realistic_layer.py`): ecuaciones iónicas de Hodgkin y Huxley (1952) con compuertas `m, h, n` y canales `Na+`, `K+`, `Leak`.

Demo web local: abrí `web/index.html` o `web/edu.html` en el navegador.

```bash
git clone https://github.com/lankamar/cardiac-ecg-simulator.git
cd cardiac-ecg-simulator
pip install -e .
pytest tests/ -v
```

```python
from src.core.simulator import CardiacSimulator
from src.arrhythmias import ArrhythmiaType

sim = CardiacSimulator(layer='simple')
ecg = sim.generate(
    arrhythmia=ArrhythmiaType.SUPRA_TACHY_ATRIAL_FIBRILLATION,
    duration_seconds=10,
    leads=['II', 'V1', 'V5']
)
ecg.plot()
```

---

## Decisiones de diseño y por qué

1. **Tres capas fisiológicas en lugar de un solo modelo.** La docencia necesita respuesta inmediata y la investigación necesita rigor iónico, y un único modelo no da las dos cosas. Por eso hay tres capas intercambiables con la misma interfaz (`BaseLayer`): tablas morfológicas (menos de 1 ms), modelos paramétricos (10–100 ms) y ecuaciones de Hodgkin y Huxley (segundos).
   - *Alternativa descartada:* usar solo Hodgkin y Huxley, demasiado lento para el aula.
2. **Un registro central de arritmias.** Cada arritmia es un valor del enumerado `ArrhythmiaType`, con sus parámetros en `ARRHYTHMIA_REGISTRY`. Así se agrega una arritmia sin tocar las capas, y las pruebas recorren las 55 entradas automáticamente.
3. **Demo web separada del motor Python.** La web (`web/`) es HTML y JavaScript estático para que cualquier estudiante la abra desde el navegador sin instalar Python. Esto tiene un costo: la web reimplementa las morfologías en JavaScript y no llama al motor Python. Las dos versiones pueden divergir (ver «Límites»).
4. **Ciencia del Diseño (DSRM) como método.** El simulador se trata como un artefacto que se diseña, se demuestra y se evalúa (Peffers et al., 2007), no como un producto terminado.
5. **Licencia MIT y DOI en Zenodo.** Esto permite reutilizarlo en docencia con atribución, y la autoría y la fecha quedan registradas de forma persistente.

## Estado, límites y próximos pasos

- **Pruebas:** 45 pruebas automatizadas que recorren las 55 entradas del registro y las tres capas; integración continua en Python 3.11, 3.12 y 3.13, con verificación de tipos (mypy) y lint (flake8).
- **Evaluación con estudiantes:** todavía no está documentada en este repositorio. Corresponde a la fase de evaluación del ciclo DSRM y es el próximo paso.
- **Coherencia web y motor:** la demo web y el motor Python implementan las morfologías por separado. Unificarlas, por ejemplo exportando plantillas desde Python, es una mejora pendiente.
- **Precisión clínica:** las morfologías son didácticas y no reemplazan trazados reales ni sirven para diagnóstico.
- **Próximos pasos:** evaluación con estudiantes, unificación de la demo web con el motor Python y visualización 3D del recorrido eléctrico, según la visión de escala del proyecto.

## Cómo se construyó

El código se desarrolló con asistencia de agentes de IA bajo un método propio: primero se especifican el problema y los criterios de aceptación, después se prototipa, y cada salida se revisa y se prueba antes de integrarla. Las decisiones de diseño, el marco pedagógico y la selección de evidencia son del autor. La historia de commits muestra el recorrido: estructura inicial, 10 arritmias prioritarias, las 54 completas, la capa de Hodgkin y Huxley, la interfaz web y la versión académica 2.0.0.

## Historia del proyecto

Este repositorio es la tercera generación de una línea de simuladores que el autor viene desarrollando desde noviembre de 2025:

- [`ecg-simulator`](https://github.com/lankamar/ecg-simulator) (nov. 2025): simulador web de 12 derivaciones para formación de enfermería, con [demo online](https://ecg-simulator2.vercel.app). Incorpora la base teórica de un libro de electrocardiografía, en colaboración con el Lic. Cuence.
- [`ECG-Simulator-V0-Beta`](https://github.com/lankamar/ECG-Simulator-V0-Beta) (nov. 2025, archivado): versión mobile-first.
- [`ecg-simulator-v1-archive`](https://github.com/lankamar/ecg-simulator-v1-archive) (archivado): primera versión, conservada como registro del proceso.
- **`cardiac-ecg-simulator`** (dic. 2025 – hoy): motor científico en Python con tres capas y marco INACSL.
- Rama derivada: [`shock-room-simulator`](https://github.com/lankamar/shock-room-simulator) (2026), monitor multiparamétrico para escenarios de UTI.

---

## Cómo citar este trabajo (Norma APA 7.ª Edición)

> Lancry Kamycki, M. O. (2026). *Cardiac ECG Simulator: Arquitectura electrofisiológica en tres capas y marco pedagógico de simulación clínica (Prebriefing, Briefing y Debriefing) para la enseñanza de arritmias* (Version 2.0.0). Zenodo. https://doi.org/10.5281/zenodo.24326145

---

## Referencias Bibliográficas (Norma APA 7.ª Edición)

- Ardekani, A., Hider, A. M., Rastegar Kazerooni, A. A., Hosseini, S. A., Roshanshad, A., Amini, M., & Kojuri, J. (2023). Surfing the clinical trials of ECG teaching to medical students: A systematic review. *Journal of Education and Health Promotion*, *12*, Article 107. https://doi.org/10.4103/jehp.jehp_780_22
- Eppich, W., & Cheng, A. (2015). Promoting Excellence and Reflective Learning in Simulation (PEARLS): Development and rationale for a blended approach to health care simulation debriefing. *Simulation in Healthcare*, *10*(2), 106–115. https://doi.org/10.1097/SIH.0000000000000072
- Hodgkin, A. L., & Huxley, A. F. (1952). A quantitative description of membrane current and its application to conduction and excitation in nerve. *The Journal of Physiology*, *117*(4), 500–544. https://doi.org/10.1113/jphysiol.1952.sp004764
- INACSL Standards Committee, McDermott, D. S., Ludlow, J., Horsley, E., & Meakim, C. (2021a). Healthcare Simulation Standards of Best Practice™ Prebriefing: Preparation and Briefing. *Clinical Simulation in Nursing*, *58*, 9–13. https://doi.org/10.1016/j.ecns.2021.08.008
- INACSL Standards Committee, Decker, S., Alinier, G., Crawford, S. B., Gordon, R. M., Jenkins, D., & Wilson, C. (2021b). Healthcare Simulation Standards of Best Practice™ The Debriefing Process. *Clinical Simulation in Nursing*, *58*, 27–32. https://doi.org/10.1016/j.ecns.2021.08.011
- McSharry, P. E., Clifford, G. D., Tarassenko, L., & Smith, L. A. (2003). A dynamical model for generating synthetic electrocardiogram signals. *IEEE Transactions on Biomedical Engineering*, *50*(3), 289–294. https://doi.org/10.1109/TBME.2003.808805
- Peffers, K., Tuunanen, T., Rothenberger, M. A., & Chatterjee, S. (2007). A design science research methodology for information systems research. *Journal of Management Information Systems*, *24*(3), 45–77. https://doi.org/10.2753/MIS0742-1222240302
- Rudolph, J. W., Simon, R., Dufresne, R. L., & Raemer, D. B. (2006). There’s no such thing as “nonjudgmental” debriefing: A theory and method for debriefing with good judgment. *Simulation in Healthcare*, *1*(1), 49–55. https://doi.org/10.1097/01266021-200600110-00006
- Tubaishat, A., & Tawalbeh, L. I. (2015). Effect of cardiac arrhythmia simulation on nursing students’ knowledge acquisition and retention. *Western Journal of Nursing Research*, *37*(9), 1160–1174. https://doi.org/10.1177/0193945914545134
- Viljoen, C. A., Millar, R. S., Manning, K., & Burch, V. C. (2020). Effectiveness of blended learning versus lectures alone on ECG analysis and interpretation by medical students. *BMC Medical Education*, *20*(1), Article 488. https://doi.org/10.1186/s12909-020-02403-y

---

*Investigación de Marcelo, basada en evidencia y a la espera de la revisión de sus pares.*
