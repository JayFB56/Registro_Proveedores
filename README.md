
# Sistema de proveedores
# CRUD Nodejs y Mysql

Pagina web la cual es capaz del control de proveedores, manejo de productos, empleados y transporte de una empŕesa con las funciones CRUD en todo momento, creada con nodeJS y esta conectada a la base de datos E-R.

<h5> Tecnologias y librearias que se utilizo:</h5>

[Expressjs](https://expressjs.com/es/ "Expressjs")
[Nodejs](https://nodejs.org/es/ "Node js")
[Bootstrap](https://getbootstrap.com/ "Bootstrap")
[Mysql](https://www.mysql.com/ "Mysql")
[Morgan](https://www.npmjs.com/package/morgan "Morgan")
## Compatibilidad con MySQL moderno (MySQL 8+)

Este proyecto se actualizó para funcionar con versiones modernas de MySQL (por ejemplo MySQL 8) usando el cliente `mysql2`. Además, el servidor ahora intentará inicializar la base de datos automáticamente al iniciar (ejecuta los scripts dentro de `database/db.sql`) si no existe.

Cómo iniciar:
```
npm install
npm run dev
```

Si prefieres no inicializar automáticamente la base de datos, abre `src/init-db.js` y ajusta o elimina la llamada a la función de inicialización en `src/app.js`.

Credenciales por defecto (si no hay usuarios):

- idUsuario: 1
- Contraseña: admin123

Nota sobre nombres de usuario
- Los `idUsuario` deben ser alfanuméricos (letras y/o números, sin espacios), hasta 50 caracteres.
	El registro fallará si el usuario ya existe o si el nombre de usuario no cumple la validación.

Nota: Estas credenciales se crean automáticamente al iniciar la app si no se detecta ningún usuario en la tabla `tb_Usuarios`. Puedes cambiarlas después desde la UI de registro o desde el script SQL.


<h2>Imagenes del proyecto</h2>
<img width="1334" height="626" alt="image" src="https://github.com/user-attachments/assets/13641138-8e94-4a9c-880d-a6b0f075d78e" />
<img width="1343" height="629" alt="image" src="https://github.com/user-attachments/assets/ed185378-678f-4c9b-8440-8bcb639e9cde" />
<img width="1329" height="630" alt="image" src="https://github.com/user-attachments/assets/f8815db9-7f16-46b2-a55c-4dbd65dea8c8" />
<img width="1363" height="617" alt="image" src="https://github.com/user-attachments/assets/d25596ad-57c0-471d-88b7-30f263e3a6e5" />
<img width="1364" height="424" alt="image" src="https://github.com/user-attachments/assets/ae8f8362-7b7b-4c35-909c-b06e6476622a" />
<img width="1345" height="544" alt="image" src="https://github.com/user-attachments/assets/e3a76dfc-ebb0-408e-b775-0578d0491ead" />
<img width="1226" height="539" alt="image" src="https://github.com/user-attachments/assets/ebea50c9-53c1-4dd8-99f7-77bd87ccfafb" />
<img width="1339" height="599" alt="image" src="https://github.com/user-attachments/assets/0e4d7809-bea1-4c77-8514-51bb086e9be3" />
<img width="1347" height="602" alt="image" src="https://github.com/user-attachments/assets/e5e8475e-8ecf-45dc-ba2a-c284bcb19efd" />
<img width="1358" height="573" alt="image" src="https://github.com/user-attachments/assets/427c9a4e-8452-417b-ab58-6e96f0679267" />
<img width="1361" height="544" alt="image" src="https://github.com/user-attachments/assets/34a1aa5d-a7bf-425e-ab8f-c9ee3cf6b4ad" />
<img width="1334" height="679" alt="image" src="https://github.com/user-attachments/assets/d4112e03-e241-41a3-a363-8b8d21e0d343" />
<img width="1317" height="430" alt="image" src="https://github.com/user-attachments/assets/3113e02e-c454-42d8-858e-7fe846cbe637" />






