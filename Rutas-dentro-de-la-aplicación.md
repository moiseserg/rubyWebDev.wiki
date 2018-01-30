Rutas dentro de la aplicación
Las rutas generadas por el scaffold son generadas de manera dirtecta  por el controlador, pero deben ser declaradas de manera directa en el archivo **config/routes.rb**. Este archivo es modificado de manera automática por el scaffold, cada vez que se crea un modelo, el scaffold actualiza la lista de modelos en este archivo mismas que son generadas de manera dinámica a partir de las convenciones  de nombrado. 

```rails
Rails.application.routes.draw do
  resources :recipes
end
```

En este archivo, también es posible cambiar directamente la página que saldrá al momento de cargar la raíz del proyecto en el servidor web (http://localhost:3000). 

```rails
Rails.application.routes.draw do
  resources :recipes
  root "recipes#index"
end
```

Para ello,  se agregó la línea  que indica que cuando se cargue la raíz del proyecto se ejecute http://localhost:3000/recipes de manera interna.

![rootApp](https://github.com/moiseserg/rubyWebDev/blob/master/imgs/rootApp.png)



Como se pudo observar 

```
http://localhost:3000/recipes
```

es generado por scaffold de manera automática usando http://localhost:3000/  y el nombre del modelo en plural. Al haber modificado la ruta por default de **root**,  tanto  http://localhost:3000 y http://localhost:3000/recipes  muestran la misma información.






