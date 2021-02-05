# Installation de JSim Forest

JSim Forest nécessite l'installation d'une base de données locale. 
```
MySQL 5.7
host: localhost
port: 3306
user: root
password: 
```
## Base de données
À l'aide de _Datagrip_, _PhpMyAdmin_, _Adminer_, ou autre logiciel de votre choix, exécutez la requête suivante sur votre base de données.
Vous pouvez maintenant exécuter le `*.jar`.
```sql
create schema if not exists jsimbdd;
use jsimbdd;

create table configurations
(
	id int auto_increment
		primary key,
	execSpeed int not null,
	stepNumber int not null,
	gridWidth int not null,
	gridHeight int not null,
	configMode varchar(50) null,
	creationDate date null,
	name varchar(50) null
);

create table grids
(
	id int auto_increment
		primary key,
	height int not null,
	width int not null
);

create table simulations
(
	id int auto_increment
		primary key,
	name varchar(255) not null,
	steps int not null,
	creationDate date not null,
	id_Grids int not null,
	id_Configurations int not null,
	constraint Simulations_Configurations0_FK
		foreign key (id_Configurations) references configurations (id),
	constraint Simulations_Grids_FK
		foreign key (id_Grids) references grids (id)
);

create table types
(
	id int auto_increment
		primary key,
	name varchar(50) not null,
	color varchar(50) not null
);

create table cells
(
	id int auto_increment
		primary key,
	coordX int not null,
	coordY int not null,
	health varchar(50) null,
	id_Types int not null,
	id_Grids int not null,
	constraint Cells_Grids0_FK
		foreign key (id_Grids) references grids (id),
	constraint Cells_Types_FK
		foreign key (id_Types) references types (id)
);

insert into jsimbdd.types (id, name, color) values (1, 'null', 'null');
insert into jsimbdd.types (id, name, color) values (2, 'plant', 'lightGreen');
insert into jsimbdd.types (id, name, color) values (3, 'youngTree', 'mediumGreen');
insert into jsimbdd.types (id, name, color) values (4, 'tree', 'green');
```
