# Añadir un proyecto nuevo

Sustituye `nombre` por el del proyecto, en minúsculas (por ejemplo, `toysrust`).

## 1. Subdominio

1. **Porkbun → DNS:** `CNAME`, host `nombre`, valor `iagoesteevezz.github.io`.
2. **GitHub → repo → Settings → Pages → Custom domain:** `nombre.iagoestevez.com`.
   Haz los pasos 1 y 2 seguidos: un DNS sin reclamar lo puede usar otra persona.
3. **Vite:** `base: '/'` (o `'./'`). Con `'/nombre-del-repo/'` la web sale en blanco.
4. Cuando GitHub emita el certificado, marca **Enforce HTTPS**. Si en media hora no sale,
   borra el dominio, espera 15 segundos y vuelve a ponerlo.
5. Si usa una API o Firebase, permite allí el dominio nuevo (CORS, dominios autorizados, clave de API).

Si está en Vercel, el dominio se añade en *Settings → Domains* y el `CNAME` es el que indique Vercel.

## 2. Web del proyecto

En `public/` (o en la raíz que se publique):

- `favicon.ico` con los tamaños 48, 32 y 16.
- `robots.txt`:

  ```
  User-agent: *
  Allow: /
  ```

En el `<head>`:

```html
<link rel="canonical" href="https://nombre.iagoestevez.com/" />
<link rel="icon" href="/favicon.ico" sizes="48x48" />
```

En GitHub, pon la dirección nueva en **About → Website**.

## 3. Imágenes para el portfolio

Van en `public/assets/`:

| Archivo | Medidas |
| --- | --- |
| `work-nombre.webp` | 1400×1400, fondo pastel liso y captura de 1092×788 centrada, con esquinas redondeadas |
| `work-nombre.mp4` | 960×720, H.264, 60 fps, sin audio, unos 8 s y menos de 1 MB |
| `work-nombre-poster.webp` | 800×600, primer fotograma del vídeo |

El vídeo solo hace falta si va a salir en la portada. Si cambias un archivo ya publicado,
añade `?v=2` a su dirección en el HTML para que no se vea el antiguo.

## 4. HTML

Cada proyecto aparece en **tres listas por página**, siempre en el mismo orden. Si el orden no
coincide, al pasar el ratón sale la imagen de otro proyecto. Copia el `<li>` de uno que ya esté:

1. `mouse-pos-list-image`: la imagen que sigue al ratón.
2. `work-items`: la lista de texto.
3. `work-tiles`: las tarjetas.

La clase del `<li>` es `design` para apps y `development` para juegos. Los filtros dependen de ella.

- **`work/index.html`:** todos los proyectos.
- **`index.html`:** solo 4. Si entra uno, sale otro de las tres listas.
- **Vídeos de la portada:** sección `horizontal-items` de `index.html`.

## 5. Contadores

| Dónde | Qué cuenta |
| --- | --- |
| `index.html` → *More work* | Todos los proyectos de `/work` |
| `work/index.html` → *Apps* | Los `design` |
| `work/index.html` → *Games* | Los `development` |
| `work/index.html` → *Archive* | Repositorios de GitHub |

## 6. Sitemap y publicar

1. Añade la dirección a `public/sitemap.xml` y pon la fecha de hoy en las páginas que cambien.
2. `npm run build` y revisa `/` y `/work` con `npm run preview`.
3. Commit y push a `main`: GitHub Actions lo publica solo.
4. Comprueba que `https://nombre.iagoestevez.com/`, `/favicon.ico` y `/robots.txt` abren sin redirigir.
