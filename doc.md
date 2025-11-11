#Documentacion para la practica de laravel BD 2


#1. Crear bd venta coches

<img width="220" height="35" alt="image" src="https://github.com/user-attachments/assets/985c81f9-0004-40d8-a8d1-374e43f33388" />

La he creado con phpmyadmin y como dice la practica dejarla vacia

#2. Crear proyecto de laravel

<img width="265" height="513" alt="image" src="https://github.com/user-attachments/assets/0ea6046c-396a-45c5-8e46-816811121b25" />


composer create-project
laravel/laravel coches

#3. Configurar el .env

<img width="245" height="136" alt="image" src="https://github.com/user-attachments/assets/8e837a81-bf6e-4597-909b-75a3861425bb" />

En este archivo lo que se configura es la conexion a la base de datos, entonces hay que poner todos los datos de labd, yo he puesto los datos de la mia

<img width="1055" height="96" alt="image" src="https://github.com/user-attachments/assets/e283f325-9628-442f-bd45-4e6963d1fdca" />

y hacemos creacion de migracion para crear los datos de la db para ahora modificarla

<img width="781" height="542" alt="image" src="https://github.com/user-attachments/assets/f23f2d04-ae25-4119-8fed-e4633cd4442e" />

Y una vez puesta las tablas configuradas tienes que hacer la migracion para que se suba todo a tu base de datos.

<img width="1083" height="428" alt="image" src="https://github.com/user-attachments/assets/f301338b-9176-4cd5-837b-82000839e696" />

Y aqui ya estan creadas las tablas de la bd

#4. Crearemos un seeder

##4.1 Creamos el seeder con php artisan make:seeder CocheSeeder
<img width="868" height="81" alt="image" src="https://github.com/user-attachments/assets/0d032d38-60fd-4785-8bf1-736c1fb16a97" />

##4.2 Configuramos el seeder con un insert

<img width="371" height="535" alt="image" src="https://github.com/user-attachments/assets/a9e444b4-dba0-46d8-98ba-834215adead9" />
Que lo que que hace esto es una vez tu ejecutes el seed, crea la tabla y inserta esos valores.

<img width="549" height="510" alt="image" src="https://github.com/user-attachments/assets/946fadcf-f960-437b-85c8-fc4240e53e0d" />

Y en el DatabaseSeeder se llama al seeder que acabamos de añadir para que que lo ejecute

##4.3 Ejecutar el comando php artisan db:seed
<img width="1072" height="142" alt="image" src="https://github.com/user-attachments/assets/918df519-2987-4c32-8ff9-326250c296a5" />

Y comprobare que estan en la bd: 
<img width="894" height="458" alt="image" src="https://github.com/user-attachments/assets/6a3781e1-150d-442d-8d23-dc449314b63f" />



# ACTIVIDAD

## Insertamos 20 registros aleatorios en la tabla "coches" de la B.D. "venta_coches"

<img width="925" height="564" alt="image" src="https://github.com/user-attachments/assets/fcf58f9a-0a1a-44f4-a5e5-6acb4e21fff9" />

He creado una seed con los valores aleatorios y los llamamos desde DatabaseSeeder
<img width="425" height="50" alt="image" src="https://github.com/user-attachments/assets/7c421541-9694-4b38-8ddd-12d542e22783" />

Y ejecutamos el comando para que se cree

<img width="1237" height="199" alt="image" src="https://github.com/user-attachments/assets/0df38f99-bd55-49ad-9016-f46a94cb0f6d" />


##  Hacer una vista asociada a la tabla coches que nos muestre la información de toda la tabla.



Hay que crear la vista, controlador y la ruta para acceder a la vista facilmente

El controlador que es el que nos devuelve la vista con los valores de la tabla coches:

<img width="551" height="369" alt="image" src="https://github.com/user-attachments/assets/e7648aed-fc83-4134-8ee0-98e9b6f64152" />


La ruta que llama al controlador y ve lo que tiene el metodo index: 
<img width="481" height="105" alt="image" src="https://github.com/user-attachments/assets/84ee0922-b04b-461f-b962-541c7a8e21f9" />


Y en la vista que hacemos el foreach para recorrer todos los coches que hay en la tabla y que nos lo devuelva con los valores que hay dentro de las tablas de la bd:

<img width="576" height="568" alt="image" src="https://github.com/user-attachments/assets/451e500b-471e-4e50-8a26-d6c2ab79a3ec" />









   
