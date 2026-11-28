# Documento de visión del producto
## Herramienta de captura, organización y desarrollo de ideas

**Estado:** concepto inicial en definición  
**Propósito del documento:** conservar la visión, las decisiones y el alcance preliminar del proyecto para poder retomarlo en cualquier momento sin depender de un chat.

---

## 1. Visión

Desarrollar una aplicación que permita capturar rápidamente ideas, problemas, oportunidades y mejoras, organizarlos y relacionarlos con proyectos, y ayudar al usuario a mantener el foco en sus prioridades.

La aplicación debe reducir la carga mental y evitar que una idea nueva interrumpa o desvíe el trabajo actual.

**Principio central:** capturar sin fricción, organizar cuando convenga y convertir las ideas en acciones o proyectos cuando corresponda.

## 2. Problema que busca resolver

Al trabajar, estudiar o desarrollar proyectos aparecen ideas y problemas nuevos. Si se intenta atenderlos en el momento, se pierde concentración; si se dejan pasar, pueden olvidarse.

Además, las ideas suelen quedar dispersas, repetirse o no conectarse con proyectos y soluciones anteriores.

La aplicación busca ofrecer un lugar único para:
- Capturar rápidamente lo que aparece.
- Recuperarlo y organizarlo más adelante.
- Mantener visible el proyecto prioritario.
- Relacionar ideas, problemas, funcionalidades y proyectos.
- Evaluar qué merece convertirse en una tarea o proyecto.

## 3. Principios de producto

1. **Simplicidad primero:** guardar una idea debe llevar pocos segundos.
2. **Proteger el enfoque:** registrar una idea nueva no debe cambiar el proyecto activo ni interrumpir el trabajo.
3. **Control del usuario:** las recomendaciones ayudan, pero las decisiones las toma la persona.
4. **Información conectada:** las ideas no deben quedar como notas aisladas.
5. **Datos recuperables:** el usuario debe poder consultar y exportar su información.
6. **Crecimiento gradual:** incorporar funciones cuando aporten valor, sin sobrecargar la primera versión.

## 4. Funcionalidades previstas

Estas son posibilidades del producto, no todas forman parte de la primera versión.

### Captura de ideas
- Captura rápida con título y descripción.
- Categoría y etiquetas opcionales.
- Tipo de registro: idea, problema, oportunidad, mejora o tarea.
- Fecha de creación y última modificación.
- Guardado de borradores o captura mínima para completar después.
- Contexto opcional: en qué proyecto o actividad estaba trabajando el usuario.

### Organización
- Bandeja central de ideas.
- Categorías y etiquetas.
- Búsqueda y filtros.
- Estados para revisar el ciclo de vida de una idea.
- Posibilidad de relacionar una idea con otras ideas y con proyectos.
- Conversión de una idea en proyecto o tarea.

### Enfoque y proyectos
- Registro de proyectos.
- Proyecto principal o activo.
- Objetivo actual y próxima acción.
- Estados de proyecto: activo, pausado, finalizado o archivado.
- Tareas y prioridades asociadas.
- Registro de decisiones y motivos.
- Recordatorio contextual para volver al trabajo después de capturar una idea.

### Relaciones y reutilización
- Relaciones manuales entre ideas y proyectos.
- Detección programada de textos o ideas similares.
- Identificación de posibles duplicados.
- Detección de etiquetas, conceptos o funcionalidades compartidas.
- Posibilidad de asociar una funcionalidad reutilizable a más de un proyecto.
- Vista visual de conexiones, si resulta útil y no complica la experiencia.

### Evaluación y revisión
- Evaluación de ideas mediante criterios como utilidad, impacto, complejidad y viabilidad.
- Priorización orientativa mediante reglas transparentes.
- Revisión periódica de ideas pendientes.
- Detección de proyectos sin próxima acción o con poca actividad.
- Resumen de avances y pendientes.

### Funciones posteriores posibles
- Estadísticas útiles, sin fomentar métricas vacías.
- Historial de cambios y papelera recuperable.
- Exportación e importación de datos (por ejemplo, CSV y JSON).
- Búsqueda semántica o asistente inteligente, si más adelante se justifica.

## 5. Decisión sobre inteligencia artificial

La aplicación debe funcionar plenamente sin IA y sin depender de APIs externas, cuotas gratuitas, límites de uso ni pagos recurrentes.

**Prioridad:** resolver primero mediante programación propia todo lo que sea razonable.

Soluciones iniciales posibles:
- Reglas de negocio.
- Comparación de palabras y similitud textual.
- Etiquetas y categorías.
- Relaciones explícitas entre entidades.
- Consultas SQL, filtros y búsqueda.
- Algoritmos deterministas de puntuación y priorización.

La IA será opcional y futura. Solo se incorporará si ofrece una mejora significativa que las soluciones propias no puedan conseguir razonablemente y si el beneficio justifica coste, privacidad y dependencia del proveedor.

La arquitectura debe permitir agregar o sustituir un proveedor de IA sin que el funcionamiento central dependa de él.

## 6. Orientación técnica y aprendizaje

El proyecto será un vehículo para aprender desarrollo Backend de manera práctica. Se construirá progresivamente, incorporando cada tecnología cuando el usuario tenga las bases necesarias.

Ruta prevista:
1. Python: lógica y primeras funcionalidades.
2. Git y GitHub: control de versiones desde el comienzo, commits progresivos y ramas.
3. Programación orientada a objetos: organización del dominio y del código.
4. SQL y bases de datos: persistencia y relaciones.
5. HTTP, JSON y APIs.
6. FastAPI: backend y API REST.
7. Autenticación, autorización y protección de datos por usuario.
8. Testing y validaciones.
9. Linux y Docker.
10. Despliegue, documentación y mejoras.
11. Posible módulo de IA opcional en una etapa posterior.

No se debe adelantar una tecnología solo por completar la lista: primero se estudian sus fundamentos y luego se aplican al proyecto.

## 7. Calidad profesional y portfolio

El objetivo no es solo obtener una aplicación que funcione, sino demostrar capacidad para:
- Diseñar un modelo de datos coherente.
- Separar responsabilidades y módulos.
- Crear APIs claras y documentadas.
- Validar entradas y aplicar reglas de negocio.
- Implementar autenticación y autorización seguras.
- Evitar que un usuario acceda a datos de otro.
- Escribir pruebas automatizadas.
- Gestionar errores y casos límite.
- Usar Git con un flujo de trabajo ordenado.
- Documentar decisiones técnicas.
- Preparar y desplegar la aplicación.

La aplicación debe poder explicarse y defenderse técnicamente en una entrevista.

## 8. Alcance inicial sugerido

La primera versión debería ser pequeña, útil y terminable. Alcance preliminar:
- Usuarios y autenticación, cuando corresponda en la etapa técnica.
- Crear, consultar, editar y archivar ideas.
- Categorías y etiquetas opcionales.
- Bandeja de ideas con búsqueda y filtros básicos.
- Crear proyectos y establecer un proyecto principal.
- Asociar ideas con proyectos.
- Estados y próxima acción básica.

No incluir inicialmente IA, mapas complejos, recomendaciones avanzadas ni automatizaciones innecesarias.

## 9. Decisiones pendientes

No dar por cerrados estos puntos hasta revisarlos:
- Nombre del producto.
- Si se diseña desde el inicio como aplicación multiusuario o primero como herramienta personal extensible.
- Usuario objetivo y posible modelo de negocio.
- Alcance exacto de la primera versión.
- Diseño de pantallas y experiencia de captura.
- Modelo de datos definitivo.
- Reglas exactas para relacionar, evaluar y priorizar ideas.

## 10. Método de trabajo acordado

- La prioridad principal del usuario sigue siendo aprender Backend Python.
- Se continuará el aprendizaje de Python y Git/GitHub desde el punto exacto alcanzado, sin reiniciar contenidos.
- La elección y definición del proyecto se hará sin prolongar innecesariamente la planificación.
- Cada proyecto de programación se creará y mantendrá en GitHub desde el comienzo.
- Se construirán funcionalidades reales a medida que se aprenden las herramientas.
- El usuario debe comprender el código y las decisiones; no se limitará a copiar soluciones.
- La simplicidad del producto y el progreso del aprendizaje tienen prioridad sobre acumular funcionalidades.

---

**Nota de continuidad:** este documento conserva la visión y las decisiones iniciales, no reemplaza el diseño técnico detallado. Debe actualizarse cuando se tomen decisiones nuevas. El proyecto aún no tiene nombre definitivo ni repositorio propio; no se debe asumir que ya fue creado.
