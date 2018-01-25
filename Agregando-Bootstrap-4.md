## Instrucciones

Usando el siguiente link: [Bootstrap Ruby Gem](https://github.com/twbs/bootstrap-rubygem).

Supongamos un nuevo ejemplo:

```ruby
$ rails new ejemplo -d mysql
      create  
      create  README.md
      create  Rakefile
      create  config.ru
      create  .gitignore

      ...
```

Enseguida se genera la base de datos:

```ruby
$ cd ejemplo
$ rake db:create
``` 

Supongamos que se desea crear recetas de cocina:

```ruby
rails g scaffold Recipe tittle:string instructions:text 
```

No olvidar migrar la base de datos:

```ruby
$ rake db:migrate
== 20180125005150 CreateRecipes: migrating ====================================
-- create_table(:recipes)
   -> 0.0022s
== 20180125005150 CreateRecipes: migrated (0.0024s) ===========================
```

## Agregando la gema de bootstrap 4

Se usará la información de [bootstrap rubygem](https://github.com/twbs/bootstrap-rubygem#bootstrap-ruby-gem--)




