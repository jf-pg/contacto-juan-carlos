EJERCICIO SEO - JUAN CARLOS

ARCHIVOS
- index.html: página de contacto con formulario.
- styles.css: estilos y diseño adaptable a móviles.
- robots.txt: indica a los robots que pueden rastrear el sitio y dónde está el sitemap.
- sitemap.xml: mapa del sitio. IMPORTANTE: sustituye URL_PUBLICA por la URL real de GitHub Pages.

PUBLICACIÓN RÁPIDA CON GITHUB PAGES
1. Crea/inicia sesión en https://github.com
2. Crea un repositorio público llamado, por ejemplo, contacto-juan-carlos.
3. Sube index.html, styles.css, robots.txt y sitemap.xml.
4. En Settings > Pages, en Build and deployment, selecciona Deploy from a branch.
5. Selecciona la rama main y la carpeta /(root), y guarda.
6. Espera a que GitHub Pages publique la web. La URL será similar a:
   https://TU-USUARIO.github.io/contacto-juan-carlos/

SEO Y GOOGLE SEARCH CONSOLE
1. Entra en https://search.google.com/search-console
2. Añade una propiedad de tipo URL prefix con la URL pública exacta.
3. Completa la verificación siguiendo el método que te indique Search Console.
   En GitHub Pages suele ser práctico usar la etiqueta HTML de verificación:
   copia la metaetiqueta que facilita Google y colócala dentro de <head> en index.html.
   Vuelve a subir el archivo y pulsa Verificar.
4. En Search Console > Sitemaps, introduce:
   sitemap.xml
5. En Inspección de URLs, pega la URL completa de la página principal.
6. Pulsa Probar URL publicada. Comprueba si Google puede acceder y si la página
   permite la indexación. Si todo está correcto, pulsa Solicitar indexación.
7. Consulta después Indexación > Páginas para revisar el estado. La indexación
   puede tardar; solicitarla no garantiza que Google la incluya inmediatamente.

COMPROBAR CÓMO VE GOOGLE LA PÁGINA
- Usa la prueba de resultados enriquecidos: https://search.google.com/test/rich-results
  (es una comprobación complementaria; un formulario de contacto normalmente no
  genera resultados enriquecidos).
- La herramienta principal para comprobar acceso e indexabilidad es la Inspección
  de URLs de Search Console.

IMPORTANTE SOBRE EL FORMULARIO
El formulario de este ejemplo valida los campos en el navegador y muestra un aviso,
pero no envía ni almacena datos. Para recibir consultas reales hay que conectarlo
a un servicio de formularios o desarrollar un backend. No introduzcas datos personales
reales durante las pruebas.

EVIDENCIAS PARA ENTREGAR
Haz capturas de:
1. Página publicada y formulario visible.
2. Search Console con la propiedad verificada.
3. Sitemap enviado y estado que muestre Google.
4. Inspección de URL con el resultado de la prueba publicada.
5. Informe de indexación de páginas.
Si Google aún no ha indexado la página, indica que se ha solicitado la indexación
y adjunta el estado que aparece; no afirmes que está indexada si no lo está.
