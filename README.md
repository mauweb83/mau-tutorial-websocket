MAU TUTORIAL WEBSOCKET
- link initializr: https://start.spring.io/#!type=maven-project&language=java&platformVersion=3.5.4&packaging=jar&jvmVersion=21&groupId=mau-tutorial&artifactId=mau-tutorial-websocket&name=mau-tutorial-websocket&description=Demo%20project%20for%20Spring%20Boot&packageName=mau-tutorial.mau-tutorial-websocket&dependencies=web,websocket,thymeleaf
- 4 files
  - class MauTutorialWebsocketApplication: run spring-boot project
  - class WebSocketConfig: enable websocket with spring and register web socket url "/ws"
  - class MyWebSocketHandler: handles WebSocket events
  - index.html: sample client to test the application
