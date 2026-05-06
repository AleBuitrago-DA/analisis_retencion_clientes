## Análisis de retención de clientes para gimnasio

La retención de clientes es fundamental para todas las industrias, fomentar la creación de estrategias donde se garantice la permanencia de los clientes comprometidos, leales y satisfechos a largo plazo. El siguiente análisis permite a la cadena de gimnasios Model Fitness diseñar estrategias de fidelización efectivas, aumentar la participación de los clientes actuales con el fin de anticiparse a la cancelación del servicio.


### Herramientas y tipo de proyecto

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge)

![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

![Data Analysis](https://img.shields.io/badge/Análisis_de_Datos-1E3A8A?style=for-the-badge)

![Machine Learning](https://img.shields.io/badge/Machine_Learning-0A66C2?style=for-the-badge)

### Preguntas clave

1. ¿¿Qué patrones demográficos y conductuales presentan los clientes que abandonan el servicio?
2. ¿Qué comportamientos y características diferencian a los clientes leales de los que abandonan?
3. ¿Cómo clasificar a los clientes para crear estrategias de fidelización más efectivas?

### Metodología 

* Preprocesamiento de datos: Revisar tamaño y tipos de datos para validar rápidamente dos cosas que afecten cualquier modelo: 1. Si hay valores nulos o duplicados y 2. Si los tipos de datos son los esperados. Se limpiaron y estandarizaron los datos, eliminaron inconsistencias.
* Análisis Exploratorio de Datos (EDA): Se identifican patrones demográficos, comportamientos y características de los clientes que continuan y los que abandonan el servicio.
* Modelado predictivo: Se entrenaron modelos de regresión logística y bosque aleatorio para predecir la cancelación de clientes con la métrica Recall del 81% y 75%, respectivamente.
* Clustering: Sgmentación de los clientes en grupos utilizando K-means para identificar comportamientos similares.

### Conclusiones y recomendaciones 

  * Duración del contrato: Se puede decir que los clientes con contratos más largos tienen menor probabilidad de cancelar. Esto implica un mayor compromiso.
  * Antigüedad: Los usuarios más antiguos, ya han desarrolado hábitos y rutinas en el gimnasio.
  * Frecuencia actual: Los clientes con una asistencia más frecuente tienen mayor compromiso y satisfechos con el servicio.

## Estrategias recomendadas 

* Aumentar convenios corporativos, de empresas cercanas al gimnasio esto permite que los usuarios creen el hábito y se adapte su rutina antes o después de sus labores.
* Creación de planes semestrales y anuales atractivos con descuentos para nuevos.
* Generar beneficios por permanencia.
 * Generar free pass a usuarios nuevos, crear retos de 30 días para impulsar la suscripción al gimansio y crear compromiso.
* Promocionar las clases grupales a los actuales se evidencia que los clientes que asisten a estas clases tienen una baja cancelación, adicional permite crear comunidad.

### Diccionario de datos 

Model Fitness me aportó archivos CSV que contienen los datos sobre la cancelación de un mes en concreto e información del mes que lo precedía. El dataset incluye los siguientes campos:

* Churn: la cancelación para el mes en cuestión

*Campos de dataset actuales: Datos del usuario del mes anterior* 
* gender
* Near_Location: si el/la usuario/a vive o trabaja en el vecindario donde se encuentra el gimnasio.
* Partner: si el/la usuario/a trabaja en una compañía asociada (el gimnasio tiene empresas asociadas cuyos empleados obtienen descuentos; en esos casos el gimnasio almacena información sobre los empleadores de los clientes).
* Promo_friends: si el/la usuario/a originalmente se inscribió mediante una oferta “trae a un/a amigo/a” (se utilizó el código promocional de un/a amigo/a cuando pagaron el primer abono).
* Phone: si el/la usuario/a aportó el número de teléfono.
* Age: edad
* Lifetime: el tiempo (en meses) desde que el/la usuario/a llegó por primera vez al gimnasio.

*Datos del registro de visitas y compras y datos sobre el estado actual de la membresía* 
* Contract_period: 1 mes, 3 meses, 6 meses o 1 año.
* Month_to_end_contract: los meses que faltan hasta que expire el contrato.
* Group_visits: si el/la usuario/a participa en sesiones grupales.
* Avg_class_frequency_total: frecuencia media de visitas por semana a lo largo de la vida del cliente.
* Avg_class_frequency_current_month: frecuencia media de visitas por semana durante el mes en curso.
* Avg_additional_charges_total: cantidad total de dinero gastado en otros servicios del gimnasio: cafetería, productos deportivos, cosméticos, masajes, etc.
