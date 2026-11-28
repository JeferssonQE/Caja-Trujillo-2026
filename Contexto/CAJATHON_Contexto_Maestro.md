# CAJATHON --- Alerta para proteger y oportunidad para crecer

> Documento maestro de contexto y diseño conceptual \| 26 de noviembre de 2026 Estado: propuesta de MVP, no sistema validado ni producto oficial de Caja Trujillo.

## 1. Desafío y contexto

**Microfinanzas resilientes al clima:** ¿Cómo podríamos anticipar los riesgos que los eventos climáticos representan para los negocios financiados por Caja Trujillo y desarrollar estrategias preventivas que fortalezcan su resiliencia?

Según el enunciado compartido durante la conversación, lluvias intensas, inundaciones y sequías pueden dañar infraestructura e inventarios, interrumpir operaciones y afectar ingresos, capacidad de pago y calidad de cartera. Se busca combinar ubicación, actividad económica, características del negocio y escenarios climáticos para anticipar y priorizar riesgos. La exposición no equivale necesariamente a pérdidas ni incumplimiento. Deben respetarse la privacidad y las políticas de riesgo. El reto busca analítica predictiva, prescriptiva, IA u optimización con valor funcional, no únicamente un dashboard o chatbot.

Insumos referenciales mencionados: ubicación, actividad económica y sector, cartera y exposición crediticia, comportamiento de pago, eventos climáticos, mapas de amenazas y vulnerabilidad, datos históricos y escenarios climáticos, sobreendeudamiento, datos sintéticos y portafolios de consumo, micro, pequeña, hipotecario y mediana empresa. Su entrega no está garantizada.

## 2. Evolución de la idea y decisiones

-   Inicialmente se plantearon alertas para proteger mercadería. Problema: depender de que el cliente lea y ejecute la recomendación.
-   No queremos utilizar el miedo a un desastre como argumento para vender un crédito.
-   Inspiración japonesa: aprender de pérdidas históricas, visualizar consecuencias y contar con mecanismos financieros de respaldo cuando la prevención no basta.
-   El clima puede perjudicar a un negocio y favorecer la demanda de otro, aunque ambos pueden estar expuestos a daños físicos.
-   Se eligió el **Semáforo Climático** para orientar cuándo invertir, ahorrar, esperar o protegerse.
-   Se eligió **Pulso Financiero** (nombre definitivo frente a Vitalidad Financiera) para comprender la capacidad económica sin imponer decisiones crediticias.
-   El asesor es el usuario principal. La prevención es un servicio de valor agregado, no una obligación de contratar otro producto.
-   El MVP prioriza clientes actuales: existe una relación crediticia y capital que proteger. La captación de nuevos clientes queda para una fase posterior.

**Propuesta de valor:** traducir el clima en consecuencias económicas y convertirlas en recomendaciones financieras explicables, sin reemplazar la evaluación crediticia.

## 3. Alcance del MVP

  ---------------------------------------------------------------------------------------------------
  Dimensión                           Delimitación propuesta
  ----------------------------------- ---------------------------------------------------------------
  Usuario                             Asesor de Caja Trujillo

  Segmento                            Microempresas, clientes actuales

  Región                              Piura

  Sectores                            Ferreterías, tiendas de ropa, bodegas

  Amenazas                            Lluvias intensas e inundaciones

  Datos                               Clima público real y cartera financiera sintética

  Producto                            Aplicación web de apoyo al asesor

  Horizonte                           Próximos días según disponibilidad y confianza del pronóstico
  ---------------------------------------------------------------------------------------------------

Piura, sectores y amenazas son delimitaciones preliminares propuestas durante el diseño. Confirmar duración del evento antes de comprometer el alcance. Como objetivo técnico inicial, 100--1000 clientes sintéticos y tres casos demostrativos; la cantidad no es un requisito oficial.

Fuera del MVP: AR, aplicación móvil independiente, WhatsApp automático, seguros, desembolso automático, integración con core bancario, captación de nuevos clientes, cobertura nacional, optimización integral de cartera. No construir un chatbot genérico.

## 4. Arquitectura y módulos exactos

``` mermaid
flowchart TD
 A[Clima público real] --> C[1. Memoria climática y financiera]
 B[Cartera sintética] --> C
 C --> D[2. Semáforo Climático]
 C --> E[3. Pulso Financiero]
 D --> F[4. Motor inteligente de recomendaciones]
 E --> F
 F --> G[Interfaz web del asesor]
 G --> H[Proteger / Ahorrar / Esperar / Invertir]
```

### 4.1 Memoria climática y financiera

-   Entrada: clima histórico, eventos, ubicación, sector, historial de ingresos y pagos.
-   Proceso: ETL, normalización temporal y geográfica, agregación por sector y evento, comparación con periodos sin evento, búsqueda de casos similares.
-   Salida: patrones históricos, variación de ingresos y mora, recuperación y número de casos disponibles.
-   Inspiración: Sompo Japan. Mostrar evidencia comparable, no inventar pérdidas físicas a partir de mora.
-   Con datos financieros sintéticos, los patrones económicos son simulados, aunque el clima sea real. No presentarlos como experiencia real de clientes de la caja.

### 4.2 Semáforo Climático

-   Entrada: pronóstico, ubicación, sector, mapas de amenaza y memoria histórica.
-   Verde: oportunidad comercial potencial; amarillo: incertidumbre o señales mixtas; rojo: amenaza a la continuidad.
-   Salida: estado, horizonte, factores explicativos, incertidumbre y exposición física separada de oportunidad de demanda.
-   Una ferretería puede vender más impermeabilizantes y a la vez sufrir inundación: el riesgo físico no debe quedar oculto por la oportunidad comercial.
-   No convertir probabilidad de lluvia directamente en probabilidad de inundación o mora.

### 4.3 Pulso Financiero

-   Entrada: ingresos, gastos, cuotas, saldo de deuda, atrasos, ahorros disponibles y antecedentes de recuperación.
-   Salida: capacidad favorable, moderada o vulnerable; indicadores y explicación. Si faltan datos, mostrar insuficiencia de información.
-   Indicadores iniciales: flujo libre = ingresos − gastos operativos − cuotas; cobertura de obligaciones = (ingresos − gastos operativos)/cuotas si cuotas \> 0; meses de reserva = ahorro líquido/gastos esenciales mensuales; atrasos y endeudamiento.
-   Proyectar flujo libre bajo escenarios de caída o aumento de ingresos y gastos extraordinarios. No confundir saldo de deuda con cuota mensual ni ahorro con ingreso.
-   Umbrales ilustrativos, no política bancaria: flujo libre/ingresos \>=20% favorable, 10--20% moderado, \<10% vulnerable; complementar con mora, liquidez y sobreendeudamiento. Estos límites deben calibrarse; no usar como aprobación o rechazo.
-   La evaluación oficial permanece en Caja Trujillo.

### 4.4 Motor inteligente de recomendaciones

Combina ambos módulos y compara acciones factibles, con explicación y prioridad. No aprueba ni rechaza préstamos.

  ---------------------------------------------------------------------------------------------------------------------
  Clima / Pulso     Favorable                 Moderado                   Vulnerable
  ----------------- ------------------------- -------------------------- ----------------------------------------------
  Favorable         Explorar inversión        Inversión gradual          Fortalecer liquidez antes de invertir

  Incierto          Preparar reserva y plan   Priorizar ahorro           Conservar liquidez

  Desfavorable      Evaluar prevención        Prevención de bajo costo   Atención prioritaria y apoyo según políticas
  ---------------------------------------------------------------------------------------------------------------------

Propuesta técnica mínima: generar acciones candidatas, estimar flujo de caja bajo escenarios, descartar las que comprometan obligaciones esenciales y ordenar las restantes por beneficio esperado y riesgo. Incluir alternativa de no intervenir. La matriz es una guía inicial, no el algoritmo completo.

Para evitar un sistema meramente de reglas, incorporar un modelo predictivo sencillo de variación de ingresos o riesgo de atraso (regresión logística/árboles como baseline, XGBoost opcional) y simulación de escenarios para comparar acciones. Entrenamiento sintético solo demuestra integración y comportamiento bajo supuestos. No atribuir causalidad a correlaciones históricas.

Salida sugerida: client_id, fecha, horizonte, estado_climatico, pulso_financiero, accion, alternativas, prioridad, impacto_estimado, supuestos, incertidumbre, fuentes y explicación.

### Interfaz del asesor (capa de presentación)

Lista priorizada, ficha del cliente, evidencia histórica, ambos indicadores, recomendación explicable y simulación económica sencilla. No constituye un quinto módulo analítico. El asesor revisa y decide si corresponde contactar al cliente.

## 5. Datos públicos y APIs

  -----------------------------------------------------------------------------------------------------------------------------------------------------------
  Fuente                          Uso                                                                 Acceso
  ------------------------------- ------------------------------------------------------------------- -------------------------------------------------------
  Open-Meteo Forecast             Lluvia, temperatura, probabilidad de precipitación                  https://open-meteo.com/en/docs

  Open-Meteo Historical Weather   Series históricas                                                   https://open-meteo.com/en/docs/historical-weather-api

  Open-Meteo Flood                Caudal fluvial modelado, no profundidad de inundación de un local   https://open-meteo.com/en/docs/flood-api

  SENAMHI                         Avisos, informes y eventos históricos                               https://www.senamhi.gob.pe/

  SENAMHI GOES-19                 Visualización satelital                                             https://www.senamhi.gob.pe/?p=satelites-goes19

  SIGRID/CENEPRED                 Mapas de amenazas y vulnerabilidad                                  https://sigrid.cenepred.gob.pe/sigridv3/

  INEI                            Contexto económico y sectorial                                      https://www.inei.gob.pe/
  -----------------------------------------------------------------------------------------------------------------------------------------------------------

Ejemplos de endpoints para Piura (coordenadas aproximadas de la ciudad):

``` bash
curl 'https://api.open-meteo.com/v1/forecast?latitude=-5.19&longitude=-80.63&daily=precipitation_sum,precipitation_probability_max,temperature_2m_max,temperature_2m_min&timezone=America%2FLima&forecast_days=7'
curl 'https://archive-api.open-meteo.com/v1/archive?latitude=-5.19&longitude=-80.63&start_date=2017-01-01&end_date=2017-04-30&daily=precipitation_sum,temperature_2m_max&timezone=America%2FLima'
curl 'https://flood-api.open-meteo.com/v1/flood?latitude=-5.19&longitude=-80.63&daily=river_discharge&forecast_days=7'
```

Los endpoints son ejemplos de integración, no fueron ejecutados en esta entrega. Verificar respuestas, unidades, cobertura, licencias y límites. Open-Meteo ofrece acceso gratuito para determinados usos no comerciales; producción bancaria requiere revisar términos comerciales. No se ha confirmado una API pública de SENAMHI GOES-19 ni descarga automatizada de todas las capas SIGRID. Para el MVP usar archivos públicos descargables cuando estén disponibles, con procedencia registrada; si no hay capa utilizable, limitar el análisis a exposición meteorológica y etiquetar escenarios de inundación como simulados. Guardar una copia local de datos obtenidos legalmente para demo offline.

## 6. Cartera financiera sintética

Generar con Python, NumPy, Pandas y semilla reproducible; Faker opcional, sin identidades reales. Tablas propuestas:

-   `clientes`: client_id, sector, distrito, lat, lon, fecha_alta.
-   `finanzas_mensuales`: client_id, mes, ingresos, gastos, ahorro_liquido, saldo_deuda, cuota, monto_pagado, dias_atraso, otras_obligaciones.
-   `clima_diario`: ubicación, fecha, precipitación, temperatura, fuente, fecha de consulta.
-   `eventos`: event_id, zona, fechas, tipo, severidad, procedencia.
-   `escenarios`: sector, exposición, variación simulada de ingresos, costo preventivo, supuestos y etiqueta sintética.

Generar ingresos estacionales, gastos relacionados con ventas, deuda amortizable, cuotas consistentes y atrasos asociados probabilísticamente con flujo y shocks. No hacer que todos los expuestos incumplan. Incluir casos sin impacto, oportunidades, recuperación y sobreendeudamiento. Separar periodos de entrenamiento y prueba por fecha/evento para evitar fuga de datos. No entrenar usando variables futuras. Registrar parámetros y distinguir columnas observadas de simuladas.

## 7. Casos demostrativos

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Caso                                                 Clima             Pulso             Acción
  ---------------------------------------------------- ----------------- ----------------- -------------------------------------------------------------------------
  Tienda de ropa expuesta a lluvia                     Rojo              Moderado          Elevar inventario si es seguro, reducir exposición y conservar liquidez

  Ferretería con demanda potencial y local protegido   Verde             Favorable         Evaluar compra gradual de productos pertinentes

  Bodega con demanda potencial pero deudas elevadas    Verde             Vulnerable        No impulsar deuda adicional; revisar liquidez
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------

Ejemplo ficticio: ingresos S/5000, gastos S/3000, cuotas S/1000, flujo libre S/1000. Si los ingresos caen 25% y gastos/cuotas permanecen constantes, el flujo libre pasa a −S/250. El motor debe mostrar esta sensibilidad, no prometer que ocurrirá.

## 8. Valor económico para cliente y caja

-   Desfavorable: reducir pérdidas de negocio y riesgo de atraso sobre capital existente; priorizar atención de asesores.
-   Incierto: conservar liquidez y facilitar ahorro voluntario. Los depósitos no son utilidad directa: generan fondeo con costos y obligaciones.
-   Favorable: detectar oportunidades de inversión y posibles renovaciones rentables, siempre sujetas a capacidad de pago y evaluación oficial.
-   La prevención no debe depender de vender otro crédito. No garantizar que el cliente ejecute recomendaciones.

Modelo de evaluación para la caja: pérdida esperada = PD × LGD × EAD (probabilidad de incumplimiento, pérdida dado incumplimiento y exposición). Beneficio incremental = pérdida esperada sin acción − pérdida esperada con acción + margen incremental neto de nuevas operaciones − costos adicionales de intervención. Evitar doble conteo de riesgo y costos. Si no hay PD/LGD calibradas, usar escenarios explícitos, no cifras de rentabilidad real.

Ejemplo ficticio: exposición S/10000, LGD 50%, PD sin acción 12% y con acción 8% → pérdida esperada S/600 vs S/400. Si intervención cuesta S/80, beneficio esperado S/120 bajo esos supuestos. No es evidencia de eficacia. Para el cliente comparar pérdida potencial evitada, costo de prevención y flujo disponible.

## 9. Estado del arte y referentes internacionales

Los siguientes referentes y enlaces fueron recopilados en la investigación previa de la conversación. No se han reabierto ni verificado nuevamente para esta entrega. Las cifras se conservan con su contexto y deben cotejarse con el documento original antes de presentarlas al jurado. No equivalen a resultados de nuestra solución.

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Referente                                           Qué hace                                                                                    Qué adoptamos                                                 Evidencia / límite
  --------------------------------------------------- ------------------------------------------------------------------------------------------- ------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------
  Sompo Japan (Japón), Sumai no Hazard Map            Combina historial de indemnizaciones y mapas oficiales para orientar asesores               Memoria climática y explicación personalizada                 Uso reportado desde 2018; sin impacto financiero aislado encontrado

  Tokio Marine (Japón), Kantan Risk Map               Visualiza exposición geográfica a amenazas                                                  Semáforo y comunicación de consecuencias                      90 mil+ visualizaciones reportadas marzo 2023--abril 2026; verificar periodo; no pérdidas evitadas

  Tokio Marine, Disaster Experience AR                Visualización de escenarios de inundación con AR                                            Inspiración visual, fuera del MVP                             No se confirmó enlace de instalación vigente ni eficacia económica

  Development Bank of Japan, BCM Rated Loan           Evalúa continuidad empresarial y ofrece condiciones preferenciales según evaluación         Incentivos y resiliencia, sin imponer crédito                 Programa desde 2006; no reducción de mora aislada identificada

  Shizuoka Bank (Japón)                               Simulación de solvencia ante terremoto                                                      Pruebas de resistencia financiera                             Ejercicio de escenarios, no pérdidas evitadas; terremoto no es amenaza climática

  PURE Situation Room (EE. UU., grupo Tokio Marine)   Monitoreo proactivo y coordinación de respuesta                                             Asesor identifica clientes sin esperar que abran una app      Actividad operativa documentada; no prueba de rentabilidad bancaria

  FM Global (EE. UU.)                                 Recomienda inversiones preventivas a empresas aseguradas                                    Comparar costo de prevención con pérdida potencial            85% menos daños reportados en empresas preparadas durante Katrina; comparación observacional, verificar definición

  Swiss Re (Suiza)                                    Herramientas de análisis geográfico y riesgo financiero                                     Simulación de consecuencias económicas                        Sin reducción de pérdidas atribuible a herramienta identificada

  Flood Re (Reino Unido), Build Back Better           Cobertura adicional de hasta £10000 para mejoras de resiliencia elegibles tras inundación   Evitar repetir vulnerabilidades                               Seguro residencial, no microcrédito; no copiar producto en MVP

  BRAC (Bangladesh)                                   Crédito contingente ante inundaciones                                                       Alternativas financieras preparadas                           Evaluación experimental reporta mejoras de recuperación y pagos; verificar cifras antes de citar; no prueba de rentabilidad neta

  VisionFund ARDIS                                    Seguro paramétrico y liquidez institucional                                                 Protección de cartera independiente de la acción individual   Referente de fase futura, requiere asegurador y contrato; riesgo de base

  Bank of Baroda (India), bob World Kisan             Información meteorológica, agrícola y servicios financieros                                 Valor agregado para clientes                                  No se encontró beneficio financiero cuantificado atribuible al servicio

  MYbank (China), Tomtit                              Satélites, clima y datos agrícolas para evaluación crediticia                               Integración de datos y monitoreo                              Caso agrícola; no extrapolar a comercio ni afirmar reducción de mora

  Japan Weather Association / ITOCHU                  Pronóstico de demanda textil según clima                                                    Oportunidades comerciales                                     Simulación Adastria: error 23% a 9%, no ventas efectivamente ganadas; verificar informe
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### Fuentes y enlaces de consulta

**Japón:**

-   Sompo Japan: https://www.sompo-hd.com/en/csr/action/customer/content2/
-   Tokio Marine, aplicación web: https://www.tokiomarine-nichido-bousai-report.com/
-   Tokio Marine, Value Creation Book 2026: https://www.tokiomarinehd.com/en/ir/download/Tokio_Marine_Value_Creation_Book_2026_e.pdf
-   Tokio Marine, documento de AR: https://www.tokiomarinehd.com/en/ir/download/k82ffv0000009wcn-att/k82ffv0000009wd7.pdf
-   DBJ BCM: https://www.dbj.jp/service/sustainability_rating/bcm/index.html
-   DBJ rating: https://www.dbj.jp/en/service/rating/
-   DBJ Crisis Response: https://www.dbj.jp/en/service/crisis/
-   DBJ gestión de riesgos: https://www.dbj.jp/en/company/governance/risk_management.html
-   Shizuoka Bank, documento Banco de Japón: https://www.boj.or.jp/en/finsys/c_aft/data/fsc0608be11.pdf
-   Banco Mundial, Resilient Industries in Japan: https://documents1.worldbank.org/curated/en/757291604041567018/pdf/Resilient-Industries-in-Japan-Lessons-Learned-in-Japan-on-Enhancing-Competitive-Industries-in-the-Face-of-Disasters-Caused-by-Natural-Hazards.pdf
-   Ministerio de Finanzas de Japón, reaseguro de terremotos: https://www.mof.go.jp/english/policy/financial_system/earthquake_insurance/outline_of_earthquake_insurance.html
-   FSA Japón, medidas financieras tras terremoto: https://www.fsa.go.jp/common/conference/danwa/2012/20121009/02.pdf
-   Japan Finance Corporation: https://www.jfc.go.jp/n/english/mbis/pdf/jfc_micro_2020.pdf
-   RIETI, efectos de inundaciones sobre crédito e inversión: https://www.rieti.go.jp/jp/publications/dp/22e088.pdf
-   JWA demanda: https://weather-jwa.jp/en/news/articles/post9190
-   ITOCHU: https://www.itochu.co.jp/en/news/press/2020/201125.html

**Otros países:**

-   PURE: https://www.pureinsurance.com/service/pure-situation-room
-   FM Global: https://www.prnewswire.com/news-releases/fm-global-urges-property-owners-to-avoid-complacency-following-us-presidential-task-force-report-on-hurricane-resiliency-220384161.html
-   Swiss Re: https://www.swissre.com/our-business/public-sector-solutions/risk-insights-digital-tools.html
-   Flood Re: https://www.floodre.co.uk/buildbackbetter/
-   BRAC, J-PAL: https://www.povertyactionlab.org/evaluation/protecting-agricultural-households-against-floods-through-flexible-microfinance
-   CGAP, instituciones adaptativas: https://www.cgap.org/research/publication/built-to-adapt-inclusive-financial-institutions-in-changing-climate
-   Bank of Baroda: https://bankofbaroda.bank.in/business-banking/rural-and-agri/baroda-kisan
-   MYbank: https://ccx.smu.edu.sg/ami/issues/volume-10-issue-2/case-point/chinas-mybank-creating-shared-value?new=1
-   IFC, soluciones digitales de riesgo climático agrícola: https://www.ifc.org/content/dam/ifc/doc/2024/mapping-of-digital-solutions-to-support-financial-services-providers-in-assessing-climate-impact-on-agricultural-portfolios-ifc-2023.pdf

### Aprendizaje de Japón

La resiliencia no depende exclusivamente de la conducta del cliente: prevención, garantías, seguros/reaseguros, liquidez y pruebas de estrés distribuyen riesgos. El esquema estatal japonés de terremotos cubre principalmente viviendas y bienes domésticos, no directamente inventarios ni préstamos. No demuestra que los bancos nunca quiebren. Nuestra solución adopta inteligencia preventiva y apoyo a decisiones, no reproduce el sistema estatal.

## 10. Antecedentes en Perú y Caja Trujillo

-   Galaxy One: sistema de flujo crediticio en implementación según entrevista recopilada previamente; no se confirmó que incorpore el motor climático propuesto. https://microfinanzas.pe/caja-trujillo-apuesta-por-la-tecnologia-y-la-cultura-para-elevar-su-productividad-entre-2027-y-2028/
-   Cartera Digital: antecedente de herramientas para asesores. https://www.camaratru.org.pe/web2/images/revistas/PDF/2019/9.NOVIEMBRE2019.pdf
-   Proyecto Conoce: antecedentes de analítica, geolocalización y segmentación. https://revistaganamas.com.pe/caja-trujillo-reforzo-cuatro-ejes-en-su-ruta-a-la-transformacion-digital/
-   Moody's Local, exposición a reprogramaciones por clima: https://moodyslocal.com.pe/wp-content/uploads/2025/03/MLPE_Comunicadodeprensa_CMACTrujillo_27032025-1.pdf
-   BCRP, investigación sobre El Niño y crédito: https://www.bcrp.gob.pe/docs/Publicaciones/Documentos-de-Trabajo/2025/documento-de-trabajo-007-2025.pdf
-   Caja Nuestra Gente, antecedente de seguro indexado El Niño: https://unfccc.int/files/adaptation/cancun_adaptation_framework/loss_and_damage/application/pdf/giz_1.pdf

No se ha demostrado ausencia de herramientas equivalentes en Perú ni en Caja Trujillo. La diferenciación propuesta es combinar evidencia histórica, amenaza/oportunidad climática, capacidad financiera y recomendación prescriptiva explicable. Confirmar con mentores qué existe y cómo complementar Galaxy One o Cartera Digital sin duplicarlos.

## 11. Stack y construcción

Propuesta: Python + Pandas/NumPy + scikit-learn; FastAPI; SQLite para MVP o PostgreSQL si se necesita; React o interfaz web simple; Leaflet opcional si hay capas disponibles. No usar todas las tecnologías por obligación.

Orden: (1) probar API y guardar datos; (2) generar cartera y escenarios; (3) integrar memoria y modelo base; (4) calcular pulso; (5) comparar acciones; (6) conectar interfaz; (7) probar tres casos y documentar limitaciones. Priorizar un flujo completo antes de agregar mapas o funciones secundarias.

## 12. Evaluación de Concept Solution

Basado en los seis puntos visibles de la captura compartida, no en una rúbrica completa con ponderaciones.

  ---------------------------------------------------------------------------------------------------------------------------------------
  Requisito                                            Respuesta                                 Estado
  ---------------------------------------------------- ----------------------------------------- ----------------------------------------
  01\. No se exige prototipo funcional en esta etapa   Documento conceptual                      Cubierto

  02\. Flujos y bocetos opcionales                     Arquitectura y casos de uso               Cubierto

  03\. Pueden aprovechar componentes existentes        APIs, librerías y metodologías            Planificado

  04\. Identificar qué construir/adaptar               Cuatro módulos y web                      Definido

  05\. Alcance realista                                Una región, tres sectores, dos amenazas   Definido; confirmar tiempo

  06\. Datos autónomos                                 Clima público y cartera sintética         Definido; verificar acceso y licencias
  ---------------------------------------------------------------------------------------------------------------------------------------

Criterios del jurado: alineación al desafío (prevención y resiliencia), impacto potencial (cliente y cartera), viabilidad técnica (datos y métodos disponibles), factibilidad (MVP delimitado). No asignar porcentajes oficiales inventados.

## 13. Métricas y validación

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------
  Métrica                             Método
  ----------------------------------- ----------------------------------------------------------------------------------------------------------------------------
  Calidad de datos                    Cobertura, faltantes, coherencia y trazabilidad

  Modelo predictivo                   MAE para variación de ingresos; precision/recall y calibración para atrasos, comparados con baseline

  Motor de recomendaciones            Casos de prueba, cumplimiento de restricciones, explicabilidad y comparación con no intervención

  Impacto económico                   Diferencia de pérdidas esperadas y costos bajo escenarios explícitos

  Operación                           Tiempo de análisis por cliente y tiempo de respuesta

  Validación futura                   Piloto con datos anonimizados, seguimiento de adopción, mora, continuidad, costos y rentabilidad frente a grupo comparable
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------

Con datos sintéticos solo se valida funcionamiento técnico bajo supuestos, no eficacia real. La acción del cliente sigue siendo necesaria para algunas medidas; medir adopción y ofrecer alternativas de bajo costo, sin coerción. El banco puede priorizar seguimiento y gestionar exposición independientemente de esa adopción.

## 14. Texto consolidado para Concept Solution

Durante la hackatón desarrollaremos una plataforma web de apoyo a los asesores de Caja Trujillo, enfocada inicialmente en clientes del segmento microempresa de Piura. La solución integrará información climática pública y datos financieros sintéticos mediante cuatro módulos: Memoria Climática y Financiera, Semáforo Climático, Pulso Financiero y Motor Inteligente de Recomendaciones. Permitirá anticipar amenazas y oportunidades climáticas, analizar la capacidad financiera y generar recomendaciones explicables de prevención, ahorro, espera e inversión, sin sustituir las políticas crediticias de Caja Trujillo. El desarrollo será autónomo respecto de los sistemas internos de la caja y se demostrará mediante escenarios simulados.

## 15. Pendientes y decisiones no cerradas

-   [ ] Verificar acceso real a APIs y capas geográficas, licencias y disponibilidad histórica.
-   [ ] Cotejar cifras y enlaces de referentes internacionales con originales.
-   [ ] Confirmar tiempo de hackatón, tamaño de equipo y stack definitivo.
-   [ ] Definir parámetros sintéticos y algoritmo prescriptivo con supuestos transparentes.
-   [ ] Confirmar si existen herramientas similares dentro de Caja Trujillo.
-   [ ] Validar capacidad predictiva, adopción e impacto financiero con datos reales en una fase posterior.

**Principio rector:** no basta con saber si es buen momento para invertir; debemos comprender si es buen momento para que ese cliente invierta. Proteger el capital existente y generar oportunidades sostenibles, sin fomentar sobreendeudamiento.
