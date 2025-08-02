Si el campo image está vacío y se intenta acceder a movie.image.url, se generará un error. Por eso se debe verificar con {% if movie.image %} antes de usar la imagen.

Las imágenes se almacenan automáticamente en la carpeta media/movies/.