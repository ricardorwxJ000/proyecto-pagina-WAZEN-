# proyecto-pagina-WAZEN-
en este repositorio de indicara de manera breve como se despliega la pagina WAZEN, en este caso no se adjuntara mucho codigo ya que se ha hecho con herramientas ya codificadas aunque se aran las respectivas referencias 

**Referencias:**

-Wordpress: https://es.wordpress.org/

-Amazon Web Services: https://aws.amazon.com/es/

-Woocommerce: https://woocommerce.com/es/

-Botiga: https://wordpress.org/themes/botiga/


#**PASOS A SEGUIR**

______________________________________________________________________________________________________________________________________________________

##**agregar usuario IAM para el acceso a lightsail de los otros integrantes del equipo**

1.Estando en el panel de IAM nos vamos a políticas y le damos a crear nueva politica <img width="1908" height="900" alt="Captura de pantalla_20261222_104647" src="https://github.com/user-attachments/assets/23318446-7b62-4e54-8eee-f373d68d91e4" />
2.le damos a JSON pegamos el contenido del archivo IAM_POLICY.json y le damos a siguiente<img width="1914" height="910" alt="Captura de pantalla_20261222_104949" src="https://github.com/user-attachments/assets/4373f472-11a5-490e-9d81-04145631c8ee" />
3.Escribimos Nombre y descripción y le damos a crear política <img width="1920" height="1080" alt="Captura de pantalla_20261222_105232" src="https://github.com/user-attachments/assets/6ba3b6b8-fd33-4b38-949f-438452883908" />
4. Nos vamos a Usuarios de IAM y le damos a crear persona<img width="1920" height="912" alt="Captura de pantalla_20261222_103258" src="https://github.com/user-attachments/assets/6797e667-a6f4-4783-a9ef-86a1093dd1d5" />
5. ponemos el nombre de usuario que se quiera asignar y le damos a siguiente <img width="1920" height="919" alt="Captura de pantalla_20261222_103718" src="https://github.com/user-attachments/assets/bdd1bc0f-27ee-4647-a0c9-43885e08d974" />
6.marcamos la opcion "Adjuntar Política Directamente", buscamos la política hasta que la veamos, la marcamos, le damos a siguiente y luego en Crear persona <img width="1915" height="896" alt="Captura de pantalla_20261222_105613" src="https://github.com/user-attachments/assets/aab809cd-143e-4ad1-a69c-1fac7dfeec03" /><img width="1920" height="904" alt="Captura de pantalla_20261222_105844" src="https://github.com/user-attachments/assets/0cac94b4-4aa6-4a38-b7db-82d13797327e" />
7.vamos a usuarios de IAM le damos al usuario creado <img width="1920" height="903" alt="Captura de pantalla_20261222_110520" src="https://github.com/user-attachments/assets/f9928436-957a-40f4-8c3b-2664ac05164c" />
8. Vamos a Credenciales de seguridad y le damos a generar credenciales entonces se generaran unas credenciales para el primer inicio de nuestro compañero esto solo le permitirá acceder a lighsail <img width="1920" height="1080" alt="Captura de pantalla_20261222_110634" src="https://github.com/user-attachments/assets/6c35ef86-99fe-4d4b-b42e-6ffae490aff6" /><img width="1919" height="928" alt="Captura de pantalla_20261222_112027" src="https://github.com/user-attachments/assets/79d0ebc7-dc94-40b2-9f06-987797ea6d16" />
9. una vez obtenidas las credenciales nuestro compañero deberá poder iniciar sesión normalmente como usuario de IAM para acceder a lightsail 


______________________________________________________________________________________________________________________________________________________



**creación simple de presupuesto en AWS**


1.estando en "Administración de costos" vamos a presupuesto y le damos a crear presupuesto<img width="1920" height="921" alt="Captura de pantalla_20261222_132447" src="https://github.com/user-attachments/assets/92bbd11f-8cc5-4ab0-bb34-ff6d77f7b804" />
2.marcamos "uso de plantilla (simplificada)", presupuesto de costos mensual, ponemos el nombre del presupuesto, el importe,el correo al que queremos que se mande el aviso podemos poner barios y le damos a crear <img width="1920" height="1080" alt="Captura de pantalla_20261222_132632" src="https://github.com/user-attachments/assets/9b725ff5-386e-48cd-9505-fb267ba1c7bc" />

3.ahora deberíamos recibir una alerta si se nos pasa de presupuesto nuestros proyectos
 






______________________________________________________________________________________________________________________________________________________


##**-despliegue del servicio principal(Wordpress en AWS)**






1. Se crea una instancia de Amazon LightSail con el blueprint de Wordpress se utilizo la zona horaria eu-north-1a y plataforma linuxapp el resto por defecto. <img width="1920" height="1080" alt="Captura de pantalla_20261218_124932" src="https://github.com/user-attachments/assets/b12b155a-aa64-4a22-8d6a-15c1949c0ede" />
2. Una vez creada si no estas ya en la pagina de la instancia hay que dirigirse las instancias de lightsail y allí nos meteremos en la instancia de wordpres que hemos creado como se indica en la imagen. <img width="1920" height="927" alt="Captura de pantalla_20261221_094743" src="https://github.com/user-attachments/assets/e94de4e5-f689-498c-873a-7a38357bdec2" />
3. Bajamos un poco por la pagina para poder entrar en la opcion que se muestra en la imagen que nos abrira una terminal en el navegador. <img width="1920" height="927" alt="Captura de pantalla_20261221_094743" src="https://github.com/user-attachments/assets/f4abb0ff-d19c-4fc2-a212-c15d70f1cc59" />
4. le damos  a conectarse a traves de ssh y en la terminal pegamos el siguiente comando $~tail -n 1 ~/application_credentials el comando devolverá la contraseña por defecto que se genero para el usuario user que es el usuario por defecto con derechos de administrador tanto el usuario como la contraseña se pueden cambiar <img width="1911" height="927" alt="image" src="https://github.com/user-attachments/assets/42c79253-01c5-4ad1-8ab8-eaeff7594eed" />
 <img width="1920" height="972" alt="Captura de pantalla_20261218_185707" src="https://github.com/user-attachments/assets/2415fb71-52df-46ea-8d90-90e5a0429280" />
5. en el lado izquierdo le damos a redes y posteriormente a crear ip estática <img width="1920" height="926" alt="Captura de pantalla_20261221_101258" src="https://github.com/user-attachments/assets/79551830-8f8a-46f8-bacd-f58a8a38d24d" />

6. seleccionamos el servicio de nuestro wordpress y posteriormente le damos a crear <img width="1920" height="1080" alt="Captura de pantalla_20261221_101833" src="https://github.com/user-attachments/assets/b40db461-b1ea-47c4-be62-d40fb4efdec2" />
7. copiamos la direccion estatica que aparece en la pagina de nuestra instancia de wordpress que se muestra como llegar a ella en el paso dos con esa direccion ip copiada vamos a una nueva pestaña del navegador la pegamos y le añadimos (todo junto) /wp-admin/ <img width="1920" height="926" alt="Captura de pantalla_20261221_102500" src="https://github.com/user-attachments/assets/1844faaa-abea-4e38-8e6f-d18c64903d56" /> <img width="359" height="44" alt="image" src="https://github.com/user-attachments/assets/8ccb4ce9-66be-4ccc-a99a-cf02c866ffa4" />
8. iniciamos sesion con las credenciales del paso cuatro y seleccionamos idioma españoltambien añadimos a nuestro compañero al wordpress para que edite con su cuenta vamos a users, add user, ponemos en nombre, la contraseña le asignamos su roll en este caso administrados y le damos a add user <img width="1920" height="927" alt="image" src="https://github.com/user-attachments/assets/939570a5-bd28-4881-8e4a-05047844678e" /><img width="1920" height="933" alt="Captura de pantalla_20261222_153348" src="https://github.com/user-attachments/assets/376fe292-6055-4d9a-8888-c7451c456a8a" />

9. nos dirigimos a plugins y le damos a añadir plugin buscamos woocomerce y le damos a instalar <img width="1920" height="922" alt="Captura de pantalla_20261221_112058" src="https://github.com/user-attachments/assets/1fa58829-eb93-4a7e-a126-2f84b6316812" /><img width="2048" height="1046" alt="image" src="https://github.com/user-attachments/assets/5a5c2a60-943e-4148-a6fe-8a156f125d39" />
10. le damos a activar y continuamos con los pasos iniciales para la configuracion de woocommerce dandole a skip y desmarcando la recopilacion de datos <img width="1920" height="1080" alt="Captura de pantalla_20261221_142821" src="https://github.com/user-attachments/assets/768ff358-c6a3-4fb4-8780-68a085fa7a5e" /><img width="1920" height="937" alt="Captura de pantalla_20261221_143449" src="https://github.com/user-attachments/assets/20eefcc1-d640-46d2-be12-ddc16fce0ccc" />
11. Buscamos Santa Cruz de Tenerife y en cuanto lo veamos le damos a siguiente <img width="1918" height="948" alt="Captura de pantalla_20261221_143426" src="https://github.com/user-attachments/assets/edf1eae9-00b6-4522-8180-b5965cbfacc0" />
12. vamos a apariencia, add teme buscamos botica e instalamos el tema/plantilla y en cuanto podamos le damos a empezar <img width="1917" height="938" alt="Captura de pantalla_20261221_143739" src="https://github.com/user-attachments/assets/5e0f3fd8-dea7-4a36-a8fb-0b74d138f4ee" /><img width="1917" height="938" alt="Captura de pantalla_20261221_143739" src="https://github.com/user-attachments/assets/8cf993cf-439f-409a-9707-616bdec30021" />
13. empezamos con la configuración le ponemos el nombre y le damos a continuar <img width="1906" height="939" alt="Captura de pantalla_20261221_144340" src="https://github.com/user-attachments/assets/edacfdf3-b81b-4cf4-8a87-1764f08b5f18" />
14. elegimos la plantilla Beauty <img width="1914" height="933" alt="Captura de pantalla_20261221_145216" src="https://github.com/user-attachments/assets/ea798ac1-6c0f-4d59-811e-3d0db7a0c8a7" />
15. marcamos todo y le damos a seguir<img width="1911" height="932" alt="Captura de pantalla_20261221_145248" src="https://github.com/user-attachments/assets/0be642ed-feef-4fb1-beb4-6bbef0a742ef" />
16. ponemos el nombre, marcamos show title, los colores para los detalles, lafuente de letras y le damos a continuar y en la siguiente nuevamente a continuar<img width="1920" height="934" alt="Captura de pantalla_20261221_145331" src="https://github.com/user-attachments/assets/c0f1ae98-2cd5-45b4-9208-86c8c0e6faa4" /><img width="1920" height="1033" alt="Captura de pantalla_20261221_145409" src="https://github.com/user-attachments/assets/7eb639fe-0359-409b-a822-68f5b7a5d678" />
17. al ser un caso de ejemplo no esne cesario meter datos en este caso este correo lo hice para el curso y la direccion es inventada y le damos a continuar <img width="1920" height="916" alt="Captura de pantalla_20261221_145531" src="https://github.com/user-attachments/assets/4b7bee7e-b38e-46a1-9862-e6ae95fb73fb" />
18. desmarcamos la recopilacion de datos y le damos a importar <img width="1917" height="929" alt="Captura de pantalla_20261221_145645" src="https://github.com/user-attachments/assets/85843e17-78ea-4bd8-b6b6-fe821c71668a" />
19. en la siguiente imagen se pueden ver barias opciones utiles para el caso del ejemplo la pagina ya esta hecha y desplegada aunque aun no la pueda ver el resto de personas puedes ver como quedo en la opcion senalada ademas de que es el mismo enlace que luego dara a la pagina en custion para todo el que quiera verla <img width="1894" height="935" alt="Captura de pantalla_20261221_150043" src="https://github.com/user-attachments/assets/d98b7127-0733-4a13-b32c-c521cedf89c2" />
20. para que la pagina sea visible para todo el mundo estando en la pagina de configuracion de wordpress devemos darle a woocomerce, settings, site visivility, live y guardar los cambios <img width="1920" height="920" alt="Captura de pantalla_20261221_153758" src="https://github.com/user-attachments/assets/288f9566-f205-4abb-8e22-a75636e6cbe5" />
21. para comprobar que la pagina sea visible para todo el mundo podemos copiar el enlace de la pagina señalado en el paso 19 y probarlo en una ventana de un navegador que no tenga iniciada nuestra sesion de wordpress por ejemplo: una ventana en incognito, otro navegador o probar con otro equipo 


























