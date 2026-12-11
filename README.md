# Landing del webinar · Consu Rocío

La landing de la clase en vivo. Es HTML estático, sin build: lo que está en `site/` es lo
que se publica.

- `site/webinar.html` — la landing, con el formulario de registro.
- `site/gracias-webinar.html` — la página de gracias, con el botón del grupo de WhatsApp.
- `site/privacidad.html`, `site/terminos.html`.
- `site/assets/vsl/config.js` — **todo lo que cambia de una clase a otra**: fecha, grupo de
  WhatsApp, y a dónde van los registros.

## A dónde van los registros

El formulario manda cada registro a dos lados:

1. **El sistema de Webinars** (repo `ATVSoft-Consu`), a `POST /api/track/registro`. Se ven
   en **Webinars → Registros**, con exportación a CSV. Es `webinar.registro` en la config.
2. **La planilla de Google** que ya tenía, que es la que dispara los emails. Es
   `webinar.webhook`.

Con el `token` del webinar cargado en la config (sale de Webinars → Integraciones), las
visitas y los registros se suman además al embudo de ese webinar. Sin token, los registros
se guardan igual.

## En el servidor

La landing y el sistema de Webinars viven en el mismo servidor. nginx sirve `site/` y
reenvía `/api/track/` al sistema (ver `deploy/nginx-landing.conf`):

```bash
git clone https://github.com/aleperea17/ATVSoft-LandingConsu.git /opt/consu-landing
D=clase.midominio.com
sed "s/clase.ejemplo.com/$D/" /opt/consu-landing/deploy/nginx-landing.conf > /etc/nginx/sites-available/consu-landing
ln -sf /etc/nginx/sites-available/consu-landing /etc/nginx/sites-enabled/consu-landing
nginx -t && systemctl reload nginx
certbot --nginx --redirect -d $D
```

Para actualizarla después: `cd /opt/consu-landing && git pull`. No hay nada que reiniciar.

Si la landing se publica en otro dominio que no pasa por ese nginx, en la config van las
direcciones completas: `registro: "https://<sistema>/api/track/registro"` y
`sdk: "https://<sistema>/api/track/sdk.js"`.

## En la compu

Con el backend de Webinars corriendo en el puerto 8020:

```bash
python deploy/landing-local.py
```

Abre en http://localhost:5191. En local el formulario **no** llama a la planilla de Google,
para no ensuciarla ni mandar mails a registros de prueba.
