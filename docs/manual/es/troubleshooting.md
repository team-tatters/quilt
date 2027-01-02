---
title: Solución de problemas y preguntas frecuentes
description: Qué mirar cuando no llegas al hub, cuando el agente predeterminado no arranca, cuando no llegan notificaciones al móvil o cuando una terminal no se abre.
---

# Solución de problemas y preguntas frecuentes

Hay dos lugares que mirar primero. El signo de interrogación (**Guide**), al pie de la barra de iconos, muestra qué funciona y qué falta en el hub que estás viendo, y dónde arreglarlo. **Ajustes › Inicio** te avisa, con `requiere atención` y una línea de motivo, de cuál de las cuatro paradas de Inicio necesita un ajuste. A continuación están los casos frecuentes y cómo resolverlos.

## No llego al hub

Si no puedes llegar al hub que abriste, aparece un aviso justo debajo de la franja superior: a qué hub (nombre y dirección) no llegas, qué ha pasado (tiempo de espera agotado, rechazo, nombre no encontrado, la clave no coincide, el hub de esta máquina está apagado) y qué puedes probar.

![El aviso cuando no llegas al hub: qué hub es, qué ha pasado y qué probar, con retry y connection. La ruta del socket está enmascarada.](/captures/guide/hub-unreachable.webp)

- Comprueba que estáis en la misma red o que Tailscale está activo en los dos lados.
- Comprueba que el Mac del hub está despierto.
- Si acabas de cambiar de red, espera un momento: la app busca sola las otras direcciones del hub ([Móviles y dispositivos](phone.md)). `answered with another key` significa que el hub de esa dirección no es con el que emparejaste.
- Si es el hub de esta máquina, inícialo en `Ajustes › Instalación, actualización y copia`.
- `retry` vuelve a preguntar al instante, y `connection` abre el panel de conexión. El texto original del error se ve al desplegar `original error`.

Cuando el hub vuelve a responder, el aviso desaparece solo.

## El agente predeterminado no arranca

- **"not started yet — the first message starts it"** no es un error. Arranca cuando envías el primer mensaje.
- Si el agente no está en esa máquina, aparece una tarjeta en el Summary. Instálalo con `copiar el comando de instalación` y pulsa `reiniciar`. Para que otro agente sea el predeterminado, elígelo en `Ajustes › Agentes y modelos › Agente predeterminado` y pulsa `guardar y reiniciar el hub`.
- Si la sesión ha caducado, vuelve a iniciar sesión en la terminal (`claude auth login`, `codex login`, `agy`). `comprobar de nuevo`, en `Ajustes › Agentes y modelos › Agente predeterminado`, vuelve a leer el estado.
- El hub también encuentra los agentes instalados con nvm, asdf o Homebrew en el PATH de la shell de inicio de sesión. Si aun así no lo encuentra, escribe la ruta en Advanced › command de Default agent.

## No llegan notificaciones al móvil

1. Mira la fila `push`, arriba de `Ajustes › Notificaciones` en el móvil. Si dice `off`, indica qué falta.
2. La carpeta de inicio del hub tiene que tener la clave de notificaciones push. Un iPhone instalado con TestFlight necesita la clave de producción, y Android, `fcm/service-account.json` ([Móviles y dispositivos](phone.md)).
3. Mientras estás delante de la consola del Mac, las notificaciones push no se envían a propósito.
4. Si el permiso de notificaciones del sistema está desactivado, actívalo en la app Ajustes, en Notificaciones › Quilt. Usa `enviar una notificación de prueba` para comprobar que las notificaciones llegan.
5. Si en Android llegan tarde, permite la actividad en segundo plano en los ajustes de batería de Quilt.

## El código de conexión no funciona

Un código funciona una vez, en un plazo de 10 minutos. Si ha caducado o ya se usó, crea uno nuevo. Los códigos para el móvil y la consola se pegan en `Ajustes › Dispositivos y otros hubs › Conectar a un hub`, y los de otros hubs, en el campo plegado del final de la pantalla de conexión de `Conectar otro hub`, la cuarta parada. Comprueba también que el hub acepta otros dispositivos (`dejar entrar a otros dispositivos`).

## No se conecta con otro hub

- Si en la lista de búsqueda el otro aparece como `no answer`, esa máquina no tiene Quilt, está apagada o no está escuchando. Activa `dejar entrar a otros dispositivos` en esa máquina. Los dos lados tienen que estar escuchando.
- La persona del otro lado tiene que pulsar `allow` en 10 minutos. Comprobad entre los dos que los cuatro dígitos coinciden.

## Las aprobaciones no llegan al Inbox

- Puede que las reglas de aprobación hayan fijado esa llamada en allow o deny. Comprueba qué regla decide con `Probar` en `Ajustes › Aprobaciones y seguridad › Reglas de aprobación de nodos`.
- Si HighFive está activado, puede que haya respondido por ti. Mira en Decided del Inbox si quien decidió es `HighFive`.
- Lo que se pasaron las sesiones entre ellas no está en For you, sino en el chip Agents.

## La terminal no se abre

- Si Terminals dice que no se puede usar, el hub no tiene proceso guardián (`quilt-term`). Actualiza el hub.
- Si, después de actualizar la app, dice que la versión nueva no es compatible con el proceso guardián antiguo, acaba el trabajo de las terminales abiertas y reinicia el ordenador. Al reiniciar terminan las terminales abiertas y el proceso guardián antiguo, y las que abras después quedan a cargo del nuevo.
- En otros dispositivos, solo se abren si en la máquina del hub activas machine terminals para ese dispositivo.
- Si reinicias la máquina, las terminales desaparecen.

## El Mac no deja abrir la app

La app para Mac está notarizada por Apple, así que esto suele indicar que el archivo no vino de la página de versiones. Descarga de nuevo Quilt.dmg desde la [última versión](https://github.com/team-tatters/quilt/releases/latest). Si macOS aún lo bloquea, haz Control-clic sobre ella en el Finder y elige Abrir, o pulsa «Abrir igualmente» en Ajustes del Sistema › Privacidad y seguridad.

## Algo va mal después de actualizar

`hub rollback` revierte al binario de la copia de seguridad más reciente. Para revertir también los ajustes, usa `hub rollback --files` ([Instalar, actualizar y revertir](install.md)).

## Preguntas frecuentes

**¿Quilt envía mi código o mis conversaciones a algún sitio?** No. El hub se ejecuta en tu máquina y los agentes funcionan con tu suscripción. Entre los dispositivos y el hub, todo viaja por una red privada como Tailscale y con TLS. El texto de las notificaciones push solo dice qué pasa y quién.

**¿Necesito una clave de API?** No. Los agentes funcionan con la sesión iniciada por el usuario de esa máquina.

**¿Puedo tener varios hubs en una máquina?** Sí. Se añaden en `Ajustes › Dispositivos y otros hubs › Hubs que abre esta app`. Cada hub tiene sus propios ajustes, nodos y reglas de aprobación.

**¿Puedo activar más de un agente predeterminado?** Se elige un solo agente predeterminado. Los demás agentes los conectas como agentes de terminal con Conectar agentes o los ejecutas en nodos.

**¿Puedo usar solo el móvil, sin hub?** El móvil es una pantalla para ver un hub, así que necesitas al menos una máquina donde se ejecute un hub.
