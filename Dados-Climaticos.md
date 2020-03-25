# Instruções para Deploy

### Dependências:
* [Node.js](https://nodejs.org/en/) versão 10
* Java 1.8
* Verificar se as dependências estão instaladas
* abrir prompt de comando e executar o comandos abaixo:
1. node -v
1. java -version

### Back-end
* Acessar a pasta weather-api
* abrir o pront de comando
* executar o comoando: `mvn package`
* o JAR da aplicação back-end estará disponível na pasta /target 
* para executar o JAR => `java -jar nome_arquivo.jar`

### Front-end
* Acessar a pasta weather-ui
* abrir o pront de comando
* executar o comoando: `npm install`
* executar o comoando: `npm start`ou `ng serve` caso tenha o [Angular CLI](https://cli.angular.io/) instalado
* acessar o endereço `localhost:4200`
