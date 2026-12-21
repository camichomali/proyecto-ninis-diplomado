# ¿Quiénes son los NINIs y cómo llegar a ellos?
**Diplomado en Data Science para las Ciencias Sociales · Machine Learning · UDP**  
**Integrantes:** Natalia Llaumett Legua · Camila Chomali · Maximiliano Correa  
**Fecha:** 22 de diciembre de 2026

---

## Lámina 1: Problema, Pregunta y Objetivos

### El problema
* En abril-junio de 2025, el **13,2%** de los jóvenes chilenos de 15 a 24 años no estudiaba ni trabajaba (**NINI**), un problema estructural y desigual: afecta al **21,8%** del quintil más pobre frente al **6%** del más alto (Casen 2022 / OCEC UDP).
* **No todos los NINIs son iguales:** solo el **4,5%** está desocupado buscando empleo y el **8,8%** está inactivo (concentrado en mujeres por labores de cuidado no remunerado). Tratarlos como un grupo homogéneo genera políticas mal focalizadas.

### Pregunta de investigación
> *¿Qué características individuales y del hogar permiten predecir que un joven de 15 a 29 años no estudie ni trabaje en Chile, y qué distingue a los distintos tipos de NINI?*

### Objetivo general
Construir y comparar modelos de clasificación que identifiquen a los jóvenes con mayor probabilidad de ser NINI y distingan el tipo de NINI, para diseñar y focalizar intervenciones diferenciadas.

---

## Lámina 2: Fuente de Datos y Variables

### Fuente y muestra
* **Base pública:** Encuesta **Casen 2024** (Ministerio de Desarrollo Social y Familia). Se elige por ser la más reciente, tener representatividad nacional/regional e incluir información del hogar (a diferencia de la ENE).
* **Unidad de observación:** Jóvenes de **15 a 29 años** (definición oficial en Chile; se incluye prueba de robustez con 15 a 24 años para comparar con cifras INE/OIT).

### Variables objetivo (2 etapas)
| Etapa | Variable | Definición en Casen 2024 | Intervención asociada |
| :--- | :--- | :--- | :--- |
| **Etapa 1 (Binaria)** | **Y₁: NINI** | `asiste = 2` y (`activ = 2` o `3`) | Focalización general |
| **Etapa 2 (Multiclase)** | **Y₂: Desocupado** | `activ = 2` (busca trabajo) | Intermediación laboral y capacitación |
| **Etapa 2 (Multiclase)** | **Y₂: Inactivo por cuidados** | `activ = 3` y `o7 = 3, 4, 5 o 10` | Salas cuna y sistema de cuidados |
| **Etapa 2 (Multiclase)** | **Y₂: Inactivo por otras razones** | `activ = 3` y otro valor de `o7` | Reinserción educativa, salud y apoyo |

### Variables predictoras (X)
* **Individuales:** sexo (`sexo`), edad (`edad`), escolaridad (`esc`), hijos nacidos vivos (`s5 > 0`), discapacidad (`disc_wg`), condición migrante (`lugar_nac`) y pueblo indígena (`pueblos_indigenas`).
* **Hogar:** quintil de ingreso autónomo ajustado (`qaut` sin ingreso laboral del joven), escolaridad del jefe de hogar (`pco1 = 1`), niños < 6 años, personas > 60 años (`may60c`), persona dependiente (`depen_fun = 1`) y tamaño del hogar (`numper`).
* **Territorio:** región (`region`) y zona urbana/rural (`area`).
* **Excluidas (para evitar fuga de información):** módulo de trabajo (`o1` a `o33`), ingreso laboral propio (`ytrabajocor`, `yoprcor`) y razón de no asistencia (`e5a`).

---

## Lámina 3: Metodología de Machine Learning

### Enfoque y modelos (Flujo del módulo)
* **Partición:** **70% entrenamiento / 30% prueba**, estratificada (`createDataPartition`) y con semilla fija (`set.seed`).
* **Etapa 1 (Binaria):**
  1. **Baseline:** predice siempre la clase mayoritaria ("no NINI", ~85% de acierto pero **0% sensibilidad**).
  2. **Lasso Logístico** (`glmnet` / `cv.glmnet`): selecciona variables y muestra dirección del efecto.
  3. **Árbol de clasificación (CART)** (`rpart`): genera reglas interpretables de perfiles de riesgo.
  4. **Random Forest:** reduce varianza y mide importancia de variables.
* **Etapa 2 (Multiclase entre NINIs):** comparación entre **baseline**, **CART** y **Random Forest**.

### Evaluación y cuidados metodológicos
* **Métrica principal:** **Sensibilidad (Recall)** — lo más grave para focalizar es no detectar a un NINI (falso negativo) — complementada con **Precisión**, **Especificidad** y **Balanced Accuracy**.
* **Cuidados clave:** ajuste de desbalance de clases (umbral de probabilidad o pesos dentro de *train*), construcción del quintil del hogar sin el ingreso del joven, uso de factor de expansión solo en descriptivos y lectura predictiva (no causal).
```[cite: 1]
