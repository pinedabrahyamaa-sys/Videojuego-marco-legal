# GUÍA OFICIAL DE PREGUNTAS Y DICTÁMENES LEGALES — OPERACIÓN HACKER ⚖️🛡️
### Marco Legal para el Ejercicio de la Ingeniería de Sistemas (UNEFA)
**Base Jurídica:** *Ley Especial contra los Delitos Informáticos* (Gaceta Oficial de la República Bolivariana de Venezuela N.° 37.313)  
**Expediente General:** `K-26-0048` — División de Investigaciones de Delitos Informáticos (CICPC)

---

## 📌 ÍNDICE GENERAL POR NIVELES
1. [Nivel 1: Oficina de Soporte — Intrusión y Abuso de Credenciales](#nivel-1-oficina-de-soporte--intrusión-y-abuso-de-credenciales)
2. [Nivel 2: Núcleo de Servidores — Sabotaje a Servidores de Datos Protegidos](#nivel-2-núcleo-de-servidores--sabotaje-a-servidores-de-datos-protegidos)
3. [Nivel 3: Área Financiera — Desvío de Fondos e Instrucciones Falsas](#nivel-3-área-financiera--desvío-de-fondos-e-instrucciones-falsas)
4. [Nivel 4: Central de Comunicaciones — Interceptación y Cesión Corporativa Ilícita](#nivel-4-central-de-comunicaciones--interceptación-y-cesión-corporativa-ilícita)
5. [Nivel 5: Laboratorio de Software — Apropiación y Venta de Código Propietario](#nivel-5-laboratorio-de-software--apropiación-y-venta-de-código-propietario)
6. [Cuadro Resumen de Tipificación y Artículos](#cuadro-resumen-de-tipificación-y-artículos)

---

## NIVEL 1: OFICINA DE SOPORTE — INTRUSIÓN Y ABUSO DE CREDENCIALES

* **Sala:** Sala 1 — Oficina de Soporte Técnico.
* **Expediente:** Expediente 01.
* **Hechos Investigados:** Un operador de soporte técnico escaló privilegios hacia el panel de administración general valiéndose de una credencial alfanumérica y contraseña retenida perteneciente a un exsupervisor desvinculado de la empresa. El informe forense constató que no se alteró la lógica del sistema, no se destruyeron datos ni se inoculó ningún virus.

---

### Paso 1: Tipificación del Delito Principal
* **Pregunta:**  
  *Paso 1 de 2: Conforme a la evidencia y el Manual legal [M], tipifica el delito principal:*
* **Respuesta Correcta:**  
  **Acceso indebido (Art. 6): Prisión de 1 a 5 años y multa de 10 a 50 UT.**
* **Artículo en el que está basado:**  
  **Artículo 6** (*Ley Especial contra los Delitos Informáticos* — Capítulo I: De los Delitos contra los Sistemas de Tecnologías de Información):
  > *"Toda persona que sin la debida autorización o excediendo la que hubiere obtenido, acceda, intercepte, interfiera o use un sistema que utilice tecnologías de información, será penada con prisión de uno a cinco años y multa de diez a cincuenta unidades tributarias."*
* **Fundamento Legal y Dictamen Fiscal:**  
  Se comprueba la penetración, ingreso y uso no habilitado del sistema mediante una credencial ajena no revocada, sin que haya mediado destrucción de datos ni alteración funcional.
* **Análisis de Opciones Incorrectas:**
  * *Espionaje informático (Art. 11):* Descartado porque no existió obtención ni difusión de data clasificada que comprometa la seguridad o instituciones del Estado.
  * *Violación de la privacidad de la data (Art. 20):* Descartado porque no hubo apoderamiento, cesión ni modificación de archivos con datos personales.
  * *Falsificación de documentos informáticos (Art. 12):* Descartado porque no hubo forja ni alteración de documentos con efectos probatorios o jurídicos.

---

### Paso 2: Determinación de Agravantes y Sanciones Accesorias
* **Pregunta:**  
  *PASO 2/2 — Determina la agravante específica y las sanciones accesorias acreditadas en las evidencias:*
* **Respuesta Correcta:**  
  **Aumento de 1/3 a 1/2 por uso de contraseña ajena retenida y abuso de funciones (Art. 27), con trabajo comunitario o inhabilitación profesional hasta 3 años (Art. 29).**
* **Artículos en los que está basado:**  
  * **Artículo 27, numerales 1 y 2** (*Título III: Disposiciones Comunes — Agravantes*):
    > *"La pena aplicable a los delitos previstos en la presente Ley se aumentará de un tercio a la mitad:*  
    > *1. Si para la comisión del delito se hizo uso de alguna contraseña, clave, código de acceso o de identificación indebidamente obtenida, quitada, retenida o que se hubiere perdido.*  
    > *2. Si el hecho fuere cometido mediante el abuso de la posición de acceso a data o información reservadas, o al conocimiento privilegiado de contraseñas (...) en razón del ejercicio de un cargo o función..."*
  * **Artículo 29** (*Título III: Disposiciones Comunes — Penas Accesorias*):
    > Faculta al tribunal a imponer trabajo comunitario hasta por tres (3) años (aplicable al Art. 6) y la inhabilitación para el ejercicio de la profesión, arte u oficio técnico hasta por tres (3) años cuando medie abuso de cargo.
* **Fundamento Legal y Dictamen Fiscal:**  
  El técnico utilizó una contraseña retenida de un ex-empleado y se prevalió de su posición en la mesa de ayuda técnica corporativa.
* **Análisis de Opciones Incorrectas:**
  * *Agravante de sistema protegido con datos sensibles (Art. 9):* Descartado porque el servidor de soporte técnico vulnerado no custodiaba historiales médicos ni registros patrimoniales del Art. 9.
  * *Atenuación por favorecimiento culposo (Art. 8):* Descartado porque la conducta fue voluntaria y dolosa, incompatible con la imprudencia o impericia culposa.
  * *Indemnización civil automática (Art. 31):* Descartado porque el Art. 31 restringe la indemnización preceptiva en sentencia a los Capítulos II y V.

---

### Dictamen Final Nivel 1:
* **Calificación Jurídica:** Acceso Indebido Calificado.
* **Artículos Aplicables:** Arts. 6, 27 (num. 1 y 2) y 29.
* **Pena Concreta:** Prisión de 1 a 5 años (aumentada de 1/3 a 1/2) | Multa de 10 a 50 Unidades Tributarias | Inhabilitación profesional o trabajo comunitario hasta por 3 años.

---
---

## NIVEL 2: NÚCLEO DE SERVIDORES — SABOTAJE A SERVIDORES DE DATOS PROTEGIDOS

* **Sala:** Sala 2 — Núcleo de Servidores (Datacenter).
* **Expediente:** Expediente 02.
* **Hechos Investigados:** Inserción y compilación deliberada de un programa destructivo (script autónomo con características de virus) que colapsó irreversiblemente la matriz de almacenamiento de clústeres centrales que albergan historiales médicos, registros de identidad y estados patrimoniales protegidos con cortafuegos y cifrado activo.

---

### Paso 1: Tipificación del Delito Base
* **Pregunta:**  
  *Paso 1 de 2: Conforme al análisis de código y el Manual legal [M], tipifica el delito base:*
* **Respuesta Correcta:**  
  **Sabotaje o daño a sistemas mediante virus (Art. 7, segundo aparte): Prisión de 5 a 10 años y multa de 500 a 1.000 UT.**
* **Artículo en el que está basado:**  
  **Artículo 7, segundo aparte** (*Capítulo I: De los Delitos contra los Sistemas de Tecnologías de Información — Sabotaje o daño a sistemas*):
  > *"Aquel que destruya, dañe, modifique o inutilice un sistema que utilice tecnologías de información o cualesquiera de los componentes que lo conforman, será penado con prisión de cuatro a ocho años y multa de cuatrocientas a ochocientas unidades tributarias.*  
  > ***Incurrirá en la misma pena si para realizar los hechos antes descritos introdujere cualquier programa destructivo o virus en dicho sistema, pero la pena se aumentará de cinco a diez años de prisión y multa de quinientas a mil unidades tributarias."***
* **Fundamento Legal y Dictamen Fiscal:**  
  La introducción e inoculación intencional de un virus o código destructivo que provoca la pérdida irreversible de los sistemas agrava sustancialmente la figura básica hacia el segundo aparte del Art. 7.
* **Análisis de Opciones Incorrectas:**
  * *Favorecimiento culposo (Art. 8):* Descartado porque el código malicioso fue programado con dolo directo, descartándose la falta de pericia o descuido.
  * *Acceso indebido a sistemas protegidos (Art. 9 y 6):* Descartado porque la acción material no fue el mero ingreso ilícito, sino la destrucción total de la infraestructura.
  * *Posesión de equipos de sabotaje (Art. 10):* Descartado porque el Art. 10 sanciona la tenencia o distribución previa de software de ataque, no su ejecución material consumada.

---

### Paso 2: Determinación de la Agravante Especial
* **Pregunta:**  
  *PASO 2/2 — Determina la agravante aplicable según la infraestructura y datos vulnerados:*
* **Respuesta Correcta:**  
  **Aumento de 1/3 a 1/2 de la pena por recaer sobre un sistema protegido que custodia información personal y patrimonial (Art. 9).**
* **Artículo en el que está basado:**  
  **Artículo 9** (*Capítulo I: De los Delitos contra los Sistemas de Tecnologías de Información — Acceso indebido y sabotaje a sistemas protegidos*):
  > *"Las penas previstas para los delitos a que se refieren los artículos 6 y 7 se aumentarán entre un tercio y la mitad, cuando los hechos allí previstos se cometan sobre sistemas que estén protegidos por medidas de seguridad, que presten servicios públicos, o que contengan información personal o patrimonial de personas naturales o jurídicas."*
* **Fundamento Legal y Dictamen Fiscal:**  
  El clúster vulnerado poseía medidas activas de protección perimetral (firewalls, cifrado) y custodiaba bases de datos con información personal, clínica y patrimonial de ciudadanos y personas jurídicas.
* **Análisis de Opciones Incorrectas:**
  * *Sanción exclusiva de multa para la persona jurídica (Art. 28):* Descartado porque la empresa titular de los servidores es la víctima agraviada del sabotaje, no la promotora del delito.
  * *Comiso de la infraestructura de servidores (Art. 29):* Descartado porque los servidores destruidos constituyen el cuerpo material del delito dañado perteneciente a la víctima, no implementos incautables al agresor.
  * *Atenuación por falta de protección (Art. 8):* Descartado porque el peritaje demostró la existencia de estrictas medidas de seguridad vulneradas deliberadamente.

---

### Dictamen Final Nivel 2:
* **Calificación Jurídica:** Sabotaje Informático Calificado por Virus en Sistema Protegido.
* **Artículos Aplicables:** Arts. 7 (segundo aparte), 8 (descartado por dolo) y 9.
* **Pena Concreta:** Prisión de 5 a 10 años (aumentada de 1/3 a 1/2 por recaer en sistema protegido) | Multa de 500 a 1.000 Unidades Tributarias.

---
---

## NIVEL 3: ÁREA FINANCIERA — DESVÍO DE FONDOS E INSTRUCCIONES FALSAS

* **Sala:** Sala 3 — Área Financiera y Tesorería.
* **Expediente:** Expediente 03.
* **Hechos Investigados:** Manipulación fraudulenta del código transaccional del módulo contable bancario mediante la inserción clandestina de líneas de instrucciones y comandos adulterados, desviando lotes de fondos líquidos hacia cuentas externas sin autorización. Se descartó el uso de tarjetas físicas o clonación de bandas plásticas.

---

### Paso 1: Tipificación del Delito Patrimonial
* **Pregunta:**  
  *Paso 1 de 2: Conforme a las trazas contables y el Manual legal [M], tipifica el delito patrimonial:*
* **Respuesta Correcta:**  
  **Fraude informático (Art. 14): Prisión de 3 a 7 años y multa de 300 a 700 UT.**
* **Artículo en el que está basado:**  
  **Artículo 14** (*Capítulo II: De los Delitos contra la Propiedad — Fraude*):
  > *"Todo aquel que, a través del uso indebido de tecnologías de información, valiéndose de cualquier manipulación en sistemas o tecnologías de información, o mediante la inserción de instrucciones falsas o engañosas, o que de cualquier otra forma altere el procesamiento de datos o información, procure para sí o para un tercero un provecho indebido en perjuicio ajeno, será penado con prisión de tres a siete años y multa de trescientas a setecientas unidades tributarias."*
* **Fundamento Legal y Dictamen Fiscal:**  
  La conducta encuadra de forma estricta en el tipo de fraude informático: alteración de datos e inserción deliberada de instrucciones falsas en la lógica algorítmica para generar un lucro ilícito con menoscabo patrimonial ajeno.
* **Análisis de Opciones Incorrectas:**
  * *Hurto electrónico (Art. 13):* Descartado porque en el hurto informático el apoderamiento ocurre sin engaño ni manipulación de la lógica transaccional del software.
  * *Manejo fraudulento de tarjetas inteligentes (Art. 16):* Descartado porque no existió manipulación física ni clonación de tarjetas plásticas inteligentes ni bandas electromagnéticas.
  * *Obtención indebida de bienes o servicios (Art. 15):* Descartado porque el Art. 15 castiga el consumo ilícito de servicios no pagados (como telefonía o streaming), no el desvío directo de capital bancario.

---

### Paso 2: Determinación de la Responsabilidad Civil Obligatoria
* **Pregunta:**  
  *PASO 2/2 — Determina la consecuencia de responsabilidad civil obligatoria aplicable:*
* **Respuesta Correcta:**  
  **Indemnización civil equivalente al daño causado, fijada por el juez con auxilio de peritos (Art. 31, aplicable preceptivamente al Capítulo II).**
* **Artículo en el que está basado:**  
  **Artículo 31** (*Título III: Disposiciones Comunes — Indemnización Civil*):
  > *"En las sentencias condenatorias dictadas por la comisión de los delitos tipificados en los Capítulos II y V de la presente Ley, el Juez o Tribunal fijará inexcusablemente la indemnización correspondiente a los daños y perjuicios ocasionados, para lo cual se auxiliará del dictamen pericial de expertos debidamente juramentados."*
* **Fundamento Legal y Dictamen Fiscal:**  
  Al ser el Fraude Informático (Art. 14) un delito perteneciente al Capítulo II (Delitos contra la Propiedad), la ley impone al juez la obligación ineludible de ordenar la reparación del daño patrimonial con tasación forense pericial obligatoria.
* **Análisis de Opciones Incorrectas:**
  * *Inhabilitación profesional como única sanción (Art. 29):* Descartado porque la indemnización civil del daño es preceptiva e inexcusable según el Art. 31.
  * *Comiso de tarjetas inteligentes (Art. 19):* Descartado porque no se emplearon soportes plásticos en la ejecución del hecho punible.
  * *Atenuación arbitraria sin experticia contable:* Descartado porque la Ley prohíbe fijaciones discrecionales; exige el auxilio vinculante de peritos forenses juramentados.

---

### Dictamen Final Nivel 3:
* **Calificación Jurídica:** Fraude Informático Patrimonial con Reparación Integral Preceptiva.
* **Artículos Aplicables:** Arts. 14 y 31.
* **Pena Concreta:** Prisión de 3 a 7 años | Multa de 300 a 700 Unidades Tributarias | Indemnización civil de la totalidad de los daños cuantificada por peritos contables juramentados.

---
---

## NIVEL 4: CENTRAL DE COMUNICACIONES — INTERCEPTACIÓN Y CESIÓN CORPORATIVA ILÍCITA

* **Sala:** Sala 4 — Central de Comunicaciones y Redes.
* **Expediente:** Expediente 04.
* **Hechos Investigados:** Directivos corporativos acordaron interceptar el tráfico telemático, mensajes de datos y correos corporativos confidenciales de empresas competidoras mediante un sniffer de red. Los paquetes fueron enrutados a través de un servidor proxy internacional y comercializados a terceras firmas de consultoría para obtener lucro económico en divisas, causando graves daños en territorio venezolano.

---

### Paso 1: Tipificación del Delito Matriz
* **Pregunta:**  
  *Paso 1 de 2: Conforme a la evidencia de captura en redes y el Manual legal [M], tipifica el delito matriz:*
* **Respuesta Correcta:**  
  **Violación de la privacidad de las comunicaciones (Art. 21): Prisión de 2 a 6 años y multa de 200 a 600 UT.**
* **Artículo en el que está basado:**  
  **Artículo 21** (*Capítulo III: De los Delitos contra la Privacidad de las Personas y de las Comunicaciones — Violación de la privacidad de las comunicaciones*):
  > *"Toda persona que mediante el uso de tecnologías de información, intercepte, interfiera, desvíe, modifique o suprima una comunicación o mensaje de datos, en tránsito o durante su transmisión por un sistema de comunicaciones o tecnologías de información, será penada con prisión de dos a seis años y multa de doscientas a seiscientas unidades tributarias."*
* **Fundamento Legal y Dictamen Fiscal:**  
  La conducta originaria consistió en instalar un dispositivo sniffer en el enrutador para capturar clandestinamente mensajes de datos y paquetes telemáticos en tránsito a través de los canales de telecomunicación.
* **Análisis de Opciones Incorrectas:**
  * *Violación de la privacidad de la data personal (Art. 20):* Descartado porque el Art. 20 resguarda datos estáticos almacenados en bases de datos o archivos en reposo, mientras que aquí se capturó tráfico en tránsito.
  * *Revelación indebida de data (Art. 22):* Descartado como delito matriz porque la revelación o venta es la etapa de agotamiento posterior; la acción típica originaria en el router fue la interceptación del Art. 21.
  * *Espionaje informático (Art. 11):* Descartado porque las comunicaciones capturadas pertenecían a empresas comerciales privadas, sin comprometer secretos de Estado ni la seguridad de la República.

---

### Paso 2: Competencia Jurisdiccional y Agravantes Aplicables
* **Pregunta:**  
  *PASO 2/2 — Conforme al origen internacional de la conexión y las consecuencias comprobadas, determina la competencia jurisdiccional y agravantes aplicables:*
* **Respuesta Correcta:**  
  **Aplicación de la Ley penal venezolana por extraterritorialidad (Art. 3), al ejecutarse el delito desde el extranjero pero surtir efectos dentro de la República sin juzgamiento foráneo, con aumento de 1/3 a 1/2 por fin de lucro (Art. 22).**
* **Artículos en los que está basado:**  
  * **Artículo 3** (*Título I: Disposiciones Generales — Extraterritorialidad*):
    > *"Cuando alguno de los delitos previstos en esta Ley se cometa fuera del territorio de la República, el sujeto activo quedará sometido a sus disposiciones si dentro del territorio nacional se hubieren producido efectos del hecho punible y el responsable no ha sido juzgado por el mismo hecho o ha evadido el juzgamiento o la condena por tribunales extranjeros."*
  * **Artículo 22** (*Capítulo III: De los Delitos contra la Privacidad — Revelación indebida y agravante de lucro*):
    > *"Si el delito previsto en este artículo o en los artículos 20 y 21 de esta Ley se cometiere con el fin de obtener algún provecho económico para sí o para un tercero, o si del hecho resultare algún perjuicio para otro, la pena se aumentará de un tercio a la mitad."*
* **Fundamento Legal y Dictamen Fiscal:**  
  Aunque el servidor de ataque se ubicaba en el exterior, los efectos lesivos se consumaron en Venezuela y no existe juicio en el extranjero (Art. 3). Al haberse comercializado las comunicaciones interceptadas a terceros, se activa la agravante especial por fin de lucro del Art. 22.
* **Análisis de Opciones Incorrectas:**
  * *Incompetencia de tribunales nacionales por territorialidad estricta:* Descartado porque el Art. 3 consagra el principio de ubicuidad y extraterritorialidad de la ley penal cuando los efectos dañinos recaen en el país.
  * *Exoneración por falta de tratado de extradición:* Descartado porque la jurisdicción no se subordina a convenios previos si el resultado se produjo en la República; además, la expulsión del Art. 30 procede solo tras cumplir la condena.
  * *Atenuación por favorecimiento culposo (Art. 8):* Descartado porque el delito se cometió con dolo directo y con ánimo de lucro económico comprobado.

---

### Dictamen Final Nivel 4:
* **Calificación Jurídica:** Violación a la Privacidad de Comunicaciones con Extraterritorialidad y Agravante por Fin de Lucro.
* **Artículos Aplicables:** Arts. 3, 21 y 22.
* **Pena Concreta:** Prisión de 2 a 6 años (aumentada de 1/3 a 1/2 por ánimo de lucro mercantil) | Multa de 200 a 600 Unidades Tributarias | Plena sujeción a los tribunales de la República Bolivariana de Venezuela.

---
---

## NIVEL 5: LABORATORIO DE SOFTWARE — APROPIACIÓN Y VENTA DE CÓDIGO PROPIETARIO

* **Sala:** Sala 5 — Laboratorio de Desarrollo de Software.
* **Expediente:** Expediente 05.
* **Hechos Investigados:** El líder técnico de un proyecto tecnológico sustrajo el paquete maestro de código fuente y programas propietarios de la corporación. La reproducción y reventa comercial de licencias ilícitas fue decidida formalmente por la junta directiva de la empresa contratista, utilizando la infraestructura, servidores y canales comerciales de la persona jurídica para obtener provecho económico corporativo.

---

### Paso 1: Tipificación del Delito de Propiedad Intelectual
* **Pregunta:**  
  *Paso 1 de 2: Conforme a las pruebas de extracción de código y el Manual legal [M], tipifica el delito:*
* **Respuesta Correcta:**  
  **Apropiación de propiedad intelectual (Art. 25): Prisión de 1 a 5 años y multa de 100 a 500 UT.**
* **Artículo en el que está basado:**  
  **Artículo 25** (*Capítulo V: De los Delitos contra el Orden Económico — Apropiación de propiedad intelectual*):
  > *"Todo aquel que, sin autorización de su propietario y con el fin de obtener algún provecho económico, reproduzca, modifique, copie, distribuya, comercialice o publique, total o parcialmente, un software o programa de computación, obtenido de un sistema que utilice tecnologías de información, será penado con prisión de uno a cinco años y multa de cien a quinientas unidades tributarias."*
* **Fundamento Legal y Dictamen Fiscal:**  
  Copiar, sustraer y distribuir comercialmente código fuente y programas de software protegidos por propiedad intelectual sin autorización del titular con ánimo de lucro encuadra perfectamente en el tipo penal del Art. 25.
* **Análisis de Opciones Incorrectas:**
  * *Oferta engañosa telemática (Art. 26):* Descartado porque el Art. 26 sanciona la publicidad falsa al consumidor sobre cualidades inexistentes de un bien ofertado.
  * *Falsificación de documentos informáticos (Art. 12):* Descartado porque el código fuente sustraído era genuino y no fue forjado con fines de atestar hechos falsos ante terceros.
  * *Espionaje informático (Art. 11):* Descartado porque el software sustraído es un activo de propiedad intelectual privado, no información clasificada de seguridad nacional.

---

### Paso 2: Régimen de Responsabilidad Corporativa y Sanciones Conexas
* **Pregunta:**  
  *PASO 2/2 — Al comprobarse que la apropiación del software se ejecutó por acuerdo societario de la contratista, determina el régimen sancionatorio y consecuencias patrimoniales:*
* **Respuesta Correcta:**  
  **Responsabilidad penal societaria con sanción exclusiva de multa por el doble del monto del delito (Arts. 5 y 28), prevalimiento de cargo (Art. 27), inhabilitación profesional (Art. 29) e indemnización civil obligatoria fijada por peritos (Art. 31).**
* **Artículos en los que está basado:**  
  * **Artículo 5** (*Título I: Disposiciones Generales — Personas Jurídicas*):
    > *"Las personas jurídicas serán responsables penalmente de los delitos previstos en esta Ley, en los casos en que los hechos punibles hayan sido cometidos por decisión de sus órganos directivos o administradores, en el ámbito de su actividad, con recursos sociales o en su interés exclusivo o preferente..."*
  * **Artículo 27, numeral 2** (*Título III: Disposiciones Comunes — Agravante de abuso de cargo*):
    > Aumento de un tercio a la mitad por cometerse con abuso de la posición o conocimiento privilegiado de la función técnica asignada.
  * **Artículo 28** (*Título III: Disposiciones Comunes — Sanción a Personas Jurídicas*):
    > *"Cuando una persona jurídica sea responsable conforme a lo dispuesto en el artículo 5 de esta Ley, la sanción será exclusivamente patrimonial de multa por el doble del monto del delito cometido..."*
  * **Artículo 29** (*Título III: Disposiciones Comunes — Penas Accesorias*):
    > Inhabilitación para el ejercicio de la profesión técnica hasta por tres (3) años al programador infractor.
  * **Artículo 31** (*Título III: Disposiciones Comunes — Indemnización Civil Obligatoria*):
    > Imposición preceptiva de indemnización de daños y perjuicios a favor de la empresa víctima por pertenecer al Capítulo V (Delitos contra el Orden Económico), tasada obligatoriamente por peritos forenses.
* **Fundamento Legal y Dictamen Fiscal:**  
  Concurren plenamente la responsabilidad penal societaria acordada en asamblea con sanción de multa doble (Arts. 5 y 28), la agravación e inhabilitación del técnico infractor (Arts. 27 y 29) y la reparación civil integral de daños y perjuicios (Art. 31).
* **Análisis de Opciones Incorrectas:**
  * *Disolución corporativa y comiso patrimonial total:* Descartado porque el Art. 28 limita taxativamente la sanción de la persona jurídica a la multa pecuniaria por el doble del monto del delito.
  * *Exclusión de la persona jurídica y sanción única a directivos:* Descartado porque el Art. 5 consagra de forma autónoma y expresa la responsabilidad penal societaria corporativa.
  * *Conmutación de la multa por trabajo comunitario:* Descartado porque las penas comunitarias son privativas de personas naturales y no extinguen la multa societaria ni la indemnización civil del Art. 31.

---

### Dictamen Final Nivel 5:
* **Calificación Jurídica:** Apropiación Ilícita de Propiedad Intelectual con Responsabilidad Corporativa y Reparación Civil.
* **Artículos Aplicables:** Arts. 5, 25, 27 (num. 2), 28, 29 y 31.
* **Pena Concreta:** 
  * *Sujeto Activo Natural (Líder Técnico):* Prisión de 1 a 5 años (aumentada de 1/3 a 1/2) | Multa de 100 a 500 UT | Inhabilitación profesional hasta por 3 años.
  * *Persona Jurídica (Empresa Contratista):* Multa pecuniaria por el doble del monto total del delito (Art. 28).
  * *Reparación Civil:* Indemnización integral de daños tasada por expertos periciales juramentados (Art. 31).

---
---

## CUADRO RESUMEN DE TIPIFICACIÓN Y ARTÍCULOS

| Nivel | Sala / Sector | Delito Tipificado | Artículos Principales | Agravantes y Consecuencias Accesorias |
| :---: | :--- | :--- | :--- | :--- |
| **1** | Oficina de Soporte | Acceso Indebido Calificado | **Art. 6** | • **Art. 27 (num. 1 y 2):** Agravante por uso de clave retenida y abuso de funciones (+1/3 a 1/2).<br>• **Art. 29:** Trabajo comunitario o inhabilitación profesional hasta 3 años. |
| **2** | Núcleo de Servidores | Sabotaje con Virus en Sistema Protegido | **Art. 7 (segundo aparte)** | • **Art. 9:** Agravante especial por vulnerar sistemas protegidos con datos personales/patrimoniales (+1/3 a 1/2). |
| **3** | Área Financiera | Fraude Informático Patrimonial | **Art. 14** | • **Art. 31:** Indemnización civil obligatoria preceptiva tasada por peritos por pertenecer al Capítulo II. |
| **4** | Central de Comunicaciones | Interceptación de Comunicaciones con Lucro | **Art. 21** | • **Art. 3:** Aplicación extraterritorial de la ley venezolana.<br>• **Art. 22:** Agravante por ánimo de lucro comercial (+1/3 a 1/2). |
| **5** | Laboratorio de Software | Apropiación Intelectual y Responsabilidad Corporativa | **Art. 25** | • **Arts. 5 y 28:** Responsabilidad penal de la persona jurídica (multa doble).<br>• **Arts. 27 y 29:** Agravante de abuso de cargo e inhabilitación.<br>• **Art. 31:** Indemnización civil obligatoria pericial (Cap. V). |

---

### GLOSARIO DE CONCEPTOS LEGALES APLICADOS (Art. 2 de la Ley)
* **Tecnología de información (Art. 2 lit. a):** Rama tecnológica dedicada a la obtención, almacenamiento, modificación, transmisión o recepción automática de información.
* **Sistema (Art. 2 lit. b):** Arreglo organizado de recursos y procedimientos interdependientes diseñados para cumplir funciones específicas.
* **Virus (Art. 2 lit. m):** Programa indeseado que se desarrolla incontroladamente causando efectos destructivos o perturbadores.
* **Contraseña / Password (Art. 2 lit. o):** Secuencia alfabética o numérica confidencial para verificar la autenticidad de acceso a un sistema.
* **Mensaje de datos (Art. 2 lit. p):** Cualquier idea, información, imagen o audio expresado en lenguaje digital preparado para su transmisión por redes.
* **Software (Art. 2 lit. i):** Información organizada en forma de programas, procedimientos y documentación concebidos para instruir a los computadores.
