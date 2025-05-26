![](https://github.com/Danibart54/Projeto-DS2-/blob/d6fbb25d07fc2de4d533a086e1d1350150985ffa/diagramaComponentes.png)

* LojaVirtual é a interface principal onde o usuário inicia a navegação e interações com o sistema. Ela depende do componente ClienteApp para que o usuário acesse funcionalidades específicas da aplicação.

* ClienteApp é utilizado pelos usuários para navegar e visualizar eventos. Ele depende do CatálogoEventos, que fornece os eventos disponíveis.

* CatálogoEventos é responsável por fornecer a listagem dos eventos disponíveis no sistema. Para isso, depende do GerenciadorEventos, que gerencia as informações dos eventos cadastrados.

* GerenciadorEventos centraliza o controle e atualização dos dados dos eventos. Para desempenhar suas funções, é necessário acesso ao SGBD, onde os dados são armazenados.

* SGBD é o Sistema de Gerenciamento de Banco de Dados que armazena todos os dados utilizados pelo sistema, como eventos, vendas e informações de pagamento.

* GerenciadorVendas é o componente responsável por processar as transações comerciais relacionadas às compras feitas pelos usuários. Ele depende diretamente do acesso ao SGBD para consultar e registrar as vendas realizadas.

* Pagamento é responsável por processar os dados de pagamento das compras. Para isso, depende do componente GerenciadorVendas, que envia as informações necessárias para concluir a transação.