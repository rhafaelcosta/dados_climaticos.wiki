# Instruções

### Dependências do Projeto:
### **Node.js**
* Foi utilizado a versão 10 do Node.js, para baixar essa versão click no [link](https://nodejs.org/dist/latest-v10.x/).
* Para verificar se a instalação foi bem sucedida, abra o prompt de comando e execute: `node -v`

### **Java**
* Foi utilizado a versão 1.8 do Java, para baixa essa versão click no [link](https://www.oracle.com/java/technologies/javase-jdk8-downloads.html)
* Passo a Passo para [Configurar Ambiente](http://luizricardo.org/2013/11/instalando-e-configurando-o-java-development-kit-7-para-desenvolvimento/) 
* Para verificar se o java foi configurado corretamente abra o prompt de comando e execute: `java -version`

***

### Back-end
* Acessar a pasta weather-api
* abrir o prompt de comando
* executar o comando: `mvn package`
* o JAR da aplicação back-end estará disponível na pasta `/target `
* para executar o JAR => `java -jar weather-api-0.0.1-SNAPSHOT.jar`

### Front-end
* Acessar a pasta weather-ui
* abrir o prompt de comando
* executar o comando: `npm install`
* executar o comando: `npm start`ou `ng serve` caso tenha o [Angular CLI](https://cli.angular.io/) instalado
* acessar o endereço `localhost:4200`
* Login: admin
* Senha: admin