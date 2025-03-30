1. Introdução

Este documento especifica os requisitos funcionais e não funcionais para um sistema de venda de ingressos, baseado nas regras de negócio e requisitos extraídos da imagem fornecida.

⸻

2. Requisitos Não Funcionais

Os requisitos não funcionais descrevem atributos de qualidade e desempenho do sistema:
	•	Tempo de resposta: O sistema deve responder a requisições em menos de 3 segundos.
	•	Segurança: O sistema deve seguir práticas recomendadas de segurança para proteção de dados dos usuários.
	•	Desempenho: O sistema deve manter um desempenho estável mesmo sob alta carga.
	•	Confiabilidade: Deve garantir alta disponibilidade e minimizar falhas.
	•	Usabilidade: A interface deve ser intuitiva e acessível para todos os usuários.

⸻

3. Requisitos Funcionais

Os requisitos funcionais definem as funcionalidades do sistema:

3.1. Autenticação e Cadastro
	•	O sistema deve permitir login via Google e Facebook.
	•	Deve haver uma área de login com opção de redefinir senha (esqueci minha senha).
	•	Deve haver uma aba de cadastro para novos usuários.

3.2. Funcionalidades Gerais
	•	O sistema deve incluir uma lupa de pesquisa para facilitar a busca por eventos e ingressos.
	•	Deve haver uma aba de filtro para refinar a busca por ingressos e eventos.
	•	O sistema deve contar com uma aba de notícias para divulgação de novidades e informações relevantes.
	•	Deve haver um botão de contatos para que os usuários possam entrar em contato com o suporte.

3.3. Regras de Negócio
	•	O sistema deve aplicar descontos para compradores, conforme as regras:
	•	Idosos: 50% (Meia-entrada)
	•	Estudantes: 50% (Meia-entrada)
	•	PCD: 50% (Meia-entrada)
	•	Bancos patrocinadores: 30%
	•	Cada evento pode definir o percentual de desconto com base no patrocinador master.
	•	O sistema deve aplicar descontos para compras de múltiplos ingressos:
	•	Compra de 2 ou mais ingressos: 10% de desconto.
	•	Cada evento pode definir sua própria política de descontos.

⸻

4. Considerações Finais

Este documento fornece um conjunto inicial de requisitos para o sistema. A modelagem mais detalhada pode incluir diagramas de caso de uso, fluxos de interação e protótipos de interface. Caso precise de ajustes ou detalhamentos, posso ajudar a refinar o documento.