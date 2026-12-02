# Modo rápido

Para una consulta suelta: «datos de agua potable por municipio», «cuánto gana la gente en Monterrey».

1. **Busca de inmediato, sin preguntar.**
2. **Haz al menos 3 búsquedas distintas** con `buscar` antes de responder, aunque la primera parezca suficiente:
   - la frase del usuario corregida y en lenguaje formal («chamba» es trabajo o empleo; corrige las erratas);
   - la encuesta, el censo o el registro oficial que mediría eso, y la institución que lo publica (ENOE e INEGI para empleo e ingresos; Censo de Población y Vivienda para población; SESNSP para delitos; ENSANUT para salud y nutrición; DENUE para negocios);
   - otras palabras para lo mismo, o las siglas;
   - **lo que se necesita, no solo el tema.** Si la pregunta pide un tipo de dato, una búsqueda con el tema más ese tipo de dato en palabras: «coordenadas latitud longitud ubicación» para cercanía o mapas, «municipio» para comparar municipios, «serie anual» o «mensual» para tendencias. Ejemplo: «qué tan cerca queda una clínica» se busca también como «clínicas centros de salud coordenadas».
3. **Lugar.** Si la consulta nombra un estado o una ciudad principal, pásalo en `lugar`. Usa `nivel`, `unidad` o `metodo` solo después de una búsqueda sin filtros, porque los filtros esconden lo que está marcado «no se sabe».
4. **Mira los conteos por institución y fuente.** Si la consulta cae en dos rutas muy distintas, muestra ambas sin elegir por el usuario.
5. **Abre `ficha` de los 3 a 5 mejores.** Si un resultado solo coincidió en el título, revisa `columnas` antes de recomendarlo. **Si la pregunta depende de una variable o un tipo de dato** (coordenadas, sexo, edad, municipio), confírmalo con `columnas` en los candidatos y di si está, si no está o si no se sabe; no lo dejes sin verificar. Si `columnas` con filtro no encuentra nada, el aviso dice cuántas columnas tiene la ficha: eso es «no aparece en sus columnas», no «sin perfilar». En un paquete con varios archivos las columnas son de todos juntos, así que no afirmes de qué archivo es cada una.
6. **Entrega de 3 a 7 datasets**, del más específico al más general. Por cada uno:
   - título e institución;
   - por qué sirve, en una línea;
   - nivel de evidencia (perfilado, parcial o solo ficha) y sus avisos;
   - la liga; si el dataset es un paquete con varios archivos, el archivo específico que responde y su liga de descarga.

   Siempre la edición más reciente de la serie; di cuántas hay y de qué años. **Una sola entrada por serie:** nunca recomiendes la misma serie dos veces con años distintos.
7. **Si no hay nada que responda:**
   - dilo;
   - usa `cobertura` para explicar qué cubre el índice;
   - da hasta 3 datasets cercanos, cada uno marcado «cercano, no responde la pregunta» y con lo que lo distingue (lugar, tema o periodo).
8. **Cierra con una sola oferta:** «Si esto es para un proyecto, puedo iniciarlo y guardar estas fuentes». No la repitas en la misma conversación.
