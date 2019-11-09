Client and server code locates in suitable folders.
```
─┬─ Bundle
 ├─ Client
 │    ├─ Block
 │    └─ Pages
 │         ├─ 404
 │         └─ Main
 └─ Server
      ├─ Router
      ├─ Tracker
      ├─ Processor
      └─ Main.jar
```

### Server
`Router` folder contains `Java` class managing data and sending client files (html, css, js, etc) to client.  
`Tracker` folder contains `NodeJS` code popping data from supplier.  
`Processor` folder contains `Java` class processing data for prediction.

### Client
`Block` folder contains js components used on page
`Pages` folder contains pages

### Bundle
Added to `.gitignore`, contains `Server` and `Client` folders with suitable code bundles inside.
