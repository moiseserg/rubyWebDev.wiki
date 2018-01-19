Para mostrar lo anterior supongamos que se desea generar un sistema para una empresa maquiladora, para dicha empresa es necesario tener datos de los empleados y las tareas que realizará cada empleado.

Lo primero que se debe hacer es crear el proyecto empresa, para ello se usará la instrucción

```Ruby
rails new empresa
```

Para lo que el sistema generará la siguiente salida: 
```
      create  
      create  README.rdoc 
      create  Rakefile 
      create  config.ru 
      create  .gitignore 
      create  Gemfile 
      create  app 
      create  app/assets/javascripts/application.js 
      create  app/assets/stylesheets/application.css 
      create  app/controllers/application_controller.rb 
      create  app/helpers/application_helper.rb 
      create  app/views/layouts/application.html.erb 
      ...   
      create  bin 
      create  vendor/assets/stylesheets/.keep 
```

y de forma automática ejecutará la instrucción bundle install que instala las gemas que se cargan por default al proyecto.
```
      run  bundle install 
Fetching gem metadata from https://rubygems.org/.......... 
Fetching gem metadata from https://rubygems.org/.. 
Resolving dependencies... 
Using rake (10.1.1) 
Using i18n (0.6.9) 
Using minitest (4.7.5) 
Using multi_json (1.8.4) 
…
Using turbolinks (2.2.1) 
Using uglifier (2.4.0) 
Your bundle is complete! 
Use `bundle show [gemname]` to see where a bundled gem is installed. 
```

Se puede apreciar la estructura del proyecto usando un navegador de archivos, se tendrán las siguientes carpetas y archivos que se muestran en la figura 1.