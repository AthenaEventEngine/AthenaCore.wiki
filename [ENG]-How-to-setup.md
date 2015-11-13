This engine is very simple to install. In a few minutes, you'll have the Event Engine working. Let's go!

### **Requirements**

* Use L2J Server
* Have the last repository version of [L2J Server](https://github.com/L2J/L2J_Server/tree/master) (or at least, a version that uses gradle)
* Have a server ready to run

### **Steps**

1. To start, you must download the neccesary files. Go to [Releases](https://github.com/u3games/L2J_EventEngine/releases), search the last release and download the .rar (for example, EventEngine.Alpha2.v1.rar). Now, we called the .rar like **EventEngine.rar**
2. Open **EventEngine.rar**, go to 'libs' folder and copy L2J_EventEngine.jar. Paste it inside 'dist/libs' in _L2J_Server_ project.
3. Inside _L2J_Server_ project, run gradlew.bat to compile the project (also, you can do it with IDE, it's your choice). We need this to get a l2jserver.jar that knows the engine. Inside 'build/distributions' will appear the last compilation. Open it.
4. Inside your server folder, go to 'game', delete l2jserver.jar and paste the new l2jserver.jar that is inside the last build.
5. Open again **EventEngine.rar** and extract the folders 'dist' and 'libs' inside your server folder.
6. Go to 'game/data/scripts.cfg' and add the next line
`custom/events/EventEngine/EventEngineStarter.java`
7. Go to 'game/config' and open _General.properties_. Search for *CustomNpcData* and turn in *true*

Done! The engine is installed. Now, just run your server as always and spawn the NPC 36600 to start!

### **Optional**

Inside **EventEngine.rar**, there is a file named 'Diff_Server.diff'. It contains a little changes to do manually inside L2J Core. That changes are not neccesary but they are recommended. Whatever, the engine works fine without them.