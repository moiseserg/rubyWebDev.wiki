Para mostrar lo anterior supongamos que se desea generar un sistema para una empresa maquiladora, para dicha empresa es necesario tener datos de los empleados y las tareas que realizará cada empleado.

Lo primero que se debe hacer es crear el proyecto empresa, para ello se usará la instrucción

```Ruby
rails new empresa
```

Para lo que el sistema generará la siguiente salida: 
```
create  
      create  README.md
      create  Rakefile
      create  config.ru
      create  .gitignore
      create  Gemfile
      ...
      remove  config/initializers/cors.rb
      remove  config/initializers/new_framework_defaults_5_1.rb
         run  bundle install
The dependency tzinfo-data (>= 0) will be unused by any of the platforms Bundler is installing for. Bundler is installing for ruby but the dependency is only for x86-mingw32, x86-mswin32, x64-mingw32, java. To add those platforms to the bundle, run `bundle lock --add-platform x86-mingw32 x86-mswin32 x64-mingw32 java`.
Fetching gem metadata from https://rubygems.org/.........
Fetching gem metadata from https://rubygems.org/.
Resolving dependencies.....
Using rake 12.3.0
Using concurrent-ruby 1.0.5
Fetching i18n 0.9.3
Installing i18n 0.9.3
...
Fetching uglifier 4.1.4
Installing uglifier 4.1.4
Fetching web-console 3.5.1
Installing web-console 3.5.1
Bundle complete! 16 Gemfile dependencies, 70 gems now installed.
Use `bundle info [gemname]` to see where a bundled gem is installed.
         run  bundle exec spring binstub --all
* bin/rake: spring inserted
* bin/rails: spring inserted   
```

y de forma automática ejecutará la instrucción **bundle install** que instala las gemas (bibliotecas) que se cargan por default al proyecto.

Si cambia las bibliotecas para su proyecto debe ejecutar **bundle install** para hacer las instalaciones/modificaciones necesarias.

```
bundle install 
```

Se puede apreciar la estructura del proyecto usando un navegador de archivos, se tendrán las siguientes carpetas y archivos que se muestran en la figura:

![estructura](https://github.com/moiseserg/rubyWebDev/blob/master/imgs/empresa01.png)


Entre las carpetas que se instalan, se listan las de uso más común:

| Carpeta | Descripción   |
| :------ | :------------ |
| app/    | Esta carpeta contiene el núcleo de la aplicación incluye los modelos, vistas, controladores y los helpers.     |
| app/assets | Contiene las hojas de estilo en cascada (CSS), archivos JavaScript y las imágenes que se deseen cargar al proyecto de manera local.  |
| bin/       | Archivos binarios ejecutables  |
| config/     |  Archivos de configuración     |
| db/       | Archivos para la base de datos |
| lib/       | Módulos de librerias           |
| log/       |  Archivos de registro            |
| public/   | Páginas de errores y páginas que se cargarán de manera pública. |
| test/   | Esta carpeta guarda los archivos para pruebas usando comunmente rspec o cucumber |
| tmp/   |  Archivos temporales  |
| vendor/ |  Código de plugins y algunas gemas de terceros. |
| README.md | Descripción breve de la aplicación para que aparezca en el git |
| Rakefile  | Archivo usado para el comando rake |
| Gemfile  | Archivo de configuración de las gemas que se usarán en el proyecto. |
| .gitignore | Patrones de archivos que no se subirán al servidor git – por ejemplo archivos temporales que generan los editores de texto cuando se están modificando los archivos.  |



