# Lista de queries:
1- User State

2- User Types

2- User Details

3- User

4- Category

5- Products

6- Ranking

7- Pay

8- Transactions

## User Status
Para insertar un Estado de Usuario, solo necesita una descripción (20 caracteres):

INSERT INTO user_types (user_types) VALUES ("Vigente");

## User Types
Para insertar un Tipo de Usuario, solo necesita una descripción (45 caracteres):

INSERT INTO user_state (state_name) VALUES ("Vendedor");

## User Details
Para insertar los detalles del Usuario, necesita cargar si o si name (30 caracteres), surname, (45 caracteres), dni, (entero), birth_date, (date):

INSERT INTO user_state (state_name) VALUES ("Vendedor");

## User
Para insertar un usuario se deben tener cargados los datos en las tablas user_state, user_types, user_details ya que son Foreign Keys en la tabla user.

INSERT INTO user (username, email, password, user_state_ID, user_details_ID, user_types_ID) VALUES ("walterc","waceballo@gmail.com", "1234", 1, 1, 1);

## Category
Para insertar una Categoria del Producto, solo necesita una descripción (45 caracteres):

INSERT INTO category (description) VALUES ("Auto");

## Products

## Ranking
Para insertar un ranking, solo necesita una descripción (30 caracteres):

INSERT INTO category (description) VALUES ("Auto");

## Pay
Para insertar un medio de pago, solo necesita una descripción (30 caracteres):

INSERT INTO pay (description) VALUES ("Efectivo");

## Transactions

