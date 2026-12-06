# Medir y cartografiar la confianza en la inteligencia artificial sanitaria

Presentación web del proyecto CONFIIA para «Entre dos orillas. I Encuentro Argentino-Español de Filosofía de la Inteligencia Artificial» (Buenos Aires, 9, 10 y 11 de marzo de 2027, CONICET y SADAF).

Aníbal Astobiza (Universidad de Granada) y Ramón Ortega Lozano (Universidad Pontificia Comillas). Proyecto PID2024-156166OA-I00, financiado por MICIU/AEI/10.13039/501100011033 y cofinanciado por el FSE+.

## Publicar en GitHub Pages

1. Crea un repositorio y sube el contenido de esta carpeta (`index.html`, `assets/`, `.nojekyll` y este archivo) a la raíz de la rama `main`.
2. En el repositorio abre Settings y luego Pages. En "Build and deployment" elige "Deploy from a branch", rama `main`, carpeta `/ (root)`.
3. En un minuto la charla estará en `https://anibalmastobiza.github.io/I-Encuentro-Argentino-Espanol-de-Filosofia-de-la-IA-Buenos-Aires-9-11-marzo-2027/`.

Es una sola página estática. No necesita compilación ni conexión una vez cargada, así que también funciona desde una copia local abriendo `index.html`.

## Controles

Flecha derecha, espacio o AvPág muestran el paso siguiente. Varias diapositivas revelan sus puntos uno a uno. Flecha izquierda o RePág retroceden. `F` alterna la pantalla completa. `Inicio` y `Fin` saltan a la primera y a la última diapositiva. En pantalla táctil, desliza. La dirección termina en `#n`, de modo que un enlace puede apuntar a la diapositiva n con todos sus puntos visibles.

## Estructura (25 diapositivas)

| N.º | Contenido |
| --- | --- |
| 1 | Portada con autores y logos de CONFIIA, MICIU, AEI y Unión Europea |
| 2 | Equipo CONFIIA con fotografías |
| 3 a 7 | Contexto. Informe ARISE, España, América Latina y síntesis |
| 8 a 15 | Parte 1. Lo que hemos hecho |
| 16 a 22 | Parte 2. Escala psicométrica y mapa UMAP |
| 23 a 25 | Cierre, referencias y agradecimientos |

## Demos en vivo

- Diapositiva 11. Encuadre del error. Se sortea una de las dos frases del Estudio 1, se valora de 0 a 6 y se muestran las medias de la muestra (n = 507). Las frases son traducción al castellano de las originales en inglés.
- Diapositiva 13. Señales de proceso y de resultado. Se elige la señal que se cree más influyente y se muestran los efectos publicados en arXiv:2611.00007 (275 profesionales, 16 escenarios). Solo aparecen las cuatro señales cuyo efecto recoge el resumen del trabajo.
- Diapositiva 19. Banco piloto de ítems, con las versiones para profesionales (8 ítems) y para pacientes y ciudadanía (7 ítems) tomadas de `anibalmastobiza.github.io/HERRAMIENTA-PSICOMETRICA-CONFIIA`. Nada se guarda ni se envía. El botón "Perfil de ejemplo" rellena las respuestas para ahorrar tiempo en sala.
- Diapositiva 21. UMAP ejecutado en el navegador con `umap-js`. **Los datos son simulados**: 360 respondientes (180 profesionales y 180 pacientes), 7 dimensiones y 3 ítems por dimensión, generados a partir de cuatro perfiles hipotéticos definidos en el código (`PROF` y `MIX` en `index.html`). Dos de los perfiles tienen la misma puntuación total esperada y formas distintas, para mostrar que la suma no los distingue. Si antes se ha completado la demo de la diapositiva 19, el perfil propio aparece en el mapa como "Tú". La simulación usa una semilla fija, y el botón "Otra semilla" cambia solo la semilla de UMAP.
- Diapositivas 10 y 12. Factores pulsables y gráfico con detalle al pasar el cursor.

## Fuentes de las cifras

- Contexto general. Brodeur, Goh, Rodman, Chen et al. (2026), *The State of Clinical AI*, ARISE, y su presentación por Brodeur y McCoy en el coloquio de la Stanford Division of Computational Medicine (15 de enero de 2026, youtube.com/watch?v=RsjoCfvQ27s).
- España. Ministerio de Sanidad, *Barómetro Sanitario 2025* (sección de inteligencia artificial) y eIASNS. Reglamentos (UE) 2024/1689 y 2026/1744.
- América Latina. OPS, nota del 18 de noviembre de 2025 sobre su estudio regional de IA y fuerza de trabajo en salud. Kandany et al. (2026), *Revista Española de Educación Médica*. Allende & Brea (2026), *LA LEY*.
- CONFIIA. Publicaciones del proyecto enlazadas en anibalmastobiza.github.io/CONFIIA y análisis de los dos estudios en línea (1.126 participaciones).

La lista completa está en la diapositiva 24.

## Créditos

Las fotografías del equipo y los logos proceden de la web del proyecto CONFIIA. Tipografías Red Hat Display y Red Hat Text (SIL Open Font License, ver `assets/fonts/`). Biblioteca `umap-js` 1.4.0 de Google PAIR (licencia en `assets/vendor/LICENSE-umap-js.txt`). El motor de diapositivas es el mismo de `cogsci27-talk`.
