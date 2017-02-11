This engine is very simple to install. In a few minutes, you'll have the Event Engine working. So let's go!

### **Requirements**

* Use L2J Server
* Have the last repository version of [L2J Server](https://github.com/L2J/L2J_Server/tree/master) (or at least, a version that uses gradle)
* Have a server ready to run

### **Steps**

1. Firstly, you must download the neccesary files. Go to [Releases](https://github.com/u3games/L2J_EventEngine/releases), search the last one and download the .rar. Now, we called the .rar like **EventEngine.rar**
2. Open **EventEngine.rar**, go to 'libs' folder and copy L2J_EventEngine.jar. Paste it inside 'dist/libs' in _L2J_Server_ project.
3. Inside _L2J_Server_ project, run gradlew.bat to compile the project (also, you can do it with IDE, it's your choice). We need this to get a l2jserver.jar which recognizes the engine. Inside 'build/distributions' will appear the last compilation and open it.
4. Inside your server folder, go to 'game', delete l2jserver.jar and paste the new l2jserver.jar that is inside the last build.
5. Open again **EventEngine.rar** and extract the folders 'dist' and 'libs' inside your server folder.
6. Go to 'game/data/scripts.cfg' and add the next line
`custom/events/EventEngine/EventEngineStarter.java`
7. Go to 'game/config' and open _General.properties_. Search for *CustomNpcData* and turn it into *true*
8. Run the server. Checkout if there is not error in console to confirm the engine was loaded fine.
9. Now go to game/eventengine/ and you'll see: a config file and an events folder. The config file is where all the base configurations of the engine appears and the events filder is where the JARs and events configs are placed. By default, it contains Team vs Team, Capture the flag and All vs All.
10. Done! The engine is installed. Now, just run your server as usual and spawn the NPC 36600 to start! Remember if you have more events, just paste the JARs inside the events folder to be loaded.

### **Optional**

Inside **EventEngine.rar** there is a file named 'Diff_Server.diff'. It contains some changes to do manually inside L2J Core. That changes are not neccesary but recommended. However, the engine works fine without them.