### Requisitos previos
**Primero, instalamos las herramientas necesarias:**
```bash
sudo apt-get install gnupg curl
```

Esto nos permite manejar llaves de seguridad (gnupg) y descargar archivos desde internet (curl).
***
**Agregar la clave GPG oficial de MongoDB**
```bash
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
```

Esta clave sirve para verificar que lo que descargamos realmente viene de MongoDB y no de alguien malicioso.
***
**Agregar el repositorio oficial de MongoDB**
_Le decimos al sistema dónde buscar MongoDB:_
```bash
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | \
sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```
***
**Actualizamos la lista de paquetes**
```bash
sudo apt-get update
```

Esto refresca la información de qué programas están disponibles.
***
**Instalamos MongoDB**
_¡Ya casi! Ahora sí lo instalamos completo:_
```bash
sudo apt-get install -y mongodb-org
```
***
**Verificamos que el sistema esté activo**
_Chequeamos que el sistema esté encendido correctamente:_
```bash
ps --no-headers -o comm 1
```
_Esto debe devolver:_


***
**Iniciamos el servicio de MongoDB**
_Ahora arrancamos MongoDB:_
```bash
sudo systemctl start mongod
```
_Y para asegurarnos que está corriendo bien:_
```bash
sudo systemctl status mongod
```

