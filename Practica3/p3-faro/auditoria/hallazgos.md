# Auditoría de seguridad · Autoescuela Faro

**Auditor/a:** Sergio Gonzalez
**Autorización:** firmada por la gerencia de la Autoescuela Faro el 11/1/2027.
**Alcance:** la red de servidores, solo dos máquinas: la web (10.80.1.10) y el servidor de datos (10.80.1.20).
Caja gris: se sabe qué máquinas hay, pero no cómo están configuradas. Sin tirar servicios, sin borrar ni cambiar nada.
La plataforma de teórica (balanceadores y nodos) **no** entra: se revisa aparte.

## Pruebas

Detrás de los dos puntos, **solo el dato**: sin la orden, sin la ruta y sin explicaciones.

- A2 · Fichero con datos de alumnos que se ve en la web: alumnos-2026.csv
- A2 · Contraseña del usuario profesor en la web: volante1
- A2 · Versión del servicio que contesta sin contraseña en datos: 8.0.2

## Hallazgos

De más grave a menos (se ordenan moviendo filas enteras). La nota, con punto; la gravedad, con la palabra de su tramo.

| ID | Máquina | Qué pasa | CVSS | Gravedad |
|---|---|---|:-:|---|
| H4 | 10.80.1.20 | Redis nos dice la version que utiliza que no tiene contraseña| 10 | Critical |
| H3 | 10.80.1.10 | Hydra es capaz de descubrir la contraseña del profesor | 9.8 | Critical |
| H2 | 10.80.1.10 | Robot dice las carpeta que no quiere que se lean : El atacante buscara ahi lo primero |6.5 | Media |
| H1 | 10.80.1.10 | 👀 Nginx dice su versión en la cabecera Server (nginx/1.26.3): el atacante sabe qué fallos buscar | 5.3 | Media |


## Recomendaciones

Una por hallazgo, en una línea: qué hay que cambiar.

- H1: 👀 `server_tokens off;` en Nginx.
- H2: `deny all`; denegamos rutas
- H3: `MaxAuthTries`; en ssh, `PasswordAuthentication no`; en ssh, `bantime`; en fail2ban, `maxretry`; en fail2ban 
- H4:  Configurarle una contraseña a redis y no dejarlo sin contraseña

## El IDS que propongo

- Dónde: NIDS, antes de que entren en el problema nuestro IDS lo detectara en nuestra red.
- Cómo detecta: anomalias, asi bloqueamos ataques de fuerza bruta y estamos preparados para nuevas tecnicas de hacking. Aunque asi estaremos menos protegidos contra ataques frecuentes, podremos enseñarle para que responda a ellos.
- Qué hace: IDS, que nos avise, ya que al ponerlo por anomalias habra muchos falsos positivos, por lo que nosotros seremos los encargados de cortarlos.

## Resumen para la gerencia

Vuestro sistemas tienen algunos errores en gestion de seguridad, tendreis que capar la version de vuestro servidor web nginx para evitar que descubran el software y ataquen la version. Debeis denegar rutas para evitar que se filtre vuestra informacion comprometida.
Aunque lo mas importante es que asegureis las conexiones a la web para que no or roben los credenciales; y, establecer una contraseña en redis para evitar que entren sin contraseña ya que ahora mismo no hay.
