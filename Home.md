# Instruções

### Dependências do Projeto:
* [Node.js](https://nodejs.org/en/)
* Foi utilizado a versão 10 do Node.js, para baixar essa versão [Node.js 10](https://nodejs.org/dist/latest-v10.x/).
* Comando para verificar se a instalação foi bem sucedida `node -v`
* Java 1.8
* Para verificar se as dependências estão instaladas, abra o prompt de comando e executar o comandos abaixo:

1. `java -version`

### Back-end
* Acessar a pasta weather-api
* abrir o prompt de comando
* executar o comando: `mvn package`
* o JAR da aplicação back-end estará disponível na pasta `/target `
* para executar o JAR => `java -jar nome_arquivo.jar`

### Front-end
* Acessar a pasta weather-ui
* abrir o prompt de comando
* executar o comando: `npm install`
* executar o comando: `npm start`ou `ng serve` caso tenha o [Angular CLI](https://cli.angular.io/) instalado
* acessar o endereço `localhost:4200`
* Login: admin
* Senha: admin