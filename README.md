# practica-25
# Conexión Segura TCP y Tráfico WWW 🌐

## Objetivo
Observar cómo se establece una conexión segura antes de transferir datos (protocolo TCP) y simular el tráfico de la World Wide Web.

## ¿Qué hace este proyecto?
Este proyecto simula un servidor web básico y un cliente (navegador) usando sockets en Python. Antes de enviar cualquier dato, ambos establecen una conexión TCP mediante el 3-Way Handshake, y después intercambian tráfico HTTP.

## El 3-Way Handshake (Estrechamiento de manos)
Es el proceso que usa TCP para asegurar que ambos están listos antes de enviar datos:

1.  **SYN:** El cliente le dice al servidor: "¿Quieres conectarte conmigo?"
2.  **SYN-ACK:** El servidor responde: "Sí, ¿y tú estás listo?"
3.  **ACK:** El cliente confirma: "Listo, empecemos."

En Python esto ocurre automáticamente cuando el cliente ejecuta `connect()`. Si no hay error, la conexión ya está sincronizada.

## Tráfico WWW
Una vez establecida la conexión, el cliente envía una petición `GET / HTTP/1.1`, como lo hace tu navegador. El servidor responde con un `HTTP/1.1 200 OK` y el contenido HTML de la página.

## Archivos
- `servidor.py`: Espera la conexión, recibe la petición y envía la página web.
- `cliente.py`: Inicia el Handshake y pide la página web.

## Cómo ejecutarlo
1. Abrir dos terminales.
2. En la primera: `python servidor.py`
3. En la segunda: `python cliente.py`

## Tecnologías
- Python 3
- Librería estándar `socket`
- Protocolo TCP / HTTP
