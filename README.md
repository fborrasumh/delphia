# DelphIA

Consensos Delphi y RAND/UCLA con reglas fijadas de antemano y cálculo verificable. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/delphia/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24596828.svg)](https://doi.org/10.5281/zenodo.24596828)

**Idiomas:** español (por defecto), inglés, portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

- **Protocolo con reglas fijadas de antemano.** Delphi clásico (porcentaje de acuerdo en la zona alta o baja de la escala, con límite opcional en la zona contraria y RIC máximo) o RAND/UCLA (escala 1-9, mediana e IPRAS según Fitch et al., 2001). Mínimo de respuestas por ítem, número máximo de rondas y criterio de estabilidad. Al abrir la ronda 1 el protocolo se bloquea con una huella SHA-256; los cambios posteriores quedan registrados como enmiendas con su motivo. El protocolo se descarga en Word para preregistrarlo.
- **Rondas con Google Forms.** La app genera un Apps Script que se ejecuta en script.google.com con la cuenta de quien coordina. Crea el formulario de la ronda (sin recoger correos) y la hoja de respuestas, con una pestaña de enlaces prerrellenados por código de panelista. Desde la ronda 2, el enlace lleva marcada la respuesta anterior de cada panelista y cada ítem muestra el resultado anónimo del panel y el resumen de argumentos aprobado.
- **Cálculo por código.** Se importa el CSV de la hoja y la app avisa de duplicados, valores fuera de escala, códigos desconocidos y columnas que faltan. Calcula n, mediana, RIC, porcentajes por zona, IPR/IPRAS, decisión, estabilidad entre rondas (porcentaje del panel que cambia de zona) y la regla de parada. Hay análisis por grupo de interés.
- **IA opcional, siempre verificada y separada:**
  - propuesta de ítems a partir de un material, con cita literal comprobada;
  - pilotaje de la redacción con un panel sintético, que no son datos del estudio;
  - panelistas IA marcados, con valores validados por código, excluidos del análisis principal y comparados con el panel humano;
  - síntesis de comentarios en argumentos a favor, en contra y matices, con cada cita comprobada y los apoyos contados por código. El resumen que ve el panel lo decide y edita quien coordina.
- **Informe.** Word con el protocolo, la huella, las enmiendas, la participación, los resultados de cada ronda, el resultado final, la declaración de uso de la IA y una lista basada en CREDES (Jünger et al., 2017) que indica qué documenta la app y qué hay que redactar. CSV de resultados y de valoraciones, y proyecto completo en JSON (sin la clave de IA).

## Cómo se usa la IA

Con la propia clave de OpenAI, Google Gemini o Anthropic Claude. La clave se guarda solo en el navegador. No hace falta servidor.

## Privacidad

Todo el estudio se guarda en el navegador (IndexedDB). El formulario y las respuestas viven en la cuenta de Google de quien coordina: conviene usar la cuenta institucional. Los panelistas solo escriben un código; la correspondencia entre códigos y personas no entra en la app. A la IA solo sale lo que se pida: el objetivo y los ítems, los resultados agregados y los comentarios enmascarados (correos, teléfonos, DNI) y sin códigos de panelista. Antes del primer envío se ve una muestra.

## Límites

- No es un Delphi en tiempo real, no envía correos ni recordatorios y no sustituye al comité de ética ni al consentimiento informado.
- El anonimato es frente al panel: quien coordina conoce los códigos.
- Los percentiles se calculan con interpolación lineal (como PERCENTIL.INCLUIR). Otros programas pueden usar otra definición y dar valores algo distintos.
- Los panelistas IA no son expertos humanos. Si se usan, su papel debe declararse en la publicación, y la app los mantiene fuera del análisis principal y de la regla de parada.
- La lista CREDES de la app es orientativa. Contrasta el informe también con ACCORD (Gattrell et al., 2024).
- Probado con IA simulada y un CSV con el formato del formulario. El script se ha validado como JavaScript, pero no se ha ejecutado aún en una cuenta real de Google ni con una clave de IA real.

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche) y Elena Caride Miana (Dra. Caride Medicina Estética & Antiaging).

Referencias del método: Fitch K et al. *The RAND/UCLA Appropriateness Method User's Manual*. RAND, 2001 · Diamond IR et al. J Clin Epidemiol 2014;67:401-9 · von der Gracht HA. Technol Forecast Soc Change 2012;79:1525-36 · Jünger S et al. Palliat Med 2017;31:684-706 (CREDES) · Gattrell WT et al. PLoS Med 2024;21:e1004326 (ACCORD).


ORCID: Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573) · Elena Caride Miana [0000-0002-7620-4857](https://orcid.org/0000-0002-7620-4857)

## Cómo citar

Borrás Rocher, F. y Caride Miana, E. (2026). *DelphIA* (v1.0.0) [Software]. DOI: [10.5281/zenodo.24596828](https://doi.org/10.5281/zenodo.24596828)

## Licencia

MIT. Véase [LICENSE](LICENSE).
