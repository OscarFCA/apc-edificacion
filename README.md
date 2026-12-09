# Redirecciones (rama gh-pages)

Esta rama NO contiene el sitio. Solo páginas de redirección hacia
https://apcedificacion.com/, que es la única dirección canónica.

Existe porque el sitio estuvo publicado en GitHub Pages y Google indexó
esas URLs. Al apagar Pages quedaron en 404, y un 404 hace dos cosas malas:
Google tarda meses en soltar la URL, y la autoridad acumulada se pierde.
Estas páginas le dicen "se mudó aquí" (canonical + meta refresh), que
Google procesa como mudanza permanente y consolida en el dominio bueno.

El sitio real vive en la rama main y se despliega por FTP a HostGator.
No publicar el sitio en esta rama.
