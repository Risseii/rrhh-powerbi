# Análisis de gestión de talento y rotación de personal
## 1. 📝 INTRODUCCIÓN
El presente informe analiza la situación actual de la fuerza laboral de la organización, con especial énfasis en la retención de talento, compensación, clima organizacional, satisfacción laboral y factores asociados a la rotación de personal. Este documento proporciona una hoja de ruta estratégica para optimizar la gestión del capital humano y mitigar los riesgos asociados a la fuga de conocimiento clave.

## 2. 🔍 DEFINICIÓN DEL PROBLEMA
La organización presenta una crisis de retención caracterizada por una tasa de rotación del 16.1%, lo que se traduce en la pérdida de 237 profesionales. Los desafíos principales se desglosan a continuación:
-	**Impacto financiero de la rotación:** El costo estimado de reemplazar a las personas que se fueron asciende a $20.4 millones (1.5 veces su salario anual).
-	**Fuga de capital técnico:** Existe una salida masiva en roles técnicos críticos, destacando 62 bajas en Laboratory Technician y 47 en Research Scientist, lo que compromete la capacidad de innovación en el departamento de R&D.
-	**Inestabilidad en el área de ventas:** El rol de Sales Representative tiene una rotación del 39.8% y el 50.6% de su personal cumple al menos 2 de los 3 factores de riesgo de fuga.
-	**Sobrecarga y bienestar:** El 28.3% del personal hace horas extra, y su rotación (30.5%) triplica la de quienes no las hacen (10.4%). El Índice de Bienestar Global se sitúa en 64.11, por debajo de la meta de 75.
-	**Estancamiento y desconexión de nuevos talentos:** El 80% de los nuevos empleados en Human Resources abandonan la empresa antes de los 2 años, lo que apunta a fallas en el proceso de integración. Además, los Managers promedian 4.8 años sin promoción.

## 3. ❓ PREGUNTAS DE NEGOCIO
Para abordar estos desafíos, el análisis se estructura en torno a las siguientes preguntas estratégicas:

**3.1 Rotación y Retención**
-	¿Cuál es la tasa de rotación actual y cómo ha evolucionado?
-	¿Qué departamentos y roles presentan mayor rotación?
-	¿Cuáles son los factores predictivos de fuga de talento?

**3.2 Compensación y Equidad**
-	¿Existe brecha salarial por género?
-	¿La compensación está alineada con el mercado y roles?
-	¿Cómo impacta la compensación en la retención?

**3.3 Satisfacción y Bienestar**
-	¿Cuál es el nivel de satisfacción laboral general?
-	¿Cómo se relaciona la satisfacción con la rotación?
-	¿El balance vida-trabajo es adecuado?

**3.4 Desarrollo Profesional**
-	¿Qué porcentaje de empleados recibe capacitación?
-	¿Cuál es el tiempo promedio sin promoción?
-	¿Existen oportunidades de crecimiento claras?

## 4. 🛠️ TECNOLOGÍAS
El proyecto integra un stack tecnológico para la gestión, transformación y visualización de datos:
-	**Microsoft Power BI Desktop:** Herramienta principal para modelado de datos, análisis y visualización interactiva.
-	**Power Query:** Lenguaje para transformaciones ETL y preparación de datos.
-	**DAX (Data Analysis Expressions):** 58 medidas calculadas para los indicadores.

## 5. ⚙️ PROCESAMIENTO DE DATOS (ETL)
El proceso ETL (Extract, Transform, Load) implementado garantiza la calidad, consistencia e integridad de los datos.

**5.1 Extracción**
Los datos provienen del dataset público *IBM HR Analytics Employee Attrition & Performance*, un conjunto de datos ficticio creado por IBM con 1,470 empleados y 35 variables (perfil, puesto, compensación, trayectoria, clima laboral y si el empleado dejó la empresa). Se carga desde un archivo CSV.

> **Nota sobre los datos:** el dataset original es una foto en un único momento y no incluye fechas. Para analizar la rotación en el tiempo se simuló una **fecha de salida** para los 237 empleados que se fueron: un día laborable entre enero de 2024 y diciembre de 2025, con más salidas en enero y en verano y un reparto anual del 45% en 2024 y 55% en 2025, que refleja el supuesto del caso de que la fuga va en aumento. Los análisis por año o mes dependen de este supuesto; el resto de resultados sale de los datos originales.

**5.2 Transformación**
-	Verificación de calidad: sin valores nulos ni empleados duplicados.
-	Eliminación de columnas constantes sin valor analítico (EmployeeCount, Over18, StandardHours).
-	Conversión de escalas numéricas en etiquetas legibles (por ejemplo, satisfacción 1 a 4: Low, Medium, High, Very High; nivel 1 a 5: Entry a Executive).
-	Creación de las tablas de dimensiones con sus claves.
-	Creación de la tabla calendario (2024 a 2025).
-	Creación de los campos "Grupo de edad" y "Tramo salarial" mediante segmentación.
-	Parámetro con la ruta del archivo de origen, para cambiar la fuente en un solo lugar.

**5.3 Carga**
Los datos transformados se cargan en el modelo semántico.

## 6. 🏗️ MODELADO DE DATOS
El modelo implementa una arquitectura de estrella (Star Schema), considerada la mejor práctica en Business Intelligence por su simplicidad, rendimiento y facilidad de mantenimiento.

**Tabla de Hechos:**
1. FactEmpleados (una fila por empleado)

**Tablas Dimensionales:**
1.	DimDepartamento
2.	Dim_jobrole (puesto)
3.	Dim_joblevel (nivel del puesto)
4.	Dim_jobinvolvement (compromiso con el trabajo)
5.	Dim_jobsatisfaction (satisfacción con el trabajo)
6.	Dim_WorkEnvironment (satisfacción con el entorno, balance vida-trabajo, desempeño y satisfacción con el jefe)
7.	Dim_promotion (años desde la última promoción)
8.	DimCalendario

**Relaciones del Modelo:**

El modelo establece 7 relaciones 1:N activas con filtrado unidireccional, desde cada dimensión hacia FactEmpleados. DimCalendario no tiene relación directa: las medidas usan sus fechas para calcular la plantilla y las salidas de cada periodo según la fecha de salida.

Las medidas se agrupan en una tabla dedicada y están documentadas con descripciones.

## 7. 📊 INDICADORES CLAVE DE DESEMPEÑO

**7.1 KPIs de Fuerza laboral**
-	Total Empleados
-	Empleados Activos
-	Empleados Fugados
-	Edad Promedio
-	Experiencia Promedio

**7.2 KPIs de rotación y retención**
-	% Rotación de Empleados (salidas del periodo / empleados del periodo)
-	Variación Rotación MoM
-	Rotación Empleados Nuevos (<2 años)
-	Costo Estimado de Rotación (salario anual de quienes se fueron x 1.5)
-	Empleados en Riesgo (%) (cumplen al menos 2 de 3 factores: horas extra, nivel Entry, 1 año o menos en la empresa)

**7.3 KPIs de compensación y equidad**
-	Salario Total
-	Salario Mediano
-	Salario Promedio
-	Brecha Salarial de Género
-	% Rotación por Tramo Salarial

**7.4 KPIs de satisfacción y bienestar**
-	Índice de Bienestar Global
-	% Satisfacción con el Trabajo
-	% Satisfacción Work-Life Balance (WLB)
-	% Satisfacción con el Jefe
-	% Satisfacción con el Environment
-	% Insatisfacción con el Trabajo, con el Jefe y WLB

**7.5 KPIs de desarrollo y capacitación**
-	Total Capacitaciones
-	% Empleados Capacitados
-	Empleados No Capacitados
-	Tiempo Promedio sin Promoción
-	Tasa de Estancamiento Crítica
-	Promedio de Años en Rol

**7.6 KPIs de horas extra y carga laboral**
-	Empleados con Horas Extras
-	% Empleados sin Horas Extras

**7.7 KPIs demográficos**
-	Total Hombres
-	Total Mujeres
-	Distancia Promedio al Trabajo
-	Empresas previas promedio

## 8. 💡 BUSINESS INSIGHTS

**8.1 Estructura y distribución organizacional**

La compañía cuenta con una fuerza laboral de 1,470 empleados, con una marcada especialización técnica.
-	**Concentración por departamento:** El 65.4% (961 empleados) pertenece a Research & Development, seguido por Sales con el 30.3% (446 empleados).
-	**Experiencia:** La organización tiene una base joven, con más del 70% del personal en niveles Entry (543) y Junior (534).
-	**Especialización:** Predominan los perfiles en Life Sciences (606) y Medical (464).

**8.2 Análisis de Rotación y fuga de talento**

La rotación no es uniforme, sino que se concentra en roles críticos para la operación y las ventas.
-	**Roles con mayor volumen de salidas:** Laboratory Technician (62), Sales Executive (57) y Research Scientist (47).
-	**Índices de rotación críticos:** El puesto de Sales Representative lidera la deserción porcentual con un 39.8%, seguido por Laboratory Technician con 23.9%.
-	**Rotación de nuevos talentos:** El 34.9% de los empleados con menos de 2 años de antigüedad abandona la empresa. Este fenómeno es extremo en Human Resources (80%) y Sales Representative (56.7%).
-	**Horas extra:** Quienes hacen horas extra se van tres veces más (30.5%) que quienes no las hacen (10.4%). Es el factor con más peso según el análisis de elementos influyentes.
-	**Salario:** La rotación cae a medida que sube el salario mensual: 28.6% por debajo de $3,000, 14.1% entre $3,000 y $4,999, 11.1% entre $5,000 y $9,999, y 8.9% desde $10,000.
-	**Evolución:** La rotación anual pasa del 7.4% en 2024 al 9.4% en 2025. Esta tendencia depende de las fechas simuladas (ver 5.1).

**8.3 Impacto Financiero de la Rotación**

La pérdida económica por la salida de personal es un factor crítico para la rentabilidad.
-	**Costo total estimado:** $20.4 millones, calculado como 1.5 veces el salario anual de cada persona que se fue (supuesto de costo de reemplazo: selección, formación y productividad perdida).
-	**Por Puesto:**
    -	Sales Executive: es el rol más costoso, con $7.7 millones.
    -	Laboratory Technician: representa $3.3 millones.
-	**Inversión en capacitación:** A pesar de haber realizado 4,115 capacitaciones (cubriendo al 96.3% del personal), la alta rotación indica que la empresa está perdiendo parte del retorno de su inversión en formación.

**8.4 Factores de riesgo y clima laboral**

El 18.6% de los empleados (273) cumple al menos 2 de los 3 factores de riesgo (horas extra, nivel Entry, 1 año o menos en la empresa). Su rotación es del 43.2%, frente al 6.7% de quienes no cumplen ninguno.
-	**Sobrecarga de Trabajo:** El 28.3% del personal realiza horas extras. En Research Scientist, esta cifra sube al 33.2%.
-	**Riesgo por Puesto:** Sales Representative concentra el mayor porcentaje de empleados en riesgo (50.6%), seguido por Research Scientist (38.4%).
-	**Satisfacción:** La rotación baja a medida que sube la satisfacción con el trabajo: 22.8% con satisfacción baja frente al 11.3% con satisfacción muy alta.
-	**Índice de Bienestar:** Se sitúa en 64.11/100, por debajo de la meta de 75.
-	**Liderazgo:** La insatisfacción con el jefe en Sales Representative (44.6%) supera el promedio de la organización (39.4%). Sin embargo, a nivel de puesto la insatisfacción no explica por sí sola la rotación: Manager tiene una insatisfacción con el trabajo del 41.2% y una rotación de solo 4.9%.

**8.5 Compensación y desarrollo de Carrera**

-	**Equidad de Género:** A nivel general, el salario mediano de las mujeres es un 5% mayor que el de los hombres. Dentro de cada nivel de puesto la diferencia es pequeña (entre -2.0% y +2.5%), por lo que la cifra global se explica sobre todo por cómo se reparten hombres y mujeres entre niveles.
-	**Brecha salarial en dirección:** Se detectó una brecha en el puesto de Research Director, donde los hombres tienen un salario mediano de $17,584 frente a $14,275 de las mujeres (diferencia de $3,309).
-	**Estancamiento:** Los Managers promedian 4.8 años sin una promoción, lo que podría limitar las oportunidades de ascenso de los niveles Junior y Entry.

## 9. 🖼️ VISTA DEL DASHBOARD
<img width="1995" height="1131" alt="image" src="https://github.com/user-attachments/assets/64e7bb2f-a3d6-4fbc-9791-812766927fa1" />
<img width="1992" height="1137" alt="image" src="https://github.com/user-attachments/assets/126d300b-f370-416c-b9c2-1482dbf05b68" />

## 10. 📌 CONCLUSIONES
-	**Gestión en ventas:** Sales Representative combina la rotación más alta (39.8%), el mayor porcentaje de empleados en riesgo (50.6%) y una insatisfacción con el jefe (44.6%) superior al promedio. El liderazgo es un posible factor, pero conviene confirmarlo con entrevistas de salida antes de atribuirle la causa.
-	**Desconexión en Recursos Humanos:** Es crítico que el departamento encargado del talento tenga una insatisfacción con el trabajo del 50% y una fuga de nuevos empleados del 80%.
-	**Fuga de capital técnico:** Con 62 salidas en Laboratory Technician y 47 en Research Scientist, la empresa está perdiendo su ventaja competitiva técnica.
-	**Horas extra y salario como palancas:** Las horas extra triplican la rotación y los salarios por debajo de $3,000 la elevan al 28.6%. Son los dos factores más claros y accionables del análisis.
-	**Inversión en formación:** Aunque se han realizado 4,115 capacitaciones, la alta rotación de nuevos (34.9%) hace que parte de esa formación termine aprovechándose en otras empresas.
-	**Estancamiento estructural:** Los Managers pasan 4.8 años sin promoción, mientras el 73% del personal está en niveles Junior y Entry. Si los puestos superiores no se mueven, el talento joven puede percibir falta de futuro.

## 11. 🌱 RECOMENDACIONES
-	**Programa de retención en Sales Executive:** Dado que este rol genera la mayor pérdida estimada ($7.7 millones), se recomienda un esquema de bonos por permanencia o revisión de comisiones.
-	**Revisión salarial en el tramo más bajo:** Analizar los salarios por debajo de $3,000, donde la rotación es del 28.6%, empezando por los puestos con más empleados en ese tramo.
-	**Capacitación:** Implementar formación en liderazgo para los jefes de ventas, enfocada en reducir el 44.6% de insatisfacción.
-	**Plan de onboarding en HR:** Realizar entrevistas de salida a los empleados de Recursos Humanos que se van antes de los 2 años para rediseñar su proceso de bienvenida y soporte.
-	**Control de horas extra:** Establecer límites al overtime, empezando por Research Scientist (33.2%). Se recomienda la contratación de personal temporal o la automatización de procesos.
