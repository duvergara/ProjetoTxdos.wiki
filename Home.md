Definimos os cenários mais críticos ,de acordo com impacto na experiencia do usuário,
Quem utiliza aplicação deve ter a confiabilidade que terá seu pedido atendido, no prazo e com as condições solicitadas, 
A aplicação deverá atender suas necessidades de forma pratica, ou sej, deve ser um aplicaçãp de facil utilização, sugestiva, que não apresente lentidão e falhas.
 para não frustar a experiencias , de quem define o qualidade, o usuário.

Validar pedido
Validar Login 
Validar pedidos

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








