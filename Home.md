Utilizado a  ruby por ser uma linguagem não compilada, de simples implementação, e com isso ganhamos agilidades para desenvolver os cenarios de testes
com utilizei o framework capybara e rspc para testes de api
 para auxiliar na escrita dos bdd utilizamos o cucumber 

Ferramentas utilizadas

Visual Studio Code **
 Ruby com WebKit

Abrir o Cmd (Em modo administrador) e executar os seguintes comandos:

gem install bundler
Acessar a pasta raiz do projeto e executar o comando:

bundle install (Este comando instala todas as gems e dependências do Ruby)
Execução:

Executar comandos por tag (Via cmd, na raiz do projeto):

cucumber -t ("@cadastrar)
cucumber -t ("@Login)
cucumber -t(@Pedidos)
 Para executar os teste de api
 no terminal utilize o comando  rspes - fd








