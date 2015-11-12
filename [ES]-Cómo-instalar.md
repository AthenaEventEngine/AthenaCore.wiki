Una de las virtudes de este EventEngine es que es muy sencillo de instalar. Verás que en muy pocos y simples pasos ya tendrás los eventos funcionando.

### **Requisitos**

* Tener la última versión de [https://github.com/L2J/L2J_Server/tree/master](L2J Server) (o al menos una de las últimas)
* Tener un servidor instalado y listo para ejecutar

### **Pasos**

1. Para empezar, deberás descargar los archivos necesarios del engine. Ve a [Releases](https://github.com/u3games/L2J_EventEngine/releases), busca el último release y descarga el .rar (por ejemplo, EventEngine.Alphav2.1.rar)
2. Abre el comprimido, ve a la carpeta libs y copia L2J_EventEngine.jar. Pégalo dentro de dist/libs en tu proyecto _L2J_Server_
3. Dentro del proyecto _L2J_Server_, ejecuta gradlew.bat para compilar el proyecto (también podrías hacerlo desde el IDE, libre elección). Esto lo necesitamos para que el l2jserver.jar conozca al engine. Dentro de build/distributions aparecerá el último .rar compilado. Ábrelo.
4. Dentro de la carpeta de tu servidor, ve a _game_, borra l2jserver.jar y pega el l2jserver.jar que se encuentra dentro del compilado del punto anterior en la carpeta _game_
5. Abre nuevamente el .rar que descargaste en el punto 1 y descomprime las carpetas _dist_ y _lib_ dentro de tu servidor.
6. Ve a game/data/scripts.cfg y añade la línea
`custom/events/EventEngine/EventEngineStarter.java`
7. Ve a game/config y abre General.properties. Busca CustomNpcData y ponlo en *true*.

¡Listo! El engine ya está instalado. Tan sólo ejecuta tu servidor como siempre y agrega el NPC 36600 para comenzar a usarlo.

### **Opcional**

Dentro del .rar que descargaste, también aparece un archivo llamado Diff_Server.diff. El mismo contiene unos muy pocos cambios para hacer en el Core de L2J. Los mismos no son obligatorios pero son aconsejables. Sea como sea, el Engine funciona bien sin ellos.