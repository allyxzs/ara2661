# ARA 2661 — Meteorologist · Glaciers: Detailed Usage Guide

![ARA 2661 banner](banner.svg)

## English

### Purpose
ARA 2661 is a local-first, trilingual (EN/PT/ES) earth & climate agent page in the voice of a **meteorologist** studying **glaciers**. Where the mountaineer asks "can we cross safely today?", the meteorologist asks "what is the atmosphere doing to this ice over days, seasons and decades?" It runs entirely in your browser from `index.html`; no account, upload or network is required for the core tools.

### Step-by-step workflow
1. **Choose EN, PT or ES** and confirm every label and result switches together; parity is part of the design and is tested.
2. **Define the glacier and elevation bands**: terminus altitude, equilibrium-line altitude (ELA) estimate, summit/plateau altitude, aspect and latitude. Weather means different things at 2,800 m and at 4,200 m.
3. **Enter observations with metadata**: temperature, precipitation type and amount, wind, humidity, cloud cover, station altitude, instrument exposure and observation time (with time zone). A number without metadata is an anecdote.
4. **Track the freezing level and lapse rate** through a storm: is precipitation falling as snow on the accumulation area or as rain on bare ice? Rain-on-snow and a high freezing level accelerate melt and darken the surface.
5. **Separate accumulation from ablation**: snowfall and refreezing add mass; melt, sublimation, wind scour and calving remove it. Note albedo changes — fresh snow reflects, old ice and dust absorb.
6. **Use degree-day thinking carefully**: positive degree-days estimate melt potential, but radiation, wind (including warm foehn-type downslope winds) and surface state can dominate on a given day.
7. **Write the forecast discussion**: synoptic pattern, expected freezing-level trend, precipitation phase by elevation band, melt/runoff implication, confidence and what would change the forecast.
8. **Archive the discussion with its inputs** so a later mass-balance season can be audited against what was actually predicted.

### Inputs and outputs
- Inputs: dated observations, station metadata, elevation bands, forecast fields, surface-state notes (fresh snow, firn, bare ice, debris, dust).
- Outputs: a structured weather/melt discussion, accumulation-vs-ablation ledger, freezing-level timeline and uncertainty notes.

### Scientific limits
This agent organises observations and reasoning; it is **not** an official forecast, a numerical weather model or a substitute for national meteorological and avalanche services. Always cite the source, time and altitude of every value, and state uncertainty explicitly.

### Troubleshooting
- Blank page: open `index.html` directly; there is no build step.
- Mixed languages: reload; report untranslated strings — `node tests/run.mjs` checks EN/PT/ES parity.
- Lost records: local-first means export discussions you want to keep before clearing browser storage.

## Português (pt-BR)

### Objetivo
O ARA 2661 é uma página de agente de terra e clima, local-first e trilíngue (EN/PT/ES), na voz de um **meteorologista** que estuda **geleiras**. Se o montanhista pergunta "dá para cruzar hoje com segurança?", o meteorologista pergunta "o que a atmosfera está fazendo com este gelo ao longo de dias, estações e décadas?" Roda totalmente no navegador a partir de `index.html`, sem conta, upload ou rede para as ferramentas principais.

### Fluxo passo a passo
1. **Escolha EN, PT ou ES** e confirme que todos os rótulos e resultados mudam juntos.
2. **Defina a geleira e as faixas de altitude**: altitude da língua, estimativa da linha de equilíbrio (ELA), topo/platô, exposição e latitude.
3. **Registre observações com metadados**: temperatura, tipo e quantidade de precipitação, vento, umidade, nebulosidade, altitude da estação, exposição do instrumento e horário com fuso. Número sem metadado é anedota.
4. **Acompanhe o nível de congelamento e a taxa de lapso** durante a tempestade: a precipitação cai como neve na área de acumulação ou como chuva sobre gelo exposto? Chuva sobre neve e nível de congelamento alto aceleram o degelo e escurecem a superfície.
5. **Separe acumulação de ablação**: neve e recongelamento adicionam massa; degelo, sublimação, erosão pelo vento e desprendimento removem. Anote o albedo — neve nova reflete, gelo velho e poeira absorvem.
6. **Use graus-dia com cuidado**: graus-dia positivos estimam potencial de degelo, mas radiação, vento (inclusive ventos quentes de encosta, tipo foehn) e estado da superfície podem dominar num dia específico.
7. **Escreva a discussão de previsão**: padrão sinótico, tendência do nível de congelamento, fase da precipitação por faixa de altitude, implicação para degelo/escoamento, confiança e o que mudaria a previsão.
8. **Arquive a discussão com suas entradas** para auditoria posterior do balanço de massa.

### Entradas e saídas
- Entradas: observações datadas, metadados da estação, faixas de altitude, campos de previsão e estado da superfície.
- Saídas: discussão estruturada de tempo/degelo, livro de acumulação vs. ablação, linha do tempo do nível de congelamento e notas de incerteza.

### Limites científicos
Este agente organiza observações e raciocínio; **não** é previsão oficial, modelo numérico nem substitui serviços meteorológicos e de avalanche. Cite fonte, horário e altitude de cada valor e declare a incerteza.

### Solução de problemas
- Página em branco: abra `index.html` direto; não há build.
- Idiomas misturados: recarregue e reporte; `node tests/run.mjs` testa a paridade EN/PT/ES.
- Registros perdidos: exporte as discussões antes de limpar o armazenamento do navegador.

## Español

### Objetivo
ARA 2661 es una página de agente de tierra y clima, local-first y trilingüe (EN/PT/ES), en la voz de un **meteorólogo** que estudia **glaciares**. Si el montañista pregunta "¿podemos cruzar hoy con seguridad?", el meteorólogo pregunta "¿qué le está haciendo la atmósfera a este hielo durante días, estaciones y décadas?" Funciona por completo en el navegador desde `index.html`, sin cuenta, subidas ni red para las herramientas principales.

### Flujo paso a paso
1. **Elige EN, PT o ES** y confirma que todas las etiquetas y resultados cambian a la vez.
2. **Define el glaciar y las franjas de altitud**: altitud de la lengua, estimación de la línea de equilibrio (ELA), cima/meseta, orientación y latitud.
3. **Registra observaciones con metadatos**: temperatura, tipo y cantidad de precipitación, viento, humedad, nubosidad, altitud de la estación, exposición del instrumento y hora con zona horaria. Un número sin metadatos es una anécdota.
4. **Sigue el nivel de congelación y el gradiente térmico** durante la tormenta: ¿la precipitación cae como nieve en la zona de acumulación o como lluvia sobre hielo expuesto? La lluvia sobre nieve y un nivel de congelación alto aceleran el deshielo y oscurecen la superficie.
5. **Separa acumulación de ablación**: la nieve y el recongelamiento añaden masa; el deshielo, la sublimación, la erosión por viento y el desprendimiento la quitan. Anota el albedo: la nieve nueva refleja, el hielo viejo y el polvo absorben.
6. **Usa los grados-día con cuidado**: estiman el potencial de deshielo, pero la radiación, el viento (incluidos vientos cálidos de ladera, tipo foehn) y el estado de la superficie pueden dominar en un día dado.
7. **Escribe la discusión del pronóstico**: patrón sinóptico, tendencia del nivel de congelación, fase de precipitación por franja de altitud, implicación para deshielo/escorrentía, confianza y qué cambiaría el pronóstico.
8. **Archiva la discusión con sus entradas** para auditar después el balance de masa.

### Entradas y salidas
- Entradas: observaciones fechadas, metadatos de estación, franjas de altitud, campos de pronóstico y estado de la superficie.
- Salidas: discusión estructurada de tiempo/deshielo, registro de acumulación vs. ablación, línea de tiempo del nivel de congelación y notas de incertidumbre.

### Límites científicos
Este agente organiza observaciones y razonamiento; **no** es un pronóstico oficial, un modelo numérico ni sustituye a los servicios meteorológicos y de avalanchas. Cita fuente, hora y altitud de cada valor y declara la incertidumbre.

### Solución de problemas
- Página en blanco: abre `index.html` directamente; no hay compilación.
- Idiomas mezclados: recarga y repórtalo; `node tests/run.mjs` prueba la paridad EN/PT/ES.
- Registros perdidos: exporta las discusiones antes de borrar el almacenamiento del navegador.
