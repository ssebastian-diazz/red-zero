# Modo proyecto

Para quien prepara una tesis o una investigación. **Todo va dentro de la carpeta `red-zero/`** de su carpeta de trabajo; nunca en la raíz. Guarda dos archivos:
- `red-zero/proyecto.md`: qué investiga;
- `red-zero/fuentes.md`: qué fuentes tiene.

Al volver, todo sigue ahí. **No escribas, borres ni muevas nada fuera de `red-zero/`, aunque el estudiante lo pida**. Explícale que esas acciones le corresponden a él.

## 1. Iniciar

1. **Antes de escribir, lee `red-zero/proyecto.md` y `red-zero/fuentes.md` si existen.**
   - Con la marca de Red Zero: estás retomando (ve al paso 6).
   - **Sin la marca: son archivos del estudiante.** Nunca los sobrescribas ni los edites. Avísale y guarda en `red-zero/proyecto-red-zero.md` y `red-zero/fuentes-red-zero.md`.
   - Usa Write solo para crear archivos nuevos; para agregar a uno existente, Edit.
2. Llena el formulario de [../plantillas/proyecto.md](../plantillas/proyecto.md) con lo que el usuario ya dijo, usando [marcos.md](marcos.md). Deduce lo que se pueda deducir con certeza razonable:
   - «describe» → descriptivo;
   - «por municipio» → nivel municipio;
   - «cada escuela» → Organization.
3. **Pregunta solo lo que falte y cambie la búsqueda.** Como máximo 3 preguntas, en un solo mensaje. Usa la herramienta de preguntas si existe; si no, pregunta en texto y espera.
   - Si el alcance es exploratorio, no insistas en periodo ni nivel.
   - Lo que el estudiante no decida queda «por definir». Nunca lo inventes.
4. **Escribe `red-zero/proyecto.md` antes de buscar**, también si el alcance es exploratorio. Lee la plantilla y conserva su orden, sus encabezados y su marca `<!-- red-zero:proyecto 1 -->`.

## 2. Plan de búsqueda según el alcance

| Alcance | Qué buscar |
|---|---|
| Exploratorio | El mapa de lo que existe: varias búsquedas amplias, agrupadas por institución y tema |
| Descriptivo | Uno o dos datasets con la unidad, el lugar y el periodo pedidos |
| Correlacional o explicativo | Dos o más datasets, uno por cada variable, que compartan nivel geográfico y periodo. Revisa con `columnas` (filtro `clave`) qué claves de lugar o tiempo tiene cada uno. No afirmes que se unen: di qué clave comparten y qué no se sabe |

## 3. Buscar

- Sigue el método de [rapido.md](rapido.md) (pasos 2 a 5): al menos 3 búsquedas, con `lugar` si aplica.
- Después repite con los filtros del proyecto (`nivel`, `unidad`, `metodo`, `desde`, `hasta`) para encontrar lo más ajustado.

## 4. Entregar

1. Elige de 3 a 7 datasets.
2. Llama a `entregar` con sus `uid`, los campos del proyecto (`unidad_analisis`, `metodo_temporal`, `nivel_geografico`, `desde`, `hasta`, `lugar`) y la `consulta`, que es el concepto buscado y sirve para recomendar y citar el archivo específico de cada paquete. Devuelve por cada uno:
   - descargas, diccionario, licencia y citas APA y BibTeX;
   - evidencia;
   - el ajuste por campo: cumple, no cumple o no se sabe.
3. **Una sola entrada por serie.** Si el proyecto necesita varios años de la misma serie (DENUE 2019 y 2023, varias ENOE), pasa esos `uid` juntos: `entregar` los agrupa en una entrada con sus ediciones.
4. El ajuste puede ser cumple, parcial (dice qué cubre), no cumple o no se sabe. **Nunca cambies un «no se sabe» por «cumple».**

## 5. Escribir `red-zero/fuentes.md`

1. Si no existe, léelo de [../plantillas/fuentes.md](../plantillas/fuentes.md) y cópialo tal cual: encabezado, marca `<!-- red-zero:fuentes 1 -->` y declaración.
2. **Agrega** las entradas al final; nunca borres ni reescribas las anteriores.
3. Antes de agregar, revisa los `uid` y las series que ya están y no dupliques. Si la serie ya está, agrega la edición nueva dentro de esa entrada en vez de crear otra.
4. Cada entrada es el bloque que devuelve `entregar`, completo: ajuste por campo, evidencia, avisos, cita APA y cita BibTeX. Deja «Para qué me sirve» para que lo llene el estudiante.
5. En `proyecto.md`, agrega una línea en «Cambios» con la fecha y cuántas fuentes se sumaron.

**Sin acceso a archivos** (por ejemplo, en el navegador): entrega el contenido de los dos archivos como texto para copiar y dilo.

## 6. Retomar

1. Lee `red-zero/proyecto.md` y `red-zero/fuentes.md`.
2. Di en una línea: «Sigo con tu proyecto sobre ‹pregunta›; tienes N fuentes guardadas».
3. No repitas preguntas ya contestadas.
4. Evalúa cada búsqueda nueva contra el proyecto y agrega lo útil a `fuentes.md` (paso 5).
5. Si el estudiante cambia algo del proyecto (periodo, lugar), actualiza ese campo y anótalo en «Cambios».

## 7. Cierre

- Un resumen de 2 a 4 líneas: qué se guardó y qué quedó por definir.
- La declaración de cierre de `SKILL.md`.
- Sin la oferta del modo rápido.
