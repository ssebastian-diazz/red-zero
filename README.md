# Red Zero

Índice de datos abiertos de México para asistentes de IA. Red Zero localiza datasets públicos en 8 fuentes oficiales y entrega, por cada uno, su nivel de evidencia, liga de descarga, licencia y cita. En proyectos de investigación, registra las fuentes en la carpeta `red-zero/` del proyecto.

Red Zero responde sobre los datos, no con los datos. Indica qué existe, dónde está y cómo es por dentro (columnas, claves de lugar y tiempo, nivel geográfico, periodo y evidencia). No descarga, abre ni analiza los datos. Las recomendaciones se basan en la información que publican los portales y en las mediciones propias del índice.

Más información en [redzero.osstudio.com.mx](https://redzero.osstudio.com.mx). Desarrollado por [OS Studio](https://osstudio.com.mx).

## Instalación

### Claude Code

```
/plugin marketplace add ssebastian-diazz/red-zero
/plugin install red-zero@red-zero
```

Instala el conector y la skill. Después de reiniciar la sesión, el comando disponible es `/red-zero:red-zero`.

Si el conector ya estaba registrado con `claude mcp add`, conviene retirarlo con `claude mcp remove red-zero` para evitar duplicados.

### Otros agentes compatibles con skills

```
npx skills add ssebastian-diazz/red-zero
```

Instala solo la skill. El conector se agrega por separado con la dirección indicada abajo.

### claude.ai, Claude Desktop y ChatGPT

Agregar un conector personalizado con la siguiente dirección.

```
https://redzero.osstudio.com.mx/mcp
```

El conector incluye el método de búsqueda y el comando `red-zero`. El registro de fuentes en archivos requiere un cliente con acceso a carpetas; en los demás casos, Red Zero entrega el contenido como texto.

## Uso

Cualquier consulta sobre datos de México, por ejemplo «ingreso laboral en Monterrey» o «delitos por municipio en Oaxaca», recibe de 3 a 7 fuentes ordenadas de la más específica a la más general.

Para una tesis o investigación, Red Zero crea dos archivos. `red-zero/proyecto.md` contiene la pregunta, el alcance y los criterios de búsqueda. `red-zero/fuentes.md` contiene cada fuente con su ajuste al proyecto y sus citas en APA y BibTeX. En sesiones posteriores, el proyecto se retoma desde esos archivos.

El método indica al asistente escribir únicamente dentro de `red-zero/` y no modificar ni eliminar otros archivos. Red Zero no escribe archivos por sí mismo; los permisos de escritura los controla el cliente de IA.

## Licencia

MIT. El índice, la API y el servidor de Red Zero no forman parte de este repositorio ni de esta licencia.
