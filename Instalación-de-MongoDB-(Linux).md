Si estás usando Ubuntu 24.04 LTS (Noble), esta es la forma oficial, segura y sencilla para instalar MongoDB 8.0. Te voy a explicar cada paso para que no sea solo copiar y pegar, sino que entiendas qué hace cada cosa.

## 1. Requisitos previos: instala las herramientas necesarias<br>
_Primero tenemos que instalar un par de programas que nos van a ayudar en la instalación:_
```bash
sudo apt-get install gnupg curl
```
![Captura desde 2025-05-26 21-25-11](https://github.com/user-attachments/assets/6a6a0f4a-7469-499d-9566-0835a76d9ba6)
_* `gnupg` nos ayuda a manejar las llaves de seguridad (esas que garantizan que el software que descargamos es legit)._
_* `curl` es para bajar archivos desde internet directamente en la terminal._

***

## 2. Agregar la clave GPG oficial de MongoDB<br>
_Esto es súper importante porque garantiza que lo que vamos a descargar viene directo de MongoDB y no de alguien que quiera hacer trampa._
```bash
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
```
![Captura desde 2025-05-26 21-26-19](https://github.com/user-attachments/assets/fcc202ab-7b25-4fdb-941c-d90e48b50a28)
_Lo que hace aquí es bajar la clave y ponerla en un lugar seguro para que el sistema la use y valide el paquete que después instalaremos._

***

## 3. Agregar el repositorio oficial de MongoDB<br>
_Le decimos al sistema dónde buscar MongoDB:_
```bash
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | \
sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```
![Captura desde 2025-05-26 21-26-40](https://github.com/user-attachments/assets/a03b722d-7d8d-44e5-9c77-22a7c99749d4)
_Con esto, nuestro Ubuntu sabe dónde buscar la versión oficial de MongoDB para Ubuntu 24.04 (noble)._

***

## 4. Actualizamos la lista de paquetes
```bash
sudo apt-get update
```
![Captura desde 2025-05-26 21-29-09](https://github.com/user-attachments/assets/553c913d-e5fa-4a2a-badb-f5b81e916c69)
_Esto es como refrescar la lista para que el sistema sepa qué software nuevo está listo para instalar._

***

## 5. Instalamos MongoDB
```bash
sudo apt-get install -y mongodb-org
```
![Captura desde 2025-05-26 21-29-33](https://github.com/user-attachments/assets/326c9e87-7575-4bfc-9c50-b66814e620f5)
_Ahora sí, lo instalamos completo_

***

## 6. Verificamos que el sistema esté activo<br>
_Antes de arrancar MongoDB, chequeamos que el proceso del sistema principal esté activo (esto es más para estar seguros de que todo va bien con el sistema operativo)._
```bash
ps --no-headers -o comm 1
```
_Esto debe devolver:_
![Captura desde 2025-05-26 21-30-09](https://github.com/user-attachments/assets/9d188c6a-69f7-46a3-a3ba-79eeff8cc54d)

***

## 7. Iniciamos el servicio de MongoDB<br>
_Ahora sí, arrancamos el servicio para que MongoDB empiece a funcionar en segundo plano._
```bash
sudo systemctl start mongod
```
![Captura desde 2025-05-26 21-30-45](https://github.com/user-attachments/assets/fe074408-de2c-4e0f-9605-2ac48953d2b4)

***

## 8. Confirmamos que MongoDB esté corriendo bien<br>
_Para asegurarnos de que MongoDB está activo y sin problemas, revisamos su estado:_
```bash
sudo systemctl status mongod
```
![Captura desde 2025-05-26 21-30-54](https://github.com/user-attachments/assets/d7977520-dadb-413d-87e6-14f5938b1719)
_Deberías ver algo así, con la palabra active (running) en verde ✅, lo que quiere decir que Mongo está funcionando perfecto._