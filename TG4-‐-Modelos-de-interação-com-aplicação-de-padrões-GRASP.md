# Aplicação do GRASP 


## Criador 
Padrão: O Creator atribui a responsabilidade de criar objetos a uma classe que 
tenha uma forte associação com o novo objeto ou que tenha uma relação de 
agregação com ele. 

Aplicação: 
• O Controlador é o responsável por iniciar o processo de compra, criando 
objetos como o Evento e o ServicoPagamento. 
• O Controlador é o ponto central de coordenação, e ele cria instâncias de 
objetos como Evento e ServicoPagamento, que são necessários para o 
processo de compra.
 
Motivo: O Controlador orquestra o fluxo de compras, então é lógico que ele seja o 
responsável por criar objetos que gerenciem o processo, como eventos e o serviço 
de pagamento. Isso mantém o Controlador focado na coordenação e no fluxo do 
processo de compra, seguindo o princípio de "centralização" da lógica de 
controle. 


## 2. Especialista em Informação
Padrão: A responsabilidade por uma tarefa deve ser atribuída a uma classe que 
tenha a informação necessária para desempenhá-la. 
Aplicação: 
• O CatalogoEvento tem a responsabilidade de fornecer os detalhes dos 
eventos disponíveis. Ele é o "especialista" nas informações sobre os 
eventos. 
• O ServicoPagamento é o responsável por processar o pagamento, porque 
ele contém as informações necessárias para interagir com o sistema de 
pagamento. 

Motivo: O CatalogoEvento é a classe que contém os dados sobre os eventos, 
então é natural que ela forneça essas informações ao Controlador. Da mesma 
forma, o ServicoPagamento tem as informações sobre como realizar o 
pagamento, sendo responsável por processá-lo. 


## 3. Controlador 
Padrão: O Controlador é responsável por coordenar a interação entre os objetos e 
gerenciar o fluxo de controle do sistema. 
Aplicação: 

• O Controlador é o principal responsável por orquestrar o fluxo da compra 
de ingressos. Ele recebe as ações do Cliente por meio da TelaCompra e 
coordena as interações com outros objetos, como CatalogoEvento, 
Evento, ServicoPagamento, e NotaFiscalService. 

• O Controlador é o único que conhece o fluxo de interações entre esses 
objetos e toma decisões baseadas nas ações do Cliente. 
Motivo: O Controlador centraliza o processo e mantém o sistema organizado. Ele 
evita que outros objetos se sobrecarreguem com a responsabilidade de coordenar 
o fluxo de compra, delegando apenas tarefas específicas a outros objetos (como 
buscar eventos ou processar o pagamento). 


## 4. Baixo Acoplamento
Padrão: Esse padrão propõe que as classes e objetos devem ser independentes 
uns dos outros, minimizando a dependência direta entre eles. 
Aplicação: 

• O Controlador se comunica com objetos como TelaCompra, 
CatalogoEvento, Evento, ServicoPagamento e NotaFiscalService, mas 
de forma bem definida e com responsabilidades claras para cada um. 
• Cada objeto tem sua própria responsabilidade e os detalhes de 
implementação de cada um não são expostos a outros objetos. Por 
exemplo, a TelaCompra não precisa saber como o ServicoPagamento 
funciona; ela apenas interage com o Controlador. 
Motivo: Manter o baixo acoplamento é importante para garantir que o sistema seja 
flexível e fácil de manter. Caso seja necessário modificar um componente, como a 
TelaCompra, o impacto nas outras partes do sistema será mínimo. 


## 5. Alta Coesão
Padrão: Cada classe ou componente deve ser focado em uma única 
responsabilidade ou tarefa, garantindo que suas funcionalidades estejam bem 
relacionadas entre si. 
Aplicação: 
• O Controlador é coeso em sua função de orquestrar o processo de 
compra. Ele não assume outras responsabilidades, além de gerenciar o 
fluxo do processo. 
• O CatalogoEvento tem alta coesão porque sua única responsabilidade é 
fornecer informações sobre os eventos disponíveis. 
• O ServicoPagamento e o NotaFiscalService são altamente coesos em 
suas responsabilidades de processar o pagamento e gerar a nota fiscal, 
respectivamente. 

Motivo: A alta coesão ajuda a manter o código organizado e fácil de entender. 
Cada classe tem uma responsabilidade clara e isso facilita a manutenção e a 
evolução do sistema.

## 6. Polimorfismo 
Padrão: Esse padrão sugere que se uma ação ou operação pode ser executada de 
diferentes maneiras dependendo do tipo de objeto, ela deve ser delegada para que 
cada tipo de objeto saiba como executá-la. 
Aplicação: 

• Embora o polimorfismo não esteja diretamente representado em termos de 
subclasses ou métodos sobrescritos no seu diagrama de sequência, ele 
pode ser implicado quando você lida com as diferentes formas de 
pagamento (inteira, meia, professor). Dependendo do tipo de Entrada 
(como EntradaInteira, EntradaMeia, EntradaProfessor), o valor do 
ingresso será calculado de maneira diferente.

Motivo: O polimorfismo permite que o sistema lide com diferentes tipos de 
entrada de forma flexível e escalável, sem adicionar lógica complexa ao 
Controlador ou outras classes. 

## 7. Diagrama de Sequencia
![](https://github.com/Danibart54/Projeto-DS2-/blob/main/DiagramaSequencia.jpg?raw=true)
