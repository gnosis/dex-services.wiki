# Setting up Developer Environment in PyCharm



### Project Interpreter

In your IDE, navigate to 

```
Preferences > Project > Project Interpreter
```

In the setting wheel click *add* and then choose Docker Compose

Your `docker-compose.yaml` should be automatically detected along with the services contained within it.

For this project, there should be 

- ganache-cli
- mongo
- listener
- driver [Under Construction]

![Interpreter](img/project.interpreter.png)


For now, lets just select listener. THe IDE will scan for a python interpreter from within the container

### Path Mappings

This is the place where we will want to mount our project root into the containers so that any changes made in the IDE are reflected within the container.

At minimum you will want 

```
Local Path - /Full/Path/To/Project/Root
Remote Path - /app 
```

![PathMap](img/path.mapping.png)


When you are done you should have something like this


![FinishedInterpreter](img/finished.interpreter.png)


### Run Configuration

This will enable to you run the django server (with custom command `run_listener` from within the IDE)

![RunConfig](img/run.config.png)

Notice that it is using the Remote Python from the container environment.



### Connecting to your Database

You will first need to install the **Mongo Plugin** for PyCharm from

```
Preferences > Plugins > Marketplace
```

This will require an application restart. Upon restart you will see a **Mongo Explorer** tab in the right panel of your IDE

![MongoExplorer](img/mongo.explore.png)

Click the `+` to add a DB. Since we are using default mongo settings, you can simply label your database with whatever name you like and click `Test Connection`. 

![TestDB](img/test.db.png)

With a successful test connection, click ok and you will find your database listed in the mongo explorer!

![RightPanel](img/right.panel.png)
