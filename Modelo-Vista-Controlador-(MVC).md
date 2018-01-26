El patrón arquitectónico MVC [[5]]( http://ruby.railstutorial.org/ruby-on-rails-tutorial-book#sec-mvc) busca la separación entre la lógica de la aplicación  y la lógica de la presentación de la información asociada a una interfaz gráfica (GUI). 


Al momento de interactuar con una aplicación en Rails el navegador envía una solicitud HTTP que es recibida por el controlador que se encarga de reaccionar de acuerdo a la solicitud. En algunos casos el controlador es sólo una página estática (por ejemplo un index.html para la aplicación) o en la mayoria de los casos se encarga de enviar los parámetros de la consulta al modelo que responde con datos obtenidos de una base de datos.  Los datos resultantes son enviados a la Vista que les da formato, regresan al controlador y son enviados en formato HTML al navegador para su posterior presentación.


![MVC](https://github.com/moiseserg/rubyWebDev/blob/master/imgs/mvc.png)



