# Papel y tinta

Espacio personal para escribir novelas, relatos y poemas: proyectos con sinopsis, personajes, lugares, trama y capítulos, editor, ideas, meta diaria de palabras y descarga en Word y PDF.

Toda la web está en `index.html`; no hay que instalar ni compilar nada.

## Publicarla

1. En GitHub: **Settings → Pages → Deploy from a branch**, rama `main`, carpeta `/ (root)`.
2. En Firebase: **Authentication → Configuración → Dominios autorizados**, añadir `skxkffl8.github.io`.
3. En Firebase: **Firestore Database → Reglas**, pegar el contenido de `firestore.rules` y publicar.

La configuración de Firebase que aparece en `index.html` es pública. Lo que protege los textos son las reglas: cada persona solo puede leer y escribir lo suyo.
