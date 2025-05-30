
## Creación de Base de Datos y Colección en MongoDB usando Mongo Shell

A continuación se describe cómo crear una base de datos y una colección en MongoDB utilizando la terminal con `mongosh`.

---

### 1. Iniciar el servicio de MongoDB

Primero, es necesario asegurarse de que el servicio de MongoDB esté activo. Para ello, se ejecuta el siguiente comando en la terminal:

```bash
sudo systemctl start mongod
```

Este comando inicia el demonio de MongoDB (`mongod`), que es el servicio que gestiona la base de datos.

![image](https://github.com/user-attachments/assets/8ef3f702-8564-46e5-939c-c6db11624ee3)

---

### 2. Iniciar la consola interactiva de MongoDB

Una vez iniciado el servicio, se abre la consola de MongoDB ejecutando:

```bash
mongosh
```

Esto inicia una consola interactiva donde podemos ejecutar comandos directamente sobre el servidor de MongoDB.

![image](https://github.com/user-attachments/assets/35197988-6885-4059-a353-a0ce31997bca)

---

### 3. Crear o cambiar a la base de datos

MongoDB crea la base de datos de forma implícita cuando se insertan datos por primera vez. Sin embargo, podemos cambiar de contexto usando:

```javascript
use baseDatos2022_2023
```

Esto cambia el contexto a una base de datos llamada `baseDatos2022_2023`. Si aún no existe, se creará cuando insertes el primer documento o crees una colección.

![image](https://github.com/user-attachments/assets/d8fa7b18-eb40-4442-97db-d6fadc3799d7)

---

### 4. Crear una colección

Una colección es equivalente a una tabla en bases de datos relacionales. Para crearla, se ejecuta:

```javascript
db.createCollection("datosExcel")
```

Esto crea una colección vacía llamada `datosExcel` dentro de la base de datos actual.

![image](https://github.com/user-attachments/assets/98a58bcb-2122-4d8a-bb50-031e61dbcddf)

---

### 5. Verificar que la colección fue creada

Para listar las colecciones disponibles en la base de datos actual, se utiliza:

```javascript
show collections
```

Este comando debe mostrar `datosExcel` en la lista, confirmando que la colección fue creada exitosamente.

![image](https://github.com/user-attachments/assets/4f504e32-3c50-49aa-91cc-5f39c2e506a6)

---

> Con estos pasos ya tienes lista tu base de datos `baseDatos2022_2023` y la colección `datosExcel` para empezar a insertar datos.