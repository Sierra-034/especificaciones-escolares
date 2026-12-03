# Análisis normativo

Esta sección guarda **de dónde sale cada regla** del sistema. Antes de escribir el modelo de
dominio de un módulo, leemos los documentos oficiales que lo regulan y los clasificamos en
fichas. Las invariantes del dominio no se inventan: se leen en la normativa.

**Estado:** en construcción. Empezamos por el TecNM; después siguen los subsistemas de
educación media superior (DGETI, DGETA, Conalep).

## Cómo se trabaja

1. **Catálogo de fuentes** (esta página): cada documento con un ID `FUE-…`, quién lo emite,
   su fecha, a quién aplica, si sigue vigente y dónde consultarlo. Se guardan enlaces, no copias.
2. **Fichas**, una por lineamiento o sección de una fuente, en [`fichas/`](fichas/tecnm-cap05-evaluacion.md).
   Cada renglón de una ficha cita el numeral exacto del que sale.
3. **Matriz comparativa** entre niveles: qué capacidades son iguales, cuáles solo cambian
   un parámetro y cuáles cambian de forma. *(Pendiente.)*
4. **Propuesta de módulos**: cuáles son núcleo y cuáles intercambiables por nivel. Cuando
   se acepte, se registra como ADR. *(Pendiente.)*
5. **Modelo de dominio por módulo**, en `docs/dominio/<módulo>/`, con cada invariante
   apuntando a su ficha y numeral. *(Pendiente.)*

### Cómo se clasifica lo que dice una fuente

| En la ficha | Qué es | Ejemplo |
|---|---|---|
| Capacidad | Lo que el sistema debe saber hacer; candidata a módulo | Acreditación de asignaturas |
| Proceso | Un flujo dentro de una capacidad | Curso de repetición |
| Rol | Quién actúa; en el sistema es un rol, no una persona | Profesor(a) |
| Registro | Papel oficial que produce el proceso; se clasifica como entidad, evento, vista o documento emitido | Acta de calificaciones (entidad) |
| Invariante | Regla que siempre es cierta | Se acredita solo con el 100 % de las competencias |
| Política | Límite de cuándo o cuántas veces se puede hacer algo | Máximo dos cursos especiales por periodo |
| Parámetro | Número que puede cambiar entre niveles | Escala 0–100, mínimo 70 |
| Término | Palabra del glosario de la fuente; alimenta el lenguaje del dominio | Competencia alcanzada |

**Por qué separamos invariantes, políticas y parámetros:** cambian a ritmos distintos. Las
capacidades y entidades casi nunca cambian; las políticas cambian a veces; los parámetros son lo
más volátil. Si una reforma solo toca parámetros o políticas, el modelo de dominio conserva su
forma. Además, al comparar niveles, una capacidad donde solo cambian parámetros puede ser núcleo
con configuración; una donde cambia la forma de la regla es candidata a módulo intercambiable.

### Vigencia: a quién aplica cada regla

Las reformas casi nunca son retroactivas. Por ejemplo, el Manual de Lineamientos del TecNM de 2015
aplica a quienes ingresaron desde el ciclo 2015-2016; quienes ingresaron antes siguieron con los
lineamientos anteriores. En un mismo plantel pueden convivir varios juegos de reglas a la vez,
según el plan de estudios o la generación del estudiante. Por eso cada ficha dice a quién aplica,
y cada invariante, política o parámetro puede precisarlo en su columna «Aplica a». El modelo de
dominio debe poder resolver qué regla rige a cada estudiante.

### Orden de autoridad

Cuando dos fuentes se contradicen, manda la de mayor jerarquía: ley y acuerdos publicados en
el DOF, después la normativa del subsistema (por ejemplo, el Manual de Lineamientos del TecNM),
y al final los procedimientos de cada plantel (por ejemplo, los de su sistema de gestión de
calidad). La contradicción se anota en la ficha como pregunta abierta.

## Catálogo de fuentes

| ID | Documento | Emite | Fecha | Aplica a | Vigencia | Consulta |
|---|---|---|---|---|---|---|
| FUE-TECNM-ML2015 | Manual de Lineamientos Académico-Administrativos del Tecnológico Nacional de México (planes por competencias profesionales) | TecNM | octubre 2015 | Institutos federales y descentralizados adscritos al TecNM; estudiantes de nuevo ingreso desde 2015-2016 | Por confirmar si hay una edición posterior | [Copia del Tec de Irapuato, sin anexos](https://irapuato.tecnm.mx/vida_en_el_campus/estudiantes/documentos/TECNM%20Manual_de_Lineamientos_TecNM%20SinAnxs.pdf) · [por capítulos, Tec de Ocotlán](https://ocotlan.tecnm.mx/Navegacion/Calidad/Manual_de_Lineamientos/Manual_de_Lineamientos_TecNM%20Capitulo%205%20Ev%20y%20Acr%20de%20Asignaturas.pdf) · consultado 2026-12-03 |
| FUE-SEMS-NCE2008 | Normas de Control Escolar de los planteles de las unidades administrativas que integran el Sistema Nacional de Bachillerato | SEP (SEMS, con DGAIR y COSDAC) | ciclo 2008-2009 | Planteles de DGETI, DGETA, DGECyTM, CECyTE, Conalep, DGB y Colbach | Por confirmar; probablemente hay versiones posteriores | [Copia en el portal de transparencia de Jalisco](https://transparencia.info.jalisco.gob.mx/sites/default/files/Normas%20Control%20Escolar%20SNB.pdf) · consultado 2026-12-03 |
| FUE-SEMS-NES2010 | Normas específicas para los servicios escolares de planteles de la DGB, DGECyTM, DGETA, DGETI, CECyTE e incorporados | SEP (SEMS) | ciclo 2010-2011 | Los mismos, sin Conalep | Por confirmar; contradice a FUE-SEMS-NCE2008 en algunos plazos | [Copia en el portal de transparencia de Jalisco](https://transparencia.info.jalisco.gob.mx/sites/default/files/Normas%20Espec%C3%ADficas%20control%20escolar.pdf) · consultado 2026-12-03 |
| FUE-CONALEP-RE2018 | Reglamento Escolar para Alumnos del Sistema CONALEP | Conalep | 2018-09-27 | Planteles Conalep | Por confirmar | Texto íntegro por localizar |
| FUE-CONALEP-AC2020 | Acuerdo por el que se emiten diversas disposiciones para la regularización, egreso y reinscripción de alumnos (emergencia sanitaria) | Dirección General del Conalep | 2020-07-23 | Planteles Conalep | Extraordinario; vigente solo durante la emergencia | [gob.mx](https://www.gob.mx/cms/uploads/attachment/file/565298/Acuerdo_20200723.pdf) · consultado 2026-12-03 |

### Fuentes revisadas y descartadas

| Documento | Por qué no aplica |
|---|---|
| Acuerdo número 17/11/17 por el que se establecen los trámites y procedimientos relacionados con el reconocimiento de validez oficial de estudios del tipo superior (DOF 2017-11-13) | Regula el RVOE de **particulares** del **tipo superior** (art. 1). No aplica a los bachilleratos públicos ni al TecNM. Solo sería relevante si una institución particular de tipo superior adopta el sistema. [Copia en DGAIR](https://dgair.sep.gob.mx/storage/recursos/DREOE/acuerdo_171117.pdf) |
