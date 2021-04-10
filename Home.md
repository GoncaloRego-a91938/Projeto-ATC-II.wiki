**Aplicação para inscrição em turnos**


Introdução:

Pretende-se desenvolver uma aplicação que permita fazer a inscrição de alunos de um UC nos
respectivos turnos. A aplicação processa de forma independente turnos teóricos e práticos e ignora
completamente os horários.

Os turnos são identificados por um nome e é necessário especificar a capacidade de cada um. A
aplicação necessita também da lista de alunos inscritos na UC, para validação das marcações e detecção
de estatutos prioritários (i.e., estudantes-trabalhadores e portadores de deficiência).

Um ciclo de utilização da aplicação compreende 3 fases diferentes:

• Configuração – fase inicial em que se inserem os turnos e alunos inscritos
• Marcação – período em que os alunos podem indicar as suas preferências por turnos
• Geração – fase final em que são produzidas as listas de alunos colocados em cada turno

Devido à eventual extinção e/ou a alteração das vagas dos turnos, a aplicação poderá ser utilizada para
repetir a geração dos turnos da mesma UC sem perda dos dados das marcações anteriores.


Requisitos Funcionais:

1. Os dados de entrada são:
   a. Lista de alunos inscritos na UC
   b. Lista de turnos, com respectivo nome e número de vagas
   c. Preferências dos alunos pelos turnos (ordenação dos turnos), etiquetadas
      temporalmente.

2. Os dados de saída são as listagens ordenadas de alunos em cada turno, incluindo a indicação de
alunos não inscritos, e alunos não colocados por falta de vagas. A ordem é a da data-hora das
marcações.

3. Só permite realizar uma fase do ciclo de utilização se existirem os dados da fase anterior, e
permite limpar todos os ficheiros de dados.

4. Cada aluno é colocado num só turno e, se se inscrever mais do que uma vez, conta a última
marcação.

5. As vagas são ocupadas por ordem da marcação e da preferência.

6. Na eventualidade de ser necessário repetir a geração de turnos:
   a. Os alunos para os quais seja possível (colocados abaixo do novo limite), podem congelar
   previamente a sua colocação.
   b. Todos os alunos podem alterar a sua marcação, ficando a contar a nova data-hora.

Não funcionais:
   • O código deve ser estruturado de forma orientada-aos-objectos.
   • As informações que necessitem de ser persistentes devem ser guardadas em ficheiros.
   • O formato dos ficheiros de entrada e saída deve ser compatível com o Excel.

(Plano)
A aplicação será desenvolvida em duas versões:
   -> Uma tradicional aplicação consola (tarefas 1 a 4).
   -> Um serviço web e um conjunto de páginas HTML estáticas simples que permitam aos
      utilizadores interagirem com o serviço (tarefas 5 e 6).

1. Configuração:
Definir o formato dos ficheiros de configuração, nomeadamente com os turnos e alunos inscritos.
Leitura dos ficheiros, validação do formato e carregamento da informação em estruturas de dados
adequadas.
Implementação de uma interface simples que permita receber os ficheiros de configuração.
Gravação dos dados em ficheiros próprios da aplicação (o formato pode/deve ser o mesmo do input),
para validação.

2. Marcações:
Implementar a recepção de marcações utilizando uma interface que deve ser o mais simples possivel.
Esta interface deve permitir inserir marcações individuais e em lote (através da indicação de um
ficheiro).
Estudar a API da biblioteca padrão da linguagem para data e hora e etiquetar as marcações.
Validar a marcação com os dados dos alunos inscritos e produzir uma mensagem de erro ou uma das
seguintes mensagens de sucesso:
   • Se for um aluno prioritário, indicar/confirmar o turno em que ficou colocado.
   • Senão, confirmar a recepção da marcação.
Os dados das marcações devem ser guardados em ficheiro, para permitirem a repetição do ciclo de
inscrição.
Carregar esse ficheiro numa estrutura de dados adequada e listar na consola para validação.

3. Estruturação Orientada-aos-Objectos:
Concepção do conjunto de classes da aplicação, seguindo os princípios e práticas que têm sido
leccionadas. É valorizada a utilização adequada de polimorfismo e padrões de desenho.
Descrição na forma de um diagrama de classes UML, incluindo as variáveis e funções membro de cada
classe.
Mover o código já desenvolvido para a estrutura de classes escolhida, fazendo as necessárias alterações.
O código deve compilar e executar tal como na fases anteriores.

4. Geração de turnos:
Definir o formato dos ficheiros com a constituição dos turnos.
Implementação do que falta das classes concebidas na fase anterior, incluindo o algoritmo de geração
dos turnos. Num programa orientado a objectos é normal que um algoritmo envolva (esteja distribuído
por) várias classes/objectos.
Descrição do algoritmo de geração dos turnos num diagrama de actividades. Experimentar a
importação/abertura do ficheiros gerados no Excel.

5. Serviço web e respectivos pedidos:
Estudo da tecnologia web utilizada para implementar o serviço, incluindo os principais aspectos do
protocolo HTTP.
Instalação da ferramenta XAMPP e configuração do servidor HTTP de acordo com a tecnologia web a
utilizar.

Definição dos pedidos HTTP que o serviço suportará:
   A. Recepção dos ficheiros de configuração
   B. Marcação de um aluno
   C. Upload de marcações em lote (ficheiro)
   D. Consulta de marcação anterior
   E. Geração dos turnos, escolhendo entre duas formas de resultado: página HTML ou download de
      ficheiro
   F. Eliminar ficheiros de dados

Implementação de um serviço que receba os referidos pedidos e forneça uma resposta de sucesso por
defeito. Teste do serviço utilizando uma ferramenta como o Postman.
Migração da parte lógica do código da aplicação consola para o serviço web e testes de validação
através dos ficheiros produzidos.

6. Cliente web e respostas do serviço
Estudo da linguagem HTML orientado para os elementos que permitam a construção de páginas simples
para as 3 fases do ciclo de utiliação da aplicação: configuração, marcações e geração de turnos.
Implementação das páginas de interacção com serviço web, nomeadamente gerando os pedidos HTTP
definidos na tarefa anterior.
Implementação das respostas do serviço aos pedidos definidos na tarefa anterior, produzindo uma
página HTML com o(s) resultado(s) do respectivo pedido. Pela sua importância, destacam-se as
seguintes respostas aos pedidos:
   B. de sucesso (e o turno ocupado no caso de aluno prioritário) ou insucesso da marcação
   D. com a marcação feita anteriormente e a opção de congelá-la ou alterá-la
   E. com a listagem dos turnos gerados ou download de ficheiro zip respectivo, consoante a opção
escolhida no pedido.

Avaliação:
O projecto será avaliado de acordo com três componentes:
   1. Cumprimento de requisitos
   2. Cumprimento das datas de entrega
   3. Qualidade do software, nomeadamente:
      a. classes devidamente encapsuladas
      b. dependências entre classes reduzidas
      c. distribuição coerente e equilibrada das funcionalidades, ou seja, respectivamente,
         funções com relações estreitas devem estar juntas e classes não devem ser demasiado
         grandes.