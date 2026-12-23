# Plan de contenido

La tarea programada toma el **primer tema sin marcar**, lo desarrolla siguiendo `CLAUDE.md`, abre un
pull request y lo marca aquí como hecho (`- [x]`, con la fecha). El dueño puede reordenar,
añadir o borrar temas cuando quiera.

Objetivo: llegar a **25–30 artículos sólidos** para poder pedir Google AdSense, y seguir después.
Las guías prácticas ("cómo…", "por qué no funciona…") son las que más se buscan en Google: alternarlas
con comparativas y productos.

Cómo leer la lista:
- Cada tema tiene un código (`T001`, `T002`…). La investigación previa de cada tema, si existe, está
  en el documento de investigación con ese mismo código. Es un punto de partida: cada dato se vuelve a
  verificar con su fuente antes de publicarlo.
- **Guía** = artículo práctico (`data/guias.json`, se crea en T001). **Comparativa** = "X vs Y" con
  productos del catálogo (`data/comparativas.json`). **Productos** = fichas nuevas en `data/productos.json`.
- Si una comparativa necesita productos que aún no están en el catálogo, primero se añaden sus fichas
  (en el mismo pull request). Si hace falta una categoría nueva, se añade también en `scripts/catalogo.js`.
- Si un tema depende de otro que aún no está hecho, se toma el siguiente que sí se pueda hacer.
- Títulos orientativos: el título final se ajusta a lo que la gente busca, sin promesas exageradas.

## Pendientes

### Bloque 1 — Lo básico para Latinoamérica (prioridad alta)


### Bloque 2 — Clima, agua, energía y asistentes

- [ ] T041 Productos nuevos: 3 parlantes con asistente (categoría nueva). **Ojo, los modelos cambiaron en 2026** (revisado el 2026-12-23): Apple vende el HomePod mini 2 (adaptador de 100–240 V, Thread, sensor de temperatura y humedad, Siri en español y portugués); Amazon lanzó el Echo Dot (2026) con hub Zigbee, Matter y Thread (el Echo Dot de 5.ª gen. de 2022 no es router de borde Thread según Amazon Developer); Google cambió el Nest Mini por el Google Home Speaker, que Google Store México no vende. Antes de crear las fichas, confirmar qué modelo se vende oficialmente en la región y el voltaje del adaptador de cada uno.
- [ ] T042 Comparativa: Apple HomePod mini vs Echo Dot 5.ª gen. (requiere T041)
- [ ] T044 Productos nuevos: Amazon Echo Show 8 y Google Nest Hub (2.ª gen.) (requiere T041)
- [ ] T045 Comparativa: Echo Show 8 vs Nest Hub 2.ª gen. (requiere T044)
- [ ] T049 Productos nuevos: 3 cámaras WiFi para interiores — TP-Link Tapo, Ezviz y Eufy (categoría nueva)
- [ ] T050 Comparativa: cámaras WiFi para interiores — Tapo vs Ezviz vs Eufy (requiere T049)

### Bloque 3 — Seguridad, privacidad, luces y automatizaciones

- [ ] T051 Guía: cómo evitar que hackeen tus cámaras de seguridad WiFi
- [ ] T058 Productos nuevos: 3 tiras LED inteligentes — Tuya / Smart Life WiFi, Govee y Philips Hue Lightstrip (categoría nueva)
- [ ] T059 Guía de compra: tiras LED inteligentes para tu setup gamer (requiere T058)
- [ ] T060 Comparativa: Philips Hue vs Govee: ¿vale la pena pagar más por Hue? (requiere T058)
- [ ] T061 Guía: sincronizar tiras LED con la pantalla del TV (efecto Ambilight)
- [ ] T067 Productos nuevos: 3 cerraduras inteligentes que se consigan en Latinoamérica (huella, clave o app) (categoría nueva)
- [ ] T068 Comparativa: cerraduras inteligentes con huella, clave o app (requiere T067)
- [ ] T069 Guía: ¿son seguras las cerraduras inteligentes con huella?
- [ ] T074 Guía: detectores de humo y monóxido de carbono inteligentes
- [ ] T076 Productos nuevos: 3 timbres con video — Ring, TP-Link Tapo y Ezviz (categoría nueva)
- [ ] T077 Comparativa: timbres con video — Ring vs Tapo vs Ezviz (requiere T076)
- [ ] T078 Comparativa: cámaras Ring vs Blink (requiere la categoría de cámaras de T049)
- [ ] T079 Guía: mirillas digitales WiFi para puertas de departamentos
- [ ] T080 Guía: cámaras con reconocimiento facial local vs procesamiento en la nube
- [ ] T081 Guía: privacidad con cámaras interiores: modelos con obturador o modo privado físico
- [ ] T082 Guía: proteger tu privacidad con Apple HomeKit (Video seguro de HomeKit)
- [ ] T084 Guía: cerraduras invisibles para puertas blindadas: ¿valen la pena?

### Bloque 4 — Redes, robots y tutoriales avanzados

- [ ] T085 Productos nuevos: 2–3 aspiradoras robot de gama media (Roborock e iRobot Roomba) (categoría nueva)
- [ ] T086 Comparativa: aspiradoras robot de gama media — Roborock vs Roomba (requiere T085)
- [ ] T087 Comparativa: router mesh para domótica — TP-Link Deco vs Eero (añadir sus fichas)
- [ ] T088 Guía: red Zigbee en malla: cómo diseñar una red robusta (repetidores, coordinador, interferencias)
- [ ] T089 Guía: cómo revivir un dispositivo Tuya con Tasmota o ESPHome (y cuáles se pueden)
- [ ] T090 Guía: Node-RED para domótica: flujos lógicos visuales
- [ ] T091 Guía: controlar tu casa desde fuera de forma segura con una VPN (incluye CGNAT, común en Latinoamérica)
- [ ] T092 Guía: integrar cámaras RTSP locales en paneles de domótica
- [ ] T093 Guía: guardar y analizar los datos de tus sensores en una base de datos SQL
- [ ] T094 Guía: crear un panel (dashboard) de domótica en tiempo real: conceptos básicos
- [ ] T095 Guía: ping, latencia y pérdida de paquetes: diagnosticar tu casa inteligente
- [ ] T096 Guía: balizas Bluetooth (beacons) para detectar presencia por habitación
- [ ] T097 Guía: copia de seguridad automática de tus configuraciones domóticas
- [ ] T098 Guía: automatizaciones por geolocalización
- [ ] T099 Guía: tablets baratas para usar como panel de control en la pared

### Bloque 5 — Ahorro, confort y estilo de vida

- [ ] T100 Guía: iluminación exterior inteligente: solar vs cableada
- [ ] T101 Guía: domótica para mascotas: comederos, cámaras y juguetes conectados
- [ ] T102 Guía: cuánto cuesta realmente mantener una casa inteligente (suscripciones, consumo, reemplazos)
- [ ] T106 Guía: el ambiente perfecto para hacer home office con domótica
- [ ] T107 Guía: domótica en el cuarto de los niños (luces nocturnas y control parental)
- [ ] T109 Guía: monitores de calidad del aire interior (CO2 y compuestos orgánicos volátiles)
- [ ] T110 Guía: purificadores de aire inteligentes: qué aportan a la salud
- [ ] T111 Guía: riego inteligente y estaciones meteorológicas para el jardín
- [ ] T113 Guía: ventiladores de techo inteligentes y cómo automatizar el que ya tienes
- [ ] T114 Guía: integrar la domótica con paneles solares en casa
- [ ] T116 Guía: domótica en la cocina: los electrodomésticos inteligentes que sí aportan valor
- [ ] T117 Guía: escenas de "fiesta" o "cena" con un solo botón
- [ ] T119 Guía: el futuro de la domótica: la IA generativa en la casa

## Hechos

- [x] (2026-12-23) T105 Guía: iluminación circadiana (temperatura de color, ritmo circadiano de WiZ y escena «Luz natural» de Hue; los beneficios para la salud, solo citados como afirmaciones de las marcas)

- [x] (2026-12-23) T112 Guía: automatizar el calentador o termotanque eléctrico (cálculo de corriente, enchufe solo con margen, relé con contactor y electricista, no tocar duchas eléctricas)

- [x] (2026-12-23) T115 Guía: baño inteligente (sensor de humedad que enciende el extractor, dos umbrales, relé con electricista y protección diferencial). Los espejos antivaho quedan fuera: no hay fichas verificables

- [x] (2026-12-23) T108 Guía: cafetera que se enciende sola (cuáles sirven con un enchufe y cuáles no, prueba antes de comprar, horarios y seguridad)

- [x] (2026-12-23) T103 Guía: rutina de buenas noches (rutinas de Google Home, modo noche de Alexa+, qué incluir y qué no, y con botón)

- [x] (2026-12-23) T118 Guía: botones inteligentes (tres pulsaciones del SNZB-01P, qué hub necesita, Matter solo pulsación simple fuera de Apple Home, dónde ponerlos)

- [x] (2026-12-23) T104 Guía: despertador con luz (ritmo circadiano de WiZ y rutina «Despertar» de Philips Hue, con los ajustes que sugiere cada marca)

- [x] (2026-12-23) T083 Guía: desactivar el rastreo del Smart TV (qué es el ACR y qué recoge según Samsung y LG, cómo retirar el consentimiento y usar el televisor sin internet)

- [x] (2026-12-23) T062 Guía: automatizar cortinas o persianas (relé de dos canales en modo motor, automatizaciones útiles y qué revisar para motorizar cortinas manuales). Falta en el catálogo un motor de cortina con ficha verificable

- [x] (2026-12-23) T075 Guía: alarma inteligente hecha por ti vs empresa de monitoreo (modos de seguridad y sirena local del ZBBridge-P, antisabotaje y comparación)

- [x] (2026-12-23) T073 Guía: riesgo eléctrico de los enchufes de dudosa procedencia (qué revisar, qué no conectarles, material ignífugo y sellos por país)

- [x] (2026-12-23) T070 Guía: qué hacer si te roban el celular con el que controlas la casa (Modo perdido de Apple, Localizador y salir de dispositivos en Google, dispositivos de confianza en Tapo)

- [x] (2026-12-23) T072 Guía: actualizar el firmware de tus dispositivos (NIST, periodo mínimo de la ley británica, 60 meses de WiZ y Hue, qué hacer si falla)

- [x] (2026-12-23) T071 Guía: compartir el control de la casa sin dar acceso total (niveles de Google Home, compartir dispositivos en Tapo y eWeLink, Matter multi-admin y botones para visitas)

- [x] (2026-12-23) T063 Guía: qué es IFTTT y alternativas (créditos del plan gratuito, rutinas de Alexa y Google, Apple Home, hubs locales y Home Assistant)

- [x] (2026-12-23) T064 Guía: qué es MQTT (broker, temas, publicar y suscribirse; Mosquitto, Zigbee2MQTT y relés Shelly)

- [x] (2026-12-23) T065 y T066, en una sola guía: automatizaciones con condiciones y lógica Y, O y NO (disparador, condición y acción; evitar luces de día con sol o sensor de luz)

- [x] (2026-12-23) T053 Guía: micrófonos de Alexa y Google (palabra de activación, nube, borrar grabaciones, texto para anuncios en Google y alternativas sin micrófono)

- [x] (2026-12-23) T052 Guía: verificación en dos pasos en apps de domótica (Tapo paso a paso, Google, Apple y Amazon; eWeLink y Smart Life sin opción oficial encontrada)

- [x] (2026-12-23) T057 Guía: simulación de presencia en vacaciones (modo ausente de Tapo, rutinas sin internet, horarios variables y sensor de apertura)

- [x] (2026-12-23) T055 Guía: red de invitados, red IoT o VLAN para aislar dispositivos (opciones del router, mDNS y alternativas Zigbee y Thread)

- [x] (2026-12-23) T056 Guía: IP fija para hubs domóticos (reserva DHCP en el router, IP estática en Home Assistant y hubs con cable o PoE)

- [x] (2026-12-23) T054 Guía: riesgos de los dispositivos genéricos sin marca (NIST IR 8425, ley británica PSTI, periodos de actualización publicados por WiZ y Hue, red de invitados)

- [x] (2026-12-23) T048 Guía: instalar Home Assistant en una Raspberry Pi para principiantes (hardware, Home Assistant Installer, primer arranque y qué conectar primero)

- [x] (2026-12-23) T047 Guía: Apple Home (HomeKit) vs Home Assistant (central de Apple, cifrado de extremo a extremo, instalación de Home Assistant, Matter y Thread)

- [x] (2026-12-23) T046 Guía: domótica para adultos mayores (luz nocturna con sensor, botón de aviso, presencia por radar y caídas con montaje en el techo; aviso de que no reemplaza a un servicio de emergencias)

- [x] (2026-12-23) T043 Guía: cómo hacer inteligente un televisor viejo (HDMI-CEC con streaming, control infrarrojo WiFi y enchufe para la espera). T041 se dejó sin hacer: los modelos de parlantes cambiaron en 2026 (ver su nota)

- [x] (2026-12-23) T040 Guía: tinaco o cisterna inteligente (flotador, aviso de rebalse, relé de contacto seco con contactor y avisos de electricista). Falta en el catálogo un sensor de nivel con ficha verificable

- [x] (2026-12-23) T039 Guía: SmartThings vs Tuya / Smart Life (hub y ejecución local, Matter, Thread, dongle de los televisores Samsung)

- [x] (2026-12-23) T038 Guía: sensores de fuga de agua (cómo detectan, alarma local sin internet, dónde ponerlos, por qué las válvulas de riego no sirven para la entrada de agua)

- [x] (2026-12-23) T037 Guía: cómo bajar la factura de luz con automatización (cuánto se ahorra de verdad): cuentas con el consumo propio del Tapo P110 y de los focos Hue, Berkeley Lab y ENERGY STAR

- [x] (2026-12-23) Preguntas con fuente en WiZ A19, WiZ A60, Hue A19 y Hue A60; corrección del Hue A60 a 1055 lm (Philips Hue) y Matter del WiZ A60 (EAN 8720169072299); ficha nueva del Nexxt NHP-S720 para Chile (clavija L) y campo `clavijas` para la regla por país

- [x] (2026-12-23) Sonoff S26R2 descatalogado: ficha nueva del Tapo P110 (220–240 V en TP-Link Perú, bivolt en TP-Link Brasil) como sustituto en 5 guías, la comparativa Sonoff vs Tuya, las 2 guías de compra de enchufes y la portada; aviso en la ficha del S26R2 y campo `descatalogado` que el build comprueba

- [x] (2026-12-23) T036 Guía: sensores de movimiento vs sensores de presencia (mmWave): diferencias y cuándo usar cada uno (con fichas nuevas del Aqara FP1E y FP2)
- [x] (2026-12-22) «Quiénes somos» ampliado (261 → 707 palabras): qué hay en el sitio (cifras que salen de los datos), cómo verificamos cada dato, qué no hacemos, política de correcciones con dos ejemplos reales, uso de la IA y financiación. Sin nombre propio (decisión del dueño)

- [x] (2026-12-22) Páginas por país con datos propios: aduana oficial de cada país (10 de 12), tienda Amazon local (México y Brasil) y el sello de seguridad que hay que buscar (México NOM, Colombia RETIE, Chile SEC, Uruguay Ursea, Brasil Anatel), y hasta 2 preguntas frecuentes más por país

- [x] (2026-12-22) Fichas más completas, parte 3: preguntas con fuente del fabricante en 10 fichas de hubs, relés y controles IR (Sonoff ZBBridge-P, ZBDongle-E, MINIR4, MINIR4M, ZBMINI-L2 y DUALR3 Lite; Aqara Hub M2 y M3; Shelly 1 Gen4; SwitchBot Hub Mini)

- [x] (2026-12-22) Fichas más completas, parte 2: preguntas con fuente del fabricante en 8 fichas (Sonoff S31, Tapo P115, Tapo P125M, Kasa EP25, Aqara Smart Plug, Eve Energy, Tapo L535E y Tapo L530E). Corrección: el Tapo L535E da 1055 lm según TP-Link (no 1100), cambiado en su ficha, la portada, la guía de inicio, dos comparativas y la guía de compra de focos de 110 V

- [x] (2026-12-18) Fichas más completas: secciones "¿Funciona en tu país?" y "Qué necesitas para usarlo" en las 38 fichas, y 3–5 preguntas con fuente del fabricante en los 8 sensores. Corrección: el Sonoff SNZB-02P, SNZB-03P y SNZB-04P sí funcionan con Apple Home a través de un puente Matter (y sus 3 comparativas). El glosario ya tiene la marca `<main>`

(La tarea programada mueve aquí los temas terminados.)

- [x] (2026-12-11) T032 Productos nuevos: 3 controles infrarrojos WiFi — Broadlink RM4 mini, SwitchBot Hub Mini y control IR Tuya / Smart Life (categoría nueva)
- [x] (2026-12-09) T031 Guía: por qué tu WiFi se cae y cómo solucionarlo (canales, 2,4 GHz, demasiados dispositivos)
- [x] (2026-12-07) SEO: títulos y descripciones nuevos en 6 páginas que salían en el top 10–15 de Google sin clics (voltaje, medir consumo, Alexa vs Google Home, hub, Sonoff vs Tuya, relés sin neutro), y dos preguntas frecuentes que responden búsquedas reales ("¿Alexa es de Apple o de Google?", "¿El MINIR4 funciona sin neutro?")

- [x] (2026-12-02) T029 Guía: Thread y los Border Routers explicados
- [x] (2026-11-30) T028 Comparativa: enchufes con Matter vs enchufes WiFi clásicos (Tapo P125M, Eve Energy y Tapo P115)
- [x] (2026-11-27) SEO: 4 guías de compra por red eléctrica (`/mejores/`): mejores enchufes y focos inteligentes para 110 V y para 220 V, con selección por uso, tabla de todos los modelos que sirven en esa red, los que no sirven, preguntas frecuentes y enlaces desde la portada, las fichas y las páginas por país

- [x] (2026-11-27) T027 Productos nuevos: 2 enchufes con Matter (Tapo P125M y Eve Energy). El tercero (Meross MSS315) quedó fuera porque no se pudo confirmar su voltaje y clavija en la web del fabricante
- [x] (2026-11-15) SEO: 12 páginas por país (`/paises/`), una por cada país del selector, con su red eléctrica (voltaje, frecuencia y clavijas según WorldStandards), los productos del catálogo que funcionan allí, los que tienen versiones y los que no sirven, la frecuencia Z-Wave y preguntas frecuentes. Clavijas de Argentina, Uruguay y Paraguay corregidas según la misma fuente

- [x] (2026-11-11) SEO: descripciones que ya no salen cortadas (22 fichas, 4 comparativas, catálogo, comparador y privacidad), bloque "Sigue leyendo" en guías y comparativas, "Guías donde lo recomendamos" en las fichas, las 6 guías más recientes en la portada, el comparador como una sola dirección para Google (`/comparar#p=`), fechas reales en el sitemap para 56 de 61 páginas, y el build ahora falla con enlaces internos rotos o descripciones de comparativas de más de 155 caracteres

- [x] (2026-11-23) T024 Comparativa: Home Assistant con coordinador USB (Sonoff ZBDongle-E) vs hub Sonoff ZBBridge-P
- [x] (2026-11-16) T021 Guía: mitos y verdades de los focos inteligentes (consumo en espera, interruptor de pared, WiFi)
- [x] (2026-11-04) T015 Productos nuevos: 3 focos para redes de 220–240 V (WiZ A60 E27, Philips Hue A60 E27 y foco Tuya / Smart Life genérico)
- [x] (2026-11-02) T014 Guía: cómo medir el consumo eléctrico de tus electrodomésticos con enchufes inteligentes
- [x] (2026-10-30) T013 Reescribir guía antigua: Alexa vs Google Home vs Apple HomeKit, verificando cada dato y la disponibilidad en Latinoamérica (mantener la URL)
- [x] (2026-10-28) T012 Guía: cortes de luz: cómo reaccionan los enchufes, focos y relés inteligentes al volver la energía, y cómo protegerlos (estado tras el corte, UPS)
- [x] (2026-10-26) T011 Guía: comprar domótica en Amazon o AliExpress desde Latinoamérica — versión correcta, envío, aduana y garantía
- [x] (2026-10-23) T010 Comparativa: sensores de movimiento Aqara Motion P1 vs Sonoff SNZB-03P
- [x] (2026-10-21) SEO: descripción de la portada dentro de los 155 caracteres (Google la mostraba cortada con "…")
- [x] (2026-10-19) T008 Productos nuevos: 3 sensores — Aqara Motion Sensor P1, Sonoff SNZB-05P (fuga de agua) y Sonoff SNZB-01P (botón)
- [x] (2026-10-16) T007 Guía: qué es un hub domótico y cuándo lo necesitas (y cuándo no)
- [x] (2026-10-14) T006 Comparativa: interruptor inteligente vs foco inteligente: cuál conviene en cada caso
- [x] (2026-10-12) T005 Guía: 110–127 V o 220 V: qué revisar antes de comprar domótica (voltaje, clavija, rosca E26/E27, versiones por país)
- [x] (2026-10-09) T004 Guía: los primeros 5 dispositivos para empezar tu casa inteligente en Latinoamérica
- [x] (2026-10-07) T025 Reescribir guía antigua: Matter 1.4 → "Matter 1.4, 1.5 y 1.6" con el formato nuevo y datos de la CSA (misma URL). Corrección del catálogo: el Tapo L530E no tiene Matter
- [x] (2026-10-07) T020 Reescribir guía antigua: Zigbee vs Z-Wave vs WiFi con el formato nuevo, datos verificados y frecuencias Z-Wave por país (misma URL)
- [x] (2026-10-07) Diseño, paso 3: comparador nuevo (comparaciones frecuentes, productos con su dibujo, "¿te sirve?" para tu país, datos por secciones, "Solo lo que cambia", barra fija y enlace a la comparativa escrita)
- [x] (2026-10-07) Arreglo de diseño: los dibujos de las categorías de la portada tapaban el texto (y la misma regla para todos los dibujos del sitio)
- [x] (2026-10-07) SEO: redirecciones permanentes (301) de las direcciones antiguas con `.html` a la dirección limpia (antes Cloudflare usaba 307, temporal) y de `/guias` al índice de guías
- [x] (2026-10-07) T003 Guía: el enchufe o foco inteligente no se conecta al WiFi (red de 5 GHz, Smart Life / eWeLink / Tapo): solución paso a paso
- [x] (2026-10-05) T002 Comparativa: enchufes con medición de consumo — Sonoff S31 vs Tapo P115 vs Kasa EP25
- [x] (2026-10-03) Diseño, paso 2 "Tu país": el visitante elige su país y cada tarjeta y ficha dice si el producto funciona con su red; título de la portada con el país, foco regulable de 2500 a 6500 K y catálogo filtrado por su voltaje
- [x] (2026-10-03) Diseño, paso 1: sistema visual "Vitrina Obsidian" en todo el sitio (colores, letras, iconos, dibujos de producto, portada, fichas, catálogo, comparativas, guías y las 4 páginas antiguas)
- [x] (2026-10-03) Formato de guías con el estilo de los artículos originales (prompt editorial en `CLAUDE.md`): índice, H3, tablas, ventajas y desventajas, 3 recomendaciones del catálogo y veredicto por perfil. Guía de inicio reescrita así
- [x] (2026-10-03) T001 Técnico + Guía: formato de guías (`data/guias.json` + `scripts/guias.js`) y guía "Qué es la domótica y cómo empezar con menos de 50 USD" reescrita con datos verificados
- [x] (2026-10-02) Comparativa: sensores de puerta Aqara Door and Window Sensor T1 vs Sonoff SNZB-04P
- [x] (2026-10-02) SEO: quitar de las guías antiguas las "ofertas" con precios inventados, fusionar 2 guías duplicadas (301), fechas reales en el sitemap y etiquetas para compartir
- [x] (2026-10-21) T009 Guía: qué pasa con tu casa inteligente cuando se cae el internet, y alternativas que funcionan en local
- [x] (2026-11-06) T016 Comparativa: focos WiFi baratos vs focos Zigbee de marca
- [x] (2026-11-09) T017 Guía: cómo instalar un relé o interruptor inteligente con y sin neutro
- [x] (2026-11-11) T018 Comparativa: relés con neutro — Shelly 1 Gen4 vs Sonoff MINIR4
- [x] (2026-11-13) T019 Guía: Smart Life vs Tuya vs eWeLink: qué app usar y si se pueden mezclar marcas
- [x] (2026-11-18) T022 Productos nuevos: 3 interruptores — Sonoff MINIR4M (Matter), MOES ZS-EUB (Zigbee) y Sonoff DUALR3 Lite (2 canales)
- [x] (2026-11-20) T023 Guía: domótica en departamentos alquilados: instalaciones sin obras
- [x] (2026-11-25) T026 Guía: crea tu primera rutina en Alexa desde cero
- [x] (2026-12-04) T030 Comparativa: sensores de temperatura y humedad Aqara vs Sonoff SNZB-02P
- [x] (2026-12-14) T033 Comparativa: controlar aire acondicionado y TV por infrarrojo — Broadlink RM4 vs SwitchBot Hub vs control IR Tuya
- [x] (2026-12-16) T034 Guía: controlar el aire acondicionado split desde el celular para ahorrar energía
- [x] (2026-12-18) T035 Reescribir el glosario de domótica con todos los términos que hay que conocer (mantener la URL)
