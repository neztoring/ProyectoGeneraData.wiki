|#|Funcionalidad|ID Escenario|Escenario de Prueba|Estrategia*|Herramienta|Responsable|
|-|-------------|------------|-------------------|-----------------|-------------------------|------------------|
1|Login|LOGIN01|Ingresar Email y password de usuario registrado-> Ir a Sign in-> Validar que en la página cargada sea el Dashboard ->ir a Sign out-> Validar que exista el botón "Sign in"|Aleatorio|Faker|Nestor
2|Login|LOGIN02|Ingresar Email  y /lo password incorrecto de usuario registrado-> Ir a Sign in->Validar que se muestre el mesaje "Your password is incorrect"|Aleatorio/A priori/pseudo|Faker/Mockaroo/Mockaroo|Nestor
3|Login|LOGIN03|Ingresar Email  y  password de usuario no  registrado-> Ir a Sign in->Validar que se muestre el mesaje "There is no user with that email address"|Aleatorio/A priori/pseudo|Faker/Mockaroo/Mockaroo|Nestor
4|Login|LOGIN04|Ingresar Email y/o Password vacio-> Ir a Sign in->Validar que se muestre el mesaje "Please fill out the form to sign in"|Aleatorio/A priori/pseudo|Faker/Mockaroo/Mockaroo|Nestor
5|Login|LOGIN05|Ingresar Email y/o Password  con formato inválido-> Ir a Sign in->Validar que se muestre el mesaje "Please fill out the form to sign in"|Aleatorio/A priori/pseudo|Faker/Mockaroo/Mockaroo|Nestor
6|Login|LOGIN06|No ingresar Email ->Ir a forgot?-> Ir a Sign in->Validar que se muestre el mesaje "We need your email address to reset your password!"|Aleatorio/A priori/pseudo|Faker/Mockaroo/Mockaroo|Nestor
7|Login|LOGIN07|Ingresar Email usuario registrado->Ir a forgot?-> Ir a Sign in->Validar que se muestre el mesaje "Failed to send email. Reason: Sending failed"|Aleatorio/A priori/pseudo|Faker/Mockaroo/Mockaroo|Nestor
8|Login|LOGIN08|Ingresar Email usuario no registrado->Ir a forgot?-> Ir a Sign in->Validar que se muestre el mesaje "User not found. "|Aleatorio/A priori/pseudo|Faker/Mockaroo/Mockaroo|Nestor
9|Tags|TAG01|Autenticarse->Ir a Tags->Ir a New Tag->Agregar datos en la sección "Basic Settings"->ir a Save->ir a Tags -> dar clic en el elemento de la lista que contenga el nombre del tag creado->ir a Sign out-> Validar que exista el botón "Sign in"|Aleatorio/A priori/pseudo|Faker/Mockaroo/Mockaroo|Nestor
10|Tags|TAG02|Autenticarse->Ir a Tags->Ir a New Tag->Agregar datos en la sección "Basic Settings"->ir a Save->ir a Tags ->Ir a lista de tags y dar clic en el nombre del tag creado->ingresar datos en al sección Meta Data ->ir a Save ->ir a Sign out-> Validar que exista el botón "Sign in"|Aleatorio/A priori/pseudo|Faker/Mockaroo/Mockaroo|Nestor
11|Tags|TAG03|Autenticarse->Ir a Tags->Ir a New Tag->Agregar datos en la sección "Basic Settings"->ir a Save->ir a Tags ->Ir a lista de tags y dar clic en el nombre del tag creado->ir a Delete Tag->en Confirmar ir a Delete ->Validar que el nombre del tag no exista en la lista->ir a Sign out-> Validar que exista el botón "Sign in"|Aleatorio/A priori/pseudo|Faker/Mockaroo/Mockaroo|Nestor
12|Tags|TAG04|Autenticarse->Ir a Tags->Ir a New Tag->Agregar datos en la sección "Basic Settings" excepto Name->ir a Save-> Validar que se muestre el mensaje "You must specify a name for the tag"|Aleatorio/A priori/pseudo|Faker/Mockaroo/Mockaroo|Nestor
13|Tags|TAG05|Autenticarse->Ir a Tags->Ir a New Tag->Agregar datos en la sección "Basic Settings", el campo Name debe tener una longitid superior a 191->ir a Save-> Validar que se muestre el mensaje "Tag names cannot be longer than 191 characters.g" |Aleatorio/A priori/pseudo|Faker/Mockaroo/Mockaroo|Nestor
14|Tags|TAG06|Autenticarse->Ir a Tags->Ir a New Tag->Agregar datos en la sección "Basic Settings", en el campo Color se deben ingresar letras->ir a Save-> Validar que se muestre el mensaje "The colour should be in valid hex format" ->ir a Sign out-> Validar que exista el botón "Sign in"|Aleatorio/A priori/pseudo|Faker/Mockaroo/Mockaroo|Nestor
15|Tags|TAG07|Autenticarse->Ir a Tags->Ir a New Tag->Agregar datos en la sección "Basic Settings"->ir a Save->ir a Tags -> Validar que la lista contenga el nombre del tag creado-> ir a New Post->Agregar titulo del post->ir a Settings->en la lista de Tags seleccionar el tag creado->ir a Preview->ir a Posts->ir a Sign out-> Validar que exista el botón "Sign in"|Aleatorio/A priori/pseudo|Faker/Mockaroo/Mockaroo|Nestor
16|Members|ME01|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de members->Seleccionar la opcion para crear nuevo miembro->Llenar con un nombre->Seleccionar guardar->Validar que aparezca el anuncio de Retry |Aleatorio|Faker|Arturo
17|Members|ME02|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de members->Seleccionar la opcion para crear nuevo miembro->Llenar con un email->Seleccionar guardar->Validar que aparezca el anuncio de Saved|Aleatorio|Faker|Arturo
18|Members|ME03|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de members->Seleccionar la opcion para crear nuevo miembro->Llenar con un email repetido->Seleccionar guardar->Validar que aparezca el anuncio de Retry|Aleatorio|Faker|Arturo
19|Members|ME04|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de members->Seleccionar la opcion para crear nuevo miembro->Llenar con un nombre y email->Seleccionar guardar->Validar que aparezca el anuncio de Saved|Aleatorio|Faker|Arturo
20|Members|ME05|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de members->Seleccionar un miembro existente para editar->Llenar con un nombre->Seleccionar guardar->Validar que aparezca el anuncio de Retry|Aleatorio|Faker|Arturo
21|Members|ME06|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de members->Seleccionar un miembro existente para editar->Llenar con un email->Seleccionar guardar->Validar que aparezca el anuncio de Saved|Aleatorio|Faker|Arturo
22|Members|ME07|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de members->Seleccionar un miembro existente para editar->Llenar con un email repetido->Seleccionar guardar->Validar que aparezca el anuncio de Retry|Aleatorio|Faker|Arturo
23|Members|ME08|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de members->Seleccionar un miembro existente para editar->Llenar con un nombre y email->Seleccionar guardar->Validar que aparezca el anuncio de Saved|Aleatorio|Faker|Arturo
24|Members|ME09|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de members->Seleccionar un miembro existente para editar->Llenar con una nota->Seleccionar guardar->Validar que aparezca el anuncio de Saved|Aleatorio|Faker|Arturo
25|Members|ME10|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de members->Usar el buscador para localizar un usuario->Llenar con un email->Validar que aparezca el usuario buscado|Aleatorio|Faker|Arturo
26|Integration|IN01|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de integraciones->Seleccionar el boton de crear una nueva integracion->Llenar con un nombre->Validar que aparezca el mensaje de creado|Aleatorio/A priori|Faker/Mockaroo|Arturo
27|Profile|PR01|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de profile->Llenar con un nombre->Validar que aparezca el mensaje de Saved|Aleatorio/Pseudo|Faker/Mockaroo|Arturo
28|Profile|PR02|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de profile->Llenar con un slug->Validar que aparezca el mensaje de Saved|Aleatorio/Pseudo|Faker/Mockaroo|Arturo
29|Profile|PR03|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de profile->Llenar con una location->Validar que aparezca el mensaje de Saved|Aleatorio/Pseudo|Faker/Mockaroo|Arturo
30|Profile|PR04|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de profile->Llenar con un website->Validar que aparezca el mensaje de Saved|Aleatorio/Pseudo|Faker/Mockaroo|Arturo
31|Profile|PR05|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de profile->Llenar con una cuenta de facebook->Validar que aparezca el mensaje de Saved|Aleatorio/Pseudo|Faker/Mockaroo|Arturo
32|Profile|PR06|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de profile->Llenar con una cuenta de twitter->Validar que aparezca el mensaje de Saved|Aleatorio/Pseudo|Faker/Mockaroo|Arturo
33|Profile|PR07|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de profile->Llenar con una biografia->Validar que aparezca el mensaje de Saved|Aleatorio/Pseudo|Faker/Mockaroo|Arturo
34|Profile|PR08|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de profile->Llenar con un todos los datos->Validar que aparezca el mensaje de Saved|Aleatorio/Pseudo|Faker/Mockaroo|Arturo
35|Profile|PR09|Ir a Sign in->Ingresar Email y password de usuario registrado->Ir a la pagina de profile->Llenar con un nombre el campo de email->Validar que aparezca el mensaje de Retry|Aleatorio/Pseudo|Faker/Mockaroo|Arturo


*Por cada estategia indicada en la columna **Estrategia**, en el código se escribe un test diferente para el escenario de prueba.




|Funcionalidad|Total Escenarios de prueba|
|-------------|--------------------------|
|LOGIN|22|
|TAGS|21|
|Members|10|
|Integration|1|
|Profile|18|
|**TOTAL**|72|
