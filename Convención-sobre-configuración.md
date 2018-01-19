Si se siguen las convenciones adoptadas por Rails, en general no será necesario hacer cambios a las opciones de configuración establecidas por default en Rails. Como lo son [4]:

## Convenciones de nombrado
Por default Active Record usa algunas convenciones de nombrado para realizar el mapeo entre los modelos y las tablas en la base de datos. Rails pluraliza los nombres de las tablas por ejemplo el modelo **Pet** se almacena en una tabla de nombre **pets**, así mismo **Book** mantendrá una tabla de nombre **books**. La pluralización está diseñada para mantenerse incluso con palabras irregulares del lenguaje inglés (**Person - people**, **Multimedia - multimedium**).

Al momento de usar palabras compuestas debe usarse  la forma *CamelCase* para los modelos que consiste en hacer mayúsculas la primer letra de cada palabra. Rails responderá creando tablas con las palabras separadas por espacios.


| Modelo  |  Tabla  |
| :----:  | :----:  | 
| Post    | posts   |
|Multimedia|Multimedium|
|Deer     |Deer     |
|Mouse    |Mice     |
|Person   |people   |
