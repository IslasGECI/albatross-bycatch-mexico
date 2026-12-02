
## Captura incidental

```{=latex}
\begin{tikzpicture}[remember picture,overlay]
\node[anchor=south,opacity=0.15] at (current page.south) {\includegraphics[width=\paperwidth]{reports/figures/illustration_longline_bycatch.png}};
\end{tikzpicture}

\begin{tcolorbox}[left, colback=white, colframe=white, boxrule=0pt, arc=1mm, width=0.5\textwidth, left=3mm, right=3mm, top=3mm, bottom=3mm]
```

- 25% de capturas son incidentales
- Aves marinas son más amenazadas
- Albatros por palangre y arrastre

```{=latex}
\end{tcolorbox}
```

## Estado del conocimiento

- La captura incidental está bien documentada en el Pacífico Norte
- Pesca en Golfo de California afecta pelícanos, bobos y cormoranes
- En el Pacífico mexicano hay vacíos de información

## Referencia

R.L. Lewison et al. (2014) https://doi.org/10.1073/pnas.1318960111

## Colonia reproductiva

La principal colonia reproductiva mexicana se encuentra en Isla Guadalupe

## Importancia

- Depredador tope
- Dispersión de nutrientes
- Especie sombrilla
- Especie indicadora
- Especie carismática

## Estatus de conservación

- Albatros de Laysan está casi amenazado a nivel mundial
- En México es una especie amenazada
- Contribuye a la meta 30×30 (meta 3 del MGBKM)

## Pregunta de investigación

¿Cuál es el riesgo de captura incidental del albatros de Laysan asociado con las actividades de pesca comercial en el Pacífico mexicano?

## Hipótesis

En el Pacífico mexicano, las áreas de alimentación del albatros de Laysan se traslapan con zonas de pesca comercial, propiciando el riesgo de captura incidental.

## Capítulos

- **Capítulo I: ¿Cuál es el área núcleo del albatros?** Identificar áreas clave de aves marinas y evaluar su protección por ANP.
- **Capítulo II: ¿Dónde se traslapa con pesca?** Cuantificar traslape entre áreas clave y pesca industrial, identificando artes y magnitud del riesgo potencial.
- **Capítulo III: ¿Cuándo ocurre el riesgo real?** Determinar momentos de interacción aves-embarcaciones y distinguir riesgo potencial de interacción efectiva.

## Capítulo I

I. ¿Están protegidas las áreas clave del albatros de Laysan?

- Identificación de áreas clave mediante seguimiento GPS
- Estimación de distribución de uso (KDE / UD)
- Traslape con Áreas Naturales Protegidas (ANP)
- Cuantificación de cobertura actual de protección
- Identificación de vacíos espaciales de conservación

## Seguimiento GPS

- Albatros de Laysan. Guadalupe. {{ guadalupe_min_year }}-{{ guadalupe_max_year }}
- Albatros de Laysan. Clarión. {{ clarion_min_year }}-{{ clarion_max_year }}
- Albatros de Laysan. San Benedicto. {{ san_benedicto_min_year }}

## Trayectoria y dominio

$$f_i : \{1,\dots,s_i\} \to \mathbb{R}^2, \quad i \in \{1,\dots,n\}$$

$$p_{i,t} = f_i(t), \quad t \in \{1,\dots,s_i\}$$

$$D = [x_{\min}, x_{\max}] \times [y_{\min}, y_{\max}]$$

$$x_{\min} = \min_{i,t} \pi_x(p_{i,t}), \quad x_{\max} = \max_{i,t} \pi_x(p_{i,t})$$

$$y_{\min} = \min_{i,t} \pi_y(p_{i,t}), \quad y_{\max} = \max_{i,t} \pi_y(p_{i,t})$$

## Componente de forrajeo

$$\mathcal{F}_i = \left\{ J \subseteq \{1,\dots,m_i\} : \operatorname{card}\left(\left\{ t \in \{1,\dots,s_i\} : p_{i,t} \in \bigcup_{j \in J} k_{i,j} \right\}\right) \ge \left\lceil \frac{s_i}{2} \right\rceil \right\}$$

$$J_i^{*} \in \arg\min_{J \in \mathcal{F}_i} \text{Área}\left( \bigcup_{j \in J} k_{i,j} \right)$$

$$K_i = \bigcup_{j \in J_i^{*}} k_{i,j}$$

## Rejilla y celdas

$$D = [x_{\min}, x_{\max}] \times [y_{\min}, y_{\max}]$$

$$x_{\min} = x_0 < x_1 < \cdots < x_{N_x} = x_{\max}$$

$$y_{\min} = y_0 < y_1 < \cdots < y_{N_y} = y_{\max}$$

$$C_{ab} = [x_{a-1}, x_a) \times [y_{b-1}, y_b)$$

$$a = 1,\dots,N_x, \quad b = 1,\dots,N_y$$

$$c_{ab} = \left( \frac{x_{a-1} + x_a}{2}, \frac{y_{b-1} + y_b}{2} \right)$$

## Matriz de solapamiento y pKBA

$$M = (M_{ab}) \in \mathbb{Z}_{\ge 0}^{N_x \times N_y}$$

$$M_{ab} = \sum_{i=1}^{n} \mathbf{1}_{K_i}(c_{ab})$$

$$\mathbf{1}_A(z) = \begin{cases} 1 & \text{si } z \in A \\ 0 & \text{si } z \notin A \end{cases}$$

$$\mathrm{pKBA} = \bigcup_{\substack{a,b \\ M_{ab} \ge \operatorname{med}(M)}} C_{ab}$$

## Área de estudio

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/mexico_eez_bounding_box_zoom_out.png}
```

## Distribución de uso individual

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/gps_albatross_50_percent_individual_kde_ars_all.png}
```

## Individuos por celda

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/ud_in_grid_map.png}
```

## Área clave y ANP en Guadalupe

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/gps_albatross_50_percent_potential_kba_ars_guadalupe_with_mpa.png}
```

## Área clave y ANP

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/gps_albatross_50_percent_potential_kba_ars_all_with_mpa.png}
```

## Representatividad del Kernel del 50% de los viajes de individuos de Albatros de Laysan {{ tracking_season_span }}

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/gps_albatross_50_percent_representative_assessment_ars_all.png}
```

## Modelo de crecimiento poblacional

```{=latex}
\vspace{0.6em}\par\begin{tcolorbox}[colback=white,colframe=black!70,title=Pendiente]
Figura generada fuera de este repositorio.
\end{tcolorbox}
```

## Capítulo II

II. ¿Dónde coincide el hábitat clave con la pesca industrial?

- Encontrar áreas de pesca con datos VMS de Conapesca
- Encontrar áreas de pesca con datos AIS de GFW
- Caracterización espacial del esfuerzo pesquero
- Cálculo de índices de traslape y riesgo potencial

## Eventos de palangre

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/longline_events_map.png}
```

## Hot spots de palangre

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/gfw_longline_hotspot_map_all.png}
```

## Hot spots de palangre binarios

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/gfw_longline_hotspot_binary_map_all.png}
```

## Área clave y hot spots de palangre

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/kba_and_gfw_longline_hotspot_map.png}
```

## Área clave y esfuerzo pesquero aparente

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/kba_and_gfw_apparent_fishing_effort_hotspot_map.png}
```

## Viajes de embarcaciones pesqueras CONAPESCA, 2014

```{=latex}
\vspace{0.6em}\par\begin{tcolorbox}[colback=white,colframe=black!70,title=Pendiente]
Figura generada fuera de este repositorio.
\end{tcolorbox}
```

## Viajes de embarcaciones pesqueras CONAPESCA, 2020

```{=latex}
\vspace{0.6em}\par\begin{tcolorbox}[colback=white,colframe=black!70,title=Pendiente]
Figura generada fuera de este repositorio.
\end{tcolorbox}
```

## Distribución combinada de pesca

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/combined_fishing_distribution_map.png}
```

## Hot spots de congestión VMS

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/vms_hotspot_map.png}
```

## Hot spots de congestión VMS binarios

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/vms_hotspot_binary_map.png}
```

## Puntos VMS de palangre

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/vms_longline_n_points_map.png}
```

## Área clave y palangre

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/kba_and_vms_longline_hotspot_map.png}
```

## Puntos VMS de arrastre

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/vms_trawler_n_points_map.png}
```

## Área clave y arrastre

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/kba_and_vms_trawler_hotspot_map.png}
```

## Área clave, palangre y arrastre

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/kba_and_vms_union_hotspot_map.png}
```

## Índice de solapamiento

Fieberg, J., & Kochanny, C. O. (2005)

```{=latex}
\vspace{0.6em}\par\begin{tcolorbox}[colback=white,colframe=black!70,title=Pendiente]
Figura generada fuera de este repositorio.
\end{tcolorbox}
```

## UDOI de albatros y palangre

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/ud_vms_longline_udoi_map.png}
```

## UDOI de albatros y arrastre

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/ud_vms_trawler_udoi_map.png}
```

## UDOI de albatros, palangre y arrastre

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/ud_vms_all_gear_udoi_map.png}
```

## Clasificación del UDOI

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/ud_vms_all_gear_classification_map.png}
```

## Capítulo III

III. ¿Cuándo ocurre realmente el riesgo?

- Identificar zonas de interacción
- Incorporar resultados de encuestas
- Desarrollo de metodología con Topological Data Analysis
- Clasificación de viajes: forrajeo vs tránsito
- Identificación de estados conductuales de alto riesgo
- Refinamiento de mapas de riesgo

## Señal de radar en Guadalupe

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/radar_signal_geographic_points_albatross_guadalupe.png}
```

## Señal de radar en la ZEE

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/radar_signal_geographic_points_in_eez.png}
```

## Área clave y hot spots de señal de radar

```{=latex}
\centering\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{reports/figures/kba_and_radar_signal_hotspot_map.png}
```

## Encuestas

::: columns
:::: column
- Ensenada
- Isla Guadalupe
- El Rosario
- Isla Cedros
- Isla Natividad
- Bahía Tortugas
- Bahía Asunción
::::

:::: column
- 272 encuestas
- febrero a mayo 2026
- 5% redes artesanales
- 5% redes industriales
- Área coincide en Cedros
- 0% palangre artesanal/industrial
- Otras especies en pesca artesanal
::::
:::

## TDA de trayectorias GPS

- Ventanas aleatorias de ~4 horas como unidades independientes
- Cálculo del diagrama de persistencia a partir de trayectorias GPS
- Transformación a imagen y vector de persistencia
- Clasificación experta: 1 = forrajeo (ARS), 0 = traslado
- Regresión logística para estimar probabilidad de forrajeo

## Forrajeo = 1, traslado = 0

```{=latex}
\vspace{0.6em}\par\begin{tcolorbox}[colback=white,colframe=black!70,title=Pendiente]
Figura generada fuera de este repositorio.
\end{tcolorbox}
```

- Imagen de persistencia
- Vector de persistencia
- Diagrama de persistencia
- Muerte

## Diagrama de persistencia del individuo 0A7

```{=latex}
\vspace{0.6em}\par\begin{tcolorbox}[colback=white,colframe=black!70,title=Pendiente]
Figura generada fuera de este repositorio.
\end{tcolorbox}
```

## Diagrama de persistencia del individuo H51

```{=latex}
\vspace{0.6em}\par\begin{tcolorbox}[colback=white,colframe=black!70,title=Pendiente]
Figura generada fuera de este repositorio.
\end{tcolorbox}
```

## Actividades

- Reunión con autoridades
- 4th World Seabird Conference

## Dependencias participantes

::: columns
:::: column
- SEMARNAT
- CONANP
- CONAPESCA
- IMIPAS
- CONABIO
- PROFEPA
::::

:::: column
- 6 dependencias
- 17 personas
::::
:::

## 4th World Seabird Conference

Hobart, Tasmania, Australia.

## Ruta crítica

```{=latex}
\begingroup\scriptsize
```

| Ruta crítica | 2026-1 (Ene–Jun) | 2026-2 (Jul–Dic) | 2027-1 (Ene–Jun) |
|:---|:---|:---|:---|
| Investigación dirigida | Ene–Dic | — | — |
| World Seabird Conference | Sep | — | — |
| Elaborar primer artículo | Ene–Sep | — | — |
| Someter primer artículo | Oct | — | — |
| Elaborar segundo artículo | Ene–Jun | Nov–Dic | — |
| Someter segundo artículo | — | — | Ene |
| Atender correcciones de revisores | — | — | Feb–Mar |
| Aceptación de alguno de los artículos | — | — | Abr |
| Examen de candidatura | — | — | May |
| Examen de titulación | — | — | Jun |
| Elaborar tercer artículo | — | — | Feb–May |
| Someter tercer artículo | — | — | Jun |

```{=latex}
\endgroup
```

## ¡Gracias!

evaristo.rojas@islas.org.mx
