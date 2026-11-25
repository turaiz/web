# RAÍZ — web

Sitio público de RAÍZ viviendas industrializadas, publicado en https://turaiz.netlify.app.

Precios, cuotas, agregados, WhatsApp y textos fijos están en `config.json`. Lo usan la web y el bot de WhatsApp, y los administradores lo pueden cambiar por WhatsApp (`#precio refugio llave 75M`, ver `bot/README.md` en `turaiz/comercial-finanzas`). También se puede editar a mano en GitHub. Netlify publica cada cambio de la rama `main` automáticamente.

`index.html` trae una copia de respaldo de la configuración que solo se usa si `config.json` no carga.

Los costos, márgenes y documentos internos están en el repositorio privado `turaiz/comercial-finanzas`.
