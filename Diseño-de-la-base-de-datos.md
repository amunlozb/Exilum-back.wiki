# Modelo Entidad-Relación

![esquema_E-R](https://github.com/amunlozb/Exilum-back/assets/145346463/77f171db-80f7-4fec-a4cc-4ea6099ca1d5)

# Entidades:

`Scarabs`: Representa los escarabajos que se pueden usar para modificar las mecánicas del juego.

`Maps`: Representa los mapas que se pueden explorar para obtener recompensas.

`DeviceCrafts`: Representa las artesanías que se pueden realizar en el dispositivo de elaboración.

`CraftingMaterials`: Representa los materiales de elaboración que se pueden utilizar para crear artesanías.

`Strategies`: Representa las estrategias que combinan mapas, artesanías, escarabajos y materiales de elaboración para maximizar las recompensas.

`DeliriumOrbs`: Representa los orbes de delirio que se pueden usar para mejorar las recompensas de los mapas.

`Roles`: Representa los diferentes roles que pueden tener los usuarios en la aplicación.

`Users`: Representa a los usuarios de la aplicación. 

# Relaciones:

`Strategies_have_Scarabs`: Relación de muchos a muchos entre estrategias y escarabajos.

`Strategies_have_CraftingMaterials`: Relación de muchos a muchos entre estrategias y materiales de elaboración.

`Strategies_have_DeliriumOrbs`: Relación de muchos a muchos entre estrategias y orbes de delirio.

`Users_have_Roles`: Relación de muchos a uno entre usuarios y roles. 

# Atributos:

### Scarabs:

`scarab_id`: Identificador único del escarabajo.

`name`: Nombre del escarabajo.

`mechanic`: Mecánica del juego que modifica el escarabajo.

`limit`: Límite de uso del escarabajo por mapa.

`price`: Precio del escarabajo. 

### Maps:

`map_id`: Identificador único del mapa.

`name`: Nombre del mapa.

`tier`: Nivel de dificultad del mapa.

`price`: Precio del mapa. 

### DeviceCrafts:

`craft_id`: Identificador único del craft.

`name`: Nombre del craft.

`price`: Precio del craft. 

### CraftingMaterials:

`material_id`: Identificador único del material de elaboración.

`name`: Nombre del material de elaboración.

`price`: Precio del material de elaboración. 

### Strategies:

`strategy_id`: Identificador único de la estrategia.

`map_id`: Identificador del mapa utilizado en la estrategia.

`craft_id`: Identificador de la artesanía utilizada en la estrategia. 

### DeliriumOrbs:

`delirium_id`: Identificador único del orbe de delirio.

`name`: Nombre del orbe de delirio.

`reward`: Recompensa otorgada por el orbe de delirio.

`price`: Precio del orbe de delirio. 

### Roles:

`role_id`: Identificador único del rol.

`name`: Nombre del rol. 

### Users:

`user_id`: Identificador único del usuario.

`username`: Nombre de usuario del usuario.

`email`: Correo electrónico del usuario.

`role_id`: Identificador del rol del usuario. 