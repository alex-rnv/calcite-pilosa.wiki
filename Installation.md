Please, refer to [this](https://github.com/alex-rnv/calcite-pilosa/packages/286277) page. Note it is required to configure your local Maven/Gradle to use GitHub Packages.    
The following code will start the server and will listen for incoming JDBC requests:    
```java
LocalService service = new PilosaServiceFactory(modelFileUri).createLocalService();
HttpServer server = new PilosaHttpServerFactory(service, serverPort).createHttpServer();
server.start();
try {
    server.join();
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
} finally {
    server.stop();
}
```

`modelFileUri` - URI of the calcite model file (TDB: ref)       
`serverPort` - preconfigured port

The current version allows using calcite-pilosa as a standalone server:    
```bash
java -jar calcite-pilosa-0.0.1.jar -m model.json -p 8765
```  
In future releases, we plan to move the standalone server to a separate package.