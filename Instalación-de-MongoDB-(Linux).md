1. Actualizar los paquetes del sistema
`sudo apt update`
![image](https://github.com/user-attachments/assets/fb072cfa-02da-48b6-99e7-43a35b82d3a3)
2. Importar la clave pública de MongoDB 6.0
`curl -fsSL https://pgp.mongodb.com/server-6.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-6.0.gpg --dearmor`
![image](https://github.com/user-attachments/assets/0cacc812-d16a-4c5a-83ec-daefa5ce030f)
3. Agregar el repositorio oficial de MongoDB a tu sistema
`echo "deb [signed-by=/usr/share/keyrings/mongodb-server-6.0.gpg] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list`
![image](https://github.com/user-attachments/assets/7f9b9d9e-722c-4c37-b544-f2cc5ce9ad3f)
4. Actualizar nuevamente los paquetes para incluir el nuevo repositorio
`sudo apt update`
![image](https://github.com/user-attachments/assets/35dde8d2-041b-49a6-8de9-754991358b76)
5. Instalar MongoDB
sudo apt install -y mongodb-org
6. Iniciar el servicio de MongoDB
sudo systemctl start mongod
7. Habilitar MongoDB para que inicie con el sistema
sudo systemctl enable mongod
8. Verificar que MongoDB esté corriendo
sudo systemctl status mongod