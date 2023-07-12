***
# Logueo de usuario

La primera interfaz que se encontrará al intentar acceder al aplicativo web es: 

![image](https://github.com/Juferoga/patrones/assets/136873001/3b5f406e-6564-472d-a93e-d31134a03d4e)

Allí deberá ingresar su usuario y contraseña, y pulsar en el botón "Iniciar sesión".

Si existe algún error en los campos el aplicativo le notificará esto y no podrá loguearse.

> El aviso es visible por un par de segundos en la esquina superior derecha de la pantalla

![image](https://github.com/Juferoga/patrones/assets/136873001/1aa46b4d-aae4-4031-914c-820a5801adf6)

***
# Vista general del aplicativo

Una vez iniciada la sesión el usuario se encontrará con la siguiente interfaz: 

![image](https://github.com/Juferoga/patrones/assets/136873001/9305c563-179f-4b89-9bc5-0f9b7d7ee816)

Antes de explicar cómo acceder a las diferentes funcionalidades del aplicativo es importante destacar dos elementos que están presentes en todas y cada una de las interfases disponibles. estos son: 

## 1. Menú del perfil

> Ubicado en la parte superior derecha de la pantalla

![image](https://github.com/Juferoga/patrones/assets/136873001/6c33eae5-ebed-4ca8-bbe8-017b23e8a71a)

Este pequeño menú le permite al usuario acceder a la información de su perfil, acceder a las configuraciones avanzadas del sistema (si cuenta con permisos para ello) y salir del aplicativo.

## 2. Desplegable de selección de multiplex

> Ubicado en la parte inferior derecha de la pantalla

![image](https://github.com/Juferoga/patrones/assets/136873001/ca2e915e-8c67-48ab-9deb-d6c3176bb8bb)

Permite al usuario elegir en que Multiplex del cine desea realizar sus operaciones (Compra de boletería y snacks, gestión de inventario y usuarios, etc).

***
# Menú

> Ubicado en la parte izquierda de la pantalla

![image](https://github.com/Juferoga/patrones/assets/136873001/225aaed2-6f08-452b-bd1a-7b558942562e)

Interfaz en la que el usuario tiene la capacidad de navegar por el aplicativo y acceder a las diferentes funcionalidades del mismo, mismas que se explicaran a continuación.

***
## Perfil

![image](https://github.com/Juferoga/patrones/assets/136873001/619e402d-95a4-45ad-89d3-b769d41f7b50)

En esta interfaz el usuario puede ver la información básica de su cuenta: nombre, apellido, fecha de nacimiento, genero, teléfono, dirección, email y representante. Además, de contar con las siguientes funcionalidades: 

### 1. Eliminar cuenta 

Permite al usuario eliminar su cuenta del sistema.

### 2. Editar

Permite al usuario modificar su información personal: teléfono, Dirección, Email.

***
## Gestión de usuarios

![image](https://github.com/Juferoga/patrones/assets/136873001/5792cd56-f0b2-4564-af55-579b00121f55)

En esta interfaz el usuario (si cuenta con permisos para ello) puede visualizar en su plenitud los registros de la base de datos tanto de empleados como clientes. Además, de contar con las siguientes funcionalidades: 

### 1. Nuevo

Permite crear nuevos registros (empleados o clientes), para esto se debe de diligenciar el siguiente formulario: 

![image](https://github.com/Juferoga/patrones/assets/136873001/80b0a9e8-83cd-457e-9913-55fa3d3140dd)

Una vez llenados los campos debe dar clic en el botón “Guardar”.

### 2. Editar

Permite modificar la información personal del empleado o cliente seleccionado. Comparte la misma interfaz de la creación de registros.

### 3. Eliminar

Permite eliminar el registro seleccionado.

![image](https://github.com/Juferoga/patrones/assets/136873001/6d40762f-b3d9-4fb4-a7a7-ee35dcfe0419)

Tras oprimir el botón se despliega una pequeña interfaz de confirmación para evitar borrados accidentales.

***
## Mi inventario

![image](https://github.com/Juferoga/patrones/assets/136873001/d970ae99-d22b-4d4e-a6d6-b72854275440)

En esta interfaz el usuario (si cuenta con permisos para ello) puede visualizar en su plenitud los registros de la base de datos tanto de snacks como tickets. Además, de contar con las siguientes funcionalidades: 

### 1. Nuevo

Permite crear nuevos registros (snacks o tickets), para esto se debe de diligenciar los siguientes formularios: 

Para snacks:

![image](https://github.com/Juferoga/patrones/assets/136873001/05ada53a-6433-4a01-b9a5-829fd237db53)

Para tickets:

![image](https://github.com/Juferoga/patrones/assets/136873001/3536657a-1ac2-440e-ae09-9e447e71ef75)

Una vez llenados los campos debe dar clic en el botón “Save”.

### 2. Editar

Permite modificar la información de los snacks o tickets seleccionados. Comparte la misma interfaz de la creación de registros.

### 3. Eliminar

Permite eliminar el registro seleccionado.

![image](https://github.com/Juferoga/patrones/assets/136873001/b3e63ca9-ce43-49ad-9184-5c8ce7a96a23)

Tras oprimir el botón se despliega una pequeña interfaz de confirmación para evitar borrados accidentales.

***
## Mis compras

### Nueva compra

#### 1. Películas

Seleccionamos películas.

![imagen](https://github.com/Juferoga/patrones/assets/42847785/d3d8be74-0cdd-4b36-a3f9-6fd53222167b)

#### 2. Funciones

![imagen](https://github.com/Juferoga/patrones/assets/42847785/33e5c4c3-bb0f-4eea-973c-eaa0f9f216f4)

Seleccionamos la función.

#### 4. Salas

![imagen](https://github.com/Juferoga/patrones/assets/42847785/36a60a4e-b225-4bae-bea6-eaca5786586f)

Seleccionamos la sala.

#### 5. Asientos

![imagen](https://github.com/Juferoga/patrones/assets/42847785/6539e0a7-3d59-4124-85f3-c0a669a49771)

Seleccionamos el(los) asiento(s).

#### 6. Snacks

![imagen](https://github.com/Juferoga/patrones/assets/42847785/a9695954-4b0b-4d9f-8bb4-57e90efcc81d)

Seleccionamos el(los) snack(s).

#### 7. Pago

![imagen](https://github.com/Juferoga/patrones/assets/42847785/b5f0fadf-c1ce-4833-b186-79d9cb14d9fe)

Pagamos.

#### 8. Confirmación

![imagen](https://github.com/Juferoga/patrones/assets/42847785/97382638-bca2-4581-b42e-8b049f1a400a)

Confirmamos.

### Histórico

![image](https://github.com/Juferoga/patrones/assets/136873001/20dd69b7-b48f-4297-8f59-88519f14584f)

Permite ver el registro de todas las compras hechas en el sistema. Además, de contar con una funcionalidad extra: 

#### 1. Detalles de compra

![image](https://github.com/Juferoga/patrones/assets/136873001/04e1ff0a-7920-4e05-a4bb-db850d528661)

Devela todos los datos guardados de la compra seleccionada.

***
## Estadísticas

Permite a los usuarios (si cuenta con permisos para ello) visualizar 4 tipos diferentes de estadísticas: 

> Nota aclaratoria: las estadísticas mostradas dependen del multiplex escogido por el usuario en el Desplegable de selección de multiplex.

### Generales

![image](https://github.com/Juferoga/patrones/assets/136873001/a68913a9-6d3c-4c12-95c3-e9b96f6f816e)

Permite visualizar la siguiente información: 
* Ingreso total de las compras (snacks y tickets) generados en el multiplex.
* Valoración promedio de las películas emitidas en el multiplex.
* Coste promedio de los artículos (snacks y tickets) ofrecidos en el multiplex.
* Total de asientos reservados en las diferentes salas del multiplex.
* Duración promedio de las películas emitidas en las salas del multiplex.

### Producto Cantidad

> Nota aclaratoria: En el eje X (horizontal) del grafico podemos ver el id de cada uno de los productos disponibles en el multiplex.

![image](https://github.com/Juferoga/patrones/assets/136873001/03954dc1-dc88-419a-b0e8-6b03ad1c416d)

Permite visualizar mediante un gráfico de barras la cantidad vendida de cada uno de los productos vendidos en el multiplex.

### Función por película

> Nota aclaratoria: En el eje X (horizontal) del grafico podemos ver el id de cada una de las películas emitidas en las diferentes salas disponibles en el multiplex.

![image](https://github.com/Juferoga/patrones/assets/136873001/4023014d-c73b-4c9d-9195-416e0930148e)

Permite visualizar mediante un gráfico de barras la cantidad de funciones con las que conto cada película en las diferentes salas disponibles en el multiplex.

### Compras por cliente

> Nota aclaratoria: En el eje X (horizontal) del grafico podemos ver el id de cada uno de los usuarios registrados en el sistema.

![image](https://github.com/Juferoga/patrones/assets/136873001/11386dc3-583a-487e-9597-de7a264381a5)

Permite visualizar mediante un gráfico de barras la cantidad de compras realizadas por cada uno de los clientes en el multiplex.

***
## Configuraciones avanzadas 

> Apartado solo disponible para los administradores de administradores, ya que se puede manipular en su plenitud todo el aplicativo. Accedemos a estas tras pulsar el botón: 

![image](https://github.com/Juferoga/patrones/assets/136873001/ba5f5333-bed4-4754-a6dd-62c935a3d842)

Tras pulsar el botón se nos redireccionara a la siguiente interfaz: 

![back](https://github.com/Juferoga/patrones/assets/136873001/8dec2142-6caa-4b9d-9a06-7eb771638dea)

En la que debemos pulsar el botón "Ir al admin", el cual nos redireccionara a: 

![image](https://github.com/Juferoga/patrones/assets/136873001/e93cfe68-d2e3-4010-8970-289530be90fd)

En esta el usuario tendrá que ingresar su usuario y contraseña, y pulsar en el botón "Log in".

Si algo falla se muestra lo siguiente: 
 
![image](https://github.com/Juferoga/patrones/assets/136873001/c5f95344-8226-4505-beca-9fe4c235f1b1)

Si el ingreso es exitoso se redireccionará a: 

![image](https://github.com/Juferoga/patrones/assets/136873001/c989a2f8-d0cd-49aa-8082-c6790b629fd4)

Este es el panel de administrador de Django en el que se pueden realizar tareas como agregar, editar y eliminar registros de la base de datos. También se pueden crear usuarios y grupos de usuarios, y asignar permisos a los mismos.




 