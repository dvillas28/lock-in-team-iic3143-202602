# AcademiX · Guion de exposición y demo

| Quién | Láminas | Minutos | Qué preparar |
| --- | --- | --- | --- |
| Seba | 1–3 | 0–3 | Apertura, arquitectura y modelo de datos |
| Julián | 4–6 | 3–7 | Calidad del código y rendimiento |
| Matías | 7–9 | 7–10 | Alcance entregado y retrospectiva |
| Daniel | 10 y navegador | 10–30 | Demo por rol en UC y UTFSM, y cierre |

Los tiempos son referencias para ensayar. Las frases entre comillas se pueden adaptar al hablar.

## Seba · 1–3

### 1. De una evaluación a una nota publicada · 0–1

- Apunta a la nota en la captura del estudiante UC. Plantea la pregunta que Daniel retomará al publicar.

“Somos el equipo Lock In. Esta es la pantalla que ve un estudiante después de que su docente publica una nota. Parece un resultado sencillo, pero ¿qué tuvo que pasar para que la persona correcta viera esa nota en el momento correcto? En AcademiX seguimos ese recorrido desde el curso hasta el promedio, en dos universidades que comparten la plataforma.”

### 2. Render, Neon y servicios externos · 1–2

- Sigue una descarga con el dedo desde el navegador hasta la API, la base de datos y el archivo privado.

“Supongamos que alguien de la UC quiere descargar un apunte. Entra por el dominio de su universidad y ve la interfaz de Next.js. Cuando pide el archivo, la API de NestJS valida su sesión y comprueba su pertenencia, rol y sección. En PostgreSQL, las políticas por fila limitan los datos a la institución correspondiente. El apunte está en S3 privado y pasa por ese control para llegar al estudiante. En el diagrama también aparece Resend, que usamos para las invitaciones.”

### 3. De la pertenencia al historial de notas · 2–3

- Señala matrícula, quiz, ítem y nota. Termina en revisión y entrega la palabra a Julián.

“Sigamos al mismo estudiante. Su pertenencia lo vincula con la universidad y su matrícula le da acceso a una sección concreta. Cuando envía un quiz, el sistema lo corrige y asocia la nota a un ítem del libro. El docente ya puede revisarla. El estudiante la ve cuando el docente la publica. Si después hay una corrección, queda el historial. Julián les va a contar cómo probamos ese recorrido y qué medimos desde el navegador.”

## Julián · 4–6

### 4. Qué mejoramos en E4 · 3–5

- SonarQube, 25 avisos a 0. Trivy, 10 hallazgos a 0 en el alcance auditado. Da un ejemplo de cada uno.
- Explica qué cubren las pruebas y por qué todavía aparece una D en SonarCloud.

“Un ejemplo concreto fue la navegación con teclado. Corregimos trece regiones con desplazamiento para que se pudieran recorrer sin mouse. Esa fue parte de la revisión manual con SonarQube, donde pasamos de 25 avisos a cero. Con Trivy revisamos dependencias e imágenes, actualizamos paquetes como zlib y bajamos de diez hallazgos a cero en ese análisis. El escaneo excluía dependencias de desarrollo.

“Para probar el comportamiento usamos integración con PostgreSQL real, pruebas de frontend y recorridos completos en tres navegadores. Los informes de Sonar y Trivy siguen visibles en controles separados del resultado obligatorio de CI. Hay un dato que vale la pena distinguir: SonarCloud evaluó la mantenibilidad del código nuevo y le puso D. El cero de la auditoría manual y la D corresponden a análisis distintos.”

### 5. Login público y navegación en sesión · 5–6

- Izquierda, aparición del contenido en móvil. Derecha, clic hasta que termina la actividad de red en escritorio.

“Antes de entrar, lo importante para el estudiante es cuándo aparece el login. En la UC, el contenido principal apareció a los 1,05 segundos en móvil, tomando la mediana de tres mediciones. Ya dentro del curso hicimos otra prueba: abrimos los módulos en escritorio y contamos desde el clic hasta que la red quedó inactiva. Ese recorrido tomó 1,63 segundos y el contenido mantuvo su posición en pantalla.”

### 6. Carga, respuesta y estabilidad · 6–7

- Interpreta cada cifra desde la experiencia del usuario. Señala la página de inicio como mejora pendiente.

“En la serie de cinco cargas, el contenido principal del login apareció en 1,06 segundos. Eso mide el LCP. La página de inicio llegó a 3,2 segundos porque el título aparece al hidratar la página. También medimos cuánto tarda la pantalla en responder a una interacción: el INP fue de 44 milisegundos en el login y 32 dentro de la sesión. El CLS de 0,022 recoge un pequeño desplazamiento del aviso inferior. Son resultados de laboratorio. Cada PR se compara con dev para detectar retrocesos. Matías, ¿hasta dónde llegamos con el plan?”

## Matías · 7–9

### 7. Cumplimos el plan en la UC y la UTFSM · 7–8

- 77 horas estimadas, 26 tareas, semanas 5 a 7. Ilustra el alcance con una prueba y un ejemplo de lo que quedó fuera.

“Planificamos 26 tareas, con una estimación de 77 horas. El compromiso cubría 16 casos de uso y lo verificamos en ambas universidades: entrar a un curso, consultar material, rendir un quiz y llegar a la nota publicada. Para decidir si manteníamos los archivos, subimos y descargamos el mismo TXT en ambas instituciones y comprobamos su contenido. También entregamos tareas con adjuntos, calendario de plazos y notas ponderadas. La integración con calendarios externos quedó fuera del plan.”

### 8. Decisiones que funcionaron · 8–9

- Une dos decisiones con sus efectos. Primero el flujo docente–estudiante. Luego el aislamiento entre universidades.

“Recortar el alcance nos permitió llegar a E3 con un recorrido completo: un docente podía crear un quiz y su estudiante podía terminar viendo la nota. Sobre ese recorrido agregamos tareas y grupos de notas. También cambiamos a tiempo una decisión de arquitectura. Habíamos partido con una base por universidad. En tres días pasamos a un esquema compartido con políticas por fila y desde la semana tres pudimos probar el aislamiento.”

### 9. Lo que cambiaríamos · 9–10

- Recorre las cuatro filas desde el problema hasta la decisión que tomarían hoy. Da el pase a Daniel.

“Tuvimos que migrar la base dos veces en dos semanas. Hoy partiríamos con un respaldo y ensayaríamos cómo recuperarlo. En CI, cambios de interfaz y de modelo nos costaron cinco reparaciones de pruebas de punta a punta. Usaríamos pruebas de integración y contrato para bloquear cambios, y correríamos el recorrido amplio antes de cada versión. También diseñaríamos antes las altas de usuarios: por postergarlas, la demo dependió de cuentas precargadas. Y alimentaríamos el bot revisor con los contratos vigentes, porque las tres alertas que revisamos eran falsas. Daniel, muéstranos ahora cuándo aparece la nota para el estudiante.”

## Daniel · 10 y demo en vivo · 10–30

- Parte con la lámina 10, cambia al navegador y anuncia cada cambio de rol o universidad.
- Antes de exponer, abre health y ready y prepara sesiones privadas separadas en UC y UTFSM. Reserva cursos nuevos y dos quizzes por curso. Escalona los ingresos. Ten a mano el [ensayo remoto](../cierre/ensayo-remoto.md) y el [respaldo local](../cierre/respaldo-local.md).

“Vamos a seguir una evaluación desde los dos lados. Primero voy a preparar el curso como administrador. Después voy a alternar entre docente y estudiante. Fíjense en la pantalla del estudiante justo después de enviar el quiz y otra vez después de publicar la nota.”

| Minuto | Tramo | Acción y señal que debe ver el público |
| --- | --- | --- |
| 10–13 | 10 · acceso y estructura | En UC y UTFSM, abrir como admin; crear curso nuevo y sección, asignar docente, ayudante y estudiante de prueba. Abrir el curso con cada rol y comparar acciones disponibles. |
| 13–16 | 10 · material | Docente crea módulo, ordena recursos, añade Markdown y TXT, publica. Estudiante abre lector y descarga TXT. Alternar las dos ventanas institucionales. |
| 16–20 | 10 · quiz | Docente publica dos quizzes de una pregunta. Estudiante guarda y cancela el primero; comprobar ausencia de nota. En el segundo responde y envía. Docente muestra la corrección; estudiante sigue sin ver la nota. |
| 20–23 | 10 · tarea | Docente crea tarea y plazo; estudiante la encuentra en calendario, adjunta archivo y confirma entrega. Docente abre archivo y califica la entrega de ensayo. |
| 23–26 | 10 · notas | Configurar grupos y pesos, comprobar libro y lectura del ayudante. Docente publica la selección. Estudiante consulta nota y promedio. Abrir auditoría y ubicar publicación por curso. |
| 26–28 | 10 · perfiles y altas | Entrar en perfil propio; mostrar edición y foto con cuenta descartable. En administración previsualizar CSV sintético. Para foto y clave usar una cuenta descartable del respaldo local. El envío y la activación por correo requieren un buzón autorizado. |
| 28–29 | 10 · aislamiento | En UTFSM consultar el curso propio. Abrir referencia UC desde el contexto UTFSM y mostrar el rechazo sin datos ajenos. |
| 29–30 | 10 · cierre | Volver al resultado del estudiante y abrir el [repositorio local](../../../..). Mostrar dónde verificar una afirmación y declarar los pasos pendientes. |

Los anexos 11–27 quedan disponibles para preguntas. Ante una caída, cambiar al respaldo e identificar el entorno en voz alta. Si un paso solo puede mostrarse mediante captura, declararlo y registrarlo como pendiente en vivo. Crear un identificador nuevo por repetición para preservar intentos, notas y auditoría.

**Frase de cierre, tras comprobar el resultado.** “Volvamos a la pregunta inicial. Al enviar el quiz, el sistema lo corrigió. Al publicarlo el docente, apareció la nota en la cuenta del estudiante y quedó registrada la publicación. Eso es lo que hay detrás de la pantalla que mostró Seba al principio. ¿Qué parte les gustaría revisar?”

**Para preguntas.** Julián tiene las capturas de calidad (11–12), Daniel el resultado del ensayo (13), Matías los flujos por rol (14–16) y Seba los diagramas de datos (17–27).

**Material para preparar cada bloque.** Seba puede ampliar el ejemplo de descarga y matrícula en la [arquitectura](../arquitectura.md) y el [modelo](../modelo-datos.md). Julián tiene los [alcances de las auditorías](../cierre/calidad-para-ppt.md) y las [mediciones](../cierre/rendimiento.md). Matías puede revisar el [esfuerzo por responsable](../cierre/gestion.md) y la [retrospectiva](../cierre/retrospectiva.md).
