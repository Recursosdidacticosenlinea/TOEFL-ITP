# TOEFL ITP Skills Practice

Página única que reúne todas las skills de TOEFL ITP, basadas en el libro Longman Preparation Course for the TOEFL Test (Pearson Education, Inc.).
Cada skill sigue publicada en su propio repositorio de GitHub (cuenta Recursosdidacticosenlinea);
esta página solo las enlaza, organizadas en Listening (19), Structure and Written Expression (60) y Reading (13).

- `index.html`: la página. La lista está en el arreglo `SKILLS` (`s` = sección, `tag`, `title`, `repo` = nombre del repositorio).
  La dirección de cada skill es `https://recursosdidacticosenlinea.github.io/<repo>/`.

## Agregar una skill nueva
1. Publícala como siempre en su propio repositorio con GitHub Pages.
2. Agrega una línea al arreglo `SKILLS` en `index.html`, por ejemplo:
   `{ s:"reading", tag:"Skill 14", title:"…", repo:"SKILL-14-…" },`

## Publicar
Repositorio público con `index.html`, `README.md` y `.nojekyll`; Settings → Pages → Branch `main`, carpeta `/ (root)`.
