![image](https://github.com/user-attachments/assets/354ec627-4fa5-4fb4-9ed9-ac70e241fc84)
### Requisitos previos
Primero, instalamos las herramientas necesarias:
```bash
sudo apt-get install gnupg curl
```
![image](https://github.com/user-attachments/assets/843adc24-bb57-4390-b446-4af8c981080c)
Esto nos permite manejar llaves de seguridad (gnupg) y descargar archivos desde internet (curl).

Agregar la clave GPG oficial de MongoDB
```bash
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
```
![image](https://github.com/user-attachments/assets/88a9f51f-5702-4dd9-bb0d-836a21eeda89)
Esta clave sirve para verificar que lo que descargamos realmente viene de MongoDB y no de alguien malicioso.

Agregar el repositorio oficial de MongoDB
Le decimos al sistema dónde buscar MongoDB:
```bash
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | \
sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```

Actualizamos la lista de paquetes
```bash
sudo apt-get update
```

Esto refresca la información de qué programas están disponibles.
![image](https://github.com/user-attachments/assets/0af0b18d-6a9b-4266-884e-ca48d40e8047)
![image](https://github.com/user-attachments/assets/e738cf97-7f16-48bb-b7b6-41496f58135c)
![image](https://github.com/user-attachments/assets/2390f672-bafc-40ec-a52c-9a18f3b7d5a2)
![image](https://github.com/user-attachments/assets/e61199f0-4b85-4f43-b4ec-3fd65a1a7a01)
![image](https://github.com/user-attachments/assets/73fe5b34-7591-4ac8-9651-29c90e4a56b0)
![image](https://github.com/user-attachments/assets/94aaa028-c498-4056-8a5e-c5d7ee8a3ad7)
