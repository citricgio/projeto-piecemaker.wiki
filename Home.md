### Seja bem-vindo(a) à Wiki do projeto de Desenvolvimento de Sistemas II!
### Projeto: PieceMaker

* Alunos: Giovanna Micher Santana, Gustavo Augusto Alves Pivatto, Isabela Abreu Comelli, Lucas Gargalhone Antunes Correa e Pedro Henrique Wege Barbosa.
* TIA: 32222688, 32223935, 32212161, 32221924 e 32213387.
* E-mail: 32222688@mackenzista.com.br, 32223935@mackenzista.com.br, 32212161@mackenzista.com.br, 32221924@mackenzista.com.br e 32213387@mackenzista.com.br

### Cenário de negócio/Concepção:
1. O problema ou oportunidade percebida;

A oportunidade percebida foi a dificuldade de encontrar uma empresa de móveis planejados com o melhor orçamento e qualidade de produto, sem sair de casa.

2. A razão ou justificativa para esta demanda;

No cenário atual, o cliente precisa procurar cada empresa disponível no mercado de móveis planejados para negociar e chegar a um acordo. Isso exige tempo e possivelmente deslocamento, com o nosso serviço, o cliente pode receber propostas de acordo com sua necessidade diretamente por uma plataforma, sem sair de casa.

3. A descrição sucinta do produto de software que será produzido;

O software consiste de um aplicativo que clientes e empresas de móveis planejados se cadastram. O cliente pode realizar uma publicação descrevendo sua necessidade de móvel planejado, por exemplo: “necessito de um projeto contendo armários suspensos, guarda-roupa com portas de correr e mesa, todos de cor branca, para um quarto 3mx3m”. Com isso, as empresas fornecem propostas com modelos de design e orçamentos de maneira privada para que apenas o cliente tenha acesso. 
Dessa forma, cada empresa não consegue analisar as propostas enviadas pelos seus concorrentes. Assim, o cliente escolhe a opção que lhe é agradável, considerando critérios financeiros e de qualidade, e fecha um negócio. Além disso, as empresas podem publicar pedidos realizados anteriormente para que os clientes possam conhecer melhor os serviços fornecidos e eventualmente efetuar uma compra.

4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto;

Os principais clientes para o sistema vão desde de pessoas que estão planejando e construindo sua casa, até pessoas que só querem reformar seus cômodos com móveis específicos.

5. Identifique os principais critérios de qualidade para o produto.

Rapidez, segurança (tanto para os usuários quanto para as empresas), usabilidade e confiabilidade.

### Modelo de Caso de Uso:
1. Identificar casos de uso de negócio por ator(cumprir metas do usuário);

O ator Cliente deve:
* Poder se cadastrar e logar no sistema;
* Poder criar uma publicação para requisitar um móvel;
* Aceitar orçamentos e designs propostos pelas empresas;
* Comunicar por chat com as empresas.

O ator Empresa deve:
* Poder se cadastrar e logar no sistema da mesma forma que o cliente;
* Visualizar os pedidos publicados pelos clientes;
* Enviar orçamentos para os clientes de acordo com o projeto;
* Criar publicações demonstrativas (de móveis criados anteriormente para o cliente conhecer melhor a qualidade).

2. Descrever os casos de uso de forma resumida;

* Poder se cadastrar e logar no sistema: para poder utilizar o sistema, o usuário deve se cadastrar no sistema com suas credenciais e escolher que tipo de conta deseja, Cliente ou Empresa. 

* Poder criar uma publicação para requisitar um móvel: o cliente deve explicar sua necessidade em forma de uma publicação, incluindo informações como tamanho, cor, material e orçamento limite.

* Aceitar orçamentos e designs propostos pelas empresas: o usuário vai ter uma aba de propostas enviadas pelas empresas. Dessa aba, o usuário vai conseguir visualizar todas as propostas enviadas pelas empresas, de acordo com a publicação criada pelo usuário;

* Comunicar por chat com as empresas: o usuário pode acessar a aba de chat para iniciar ou continuar uma conversação com empresas para facilitar na hora de chegar a um acordo.

* Visualizar os pedidos publicados pelos clientes: a empresa vai ter uma aba onde vai poder visualizar os pedidos dos clientes, assim pode escolher para qual pedido enviará uma proposta.

* Enviar orçamentos para os clientes de acordo com o projeto: a empresa pode realizar um design baseado no pedido do cliente, estipular um valor para o projeto e enviar na aba de propostas de acordo com a publicação criada pelo usuário.

* Criar publicações demonstrativas (de móveis criados anteriormente para o cliente conhecer melhor a qualidade): a empresa tem a possibilidade de publicar pedidos já concluídos em seu perfil, para que os clientes tenham conhecimento sobre o padrão de qualidade da empresa.

3. Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;
https://docs.google.com/spreadsheets/d/14KUWxSe5c-YaqwYq4akYFOQjmokg8KOYuzmnVjbA_wU/edit?usp=sharing

4. Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1.
![Diagrama de caso de uso - PieceMaker](https://user-images.githubusercontent.com/111765178/221439790-42cf2d70-0509-4101-aa6e-0799f71f626f.png)

### Modelo de Domínio:

1. Realize a modelagem de domínio para o projeto;
![Diagrama de Projeto DS (2)](https://user-images.githubusercontent.com/111765178/224580423-9245e894-0c71-444e-a36d-e5b794ef8bd0.png)

3. Descreva como a modelagem foi realizada. Por exemplo, quais partes foram definidas usando padrões de análise e quais modificações foram realizadas; quais partes foram descritas tendo como base os casos de uso, etc.;

Para modelar esse diagrama de domínio, utilizamos o padrão de análise do E-commerce (Carrinho de compras). As partes definidas utilizando esse padrão foram: Perfil, Orçamento, Pedido e Cliente. Introduzimos nesse diagrama a "Publicação", na qual as empresas podem postar na plataforma seus móveis para os clientes verem, mudamos o nome da classe "Fatura" para "Orçamento" e a classe "Empresa" também foi adicionada. Todas as partes foram descritas tendo como base os casos de uso, exceto o caso de "Comunicar por chat", que não foi representado no diagrama.

### Prototipação:

1. Na Wiki do projeto apresentem imagens das telas e descrevam quais seus principais elementos e os seus objetivos. Vocês podem enviar o link interativo do protótipo.

A primeira tela se refere ao login e cadastro, nela o usuário (cliente ou empresa) pode se autenticar na plataforma. Em seguida, o usuário tem acesso à homepage que consta a timeline com publicações de empresas, podendo curtir, comentar ou salvar as publicações. Há também o chat, que o cliente utiliza para conversar com as empresas e vice-versa. No recurso inferior central do app, o usuário pode criar uma publicação, sendo um pedido (no caso do cliente) ou uma publicação demonstrativa (no caso da empresa). Em seguida, o cliente tem acesso às propostas das empresas, podendo aceitar alguma de seu interesse ou recusar. Por fim, há a tela com o perfil do usuário, em que ele pode editar suas informações e visualizar suas publicações.

Link interativo do protótipo: https://www.figma.com/proto/VnJaysTcPtjBHRgD5vQ6m1/Projeto-PieceMaker?node-id=4%3A325&scaling=min-zoom&page-id=0%3A1&starting-point-node-id=4%3A325

![Projeto PieceMaker](https://user-images.githubusercontent.com/111765178/224584493-4825f9c3-3782-448c-bba0-63ae92ffa0c9.png)

### TG3 - Levantamento e especificação de requisitos
https://docs.google.com/document/d/1Haaa3cJxHq-_sVXgfMnXWeL-2KTH-RcmLFLfG4W0cxA/edit?usp=sharing

### TG4 - Modelos de interação com aplicação de padrões GRASP
https://docs.google.com/document/d/1phTAetouJ2Qpk7-b32_s5Ds0pn5b3Dw4c5r-wT2bFnk/edit?usp=sharing 

### TG5 - Modularização - Diagrama de componentes
![Diagrama de componentes PieceMaker](https://github.com/citricgio/projeto-piecemaker/assets/111765178/07746fbf-0b80-4113-9331-fb17c625fa79)
Descreva o motivo de um componente estar conectado a outro.
1. O componente SGBD possui relação com Autenticador, pois ele provê os dados necessários de login e cadastro para que o autenticador possa reconhecer e confirmá-los.
2. O componente SGBD provê ao componente GerenciadorPublicação os dados necessários para gerar as publicações dos usuários.
3. O componente GerenciadorPublicação irá prover as informações iniciais para que o componente  GerenciadorPropostas e GerenciadorPedidos realizem suas funções posteriormente, já que propostas e pedidos também são publicações. 
4. O motivo do componente GerenciadorPublicação estar conectado com o componente InterfacePieceMaker é porque a interface inicial irá mostrar as publicações para o usuário assim que ele abrir o aplicativo, logo ele deve ter acesso aos métodos que o GerenciadorPublicação contém.
5. O componente GerenciadorPropostas se relaciona com o componente GerenciamentoVenda, pois à partir de uma proposta uma empresa pode efetuar uma venda com o cliente. Além disso, GerenciamentoVenda requer os dados do componente Pagamento para efetuar uma venda

### TG6 – Descrição da arquitetura do sistema
![TG6](https://github.com/citricgio/projeto-piecemaker/assets/111765178/9fdbaa26-9bbc-4f63-8b0e-8e7986e3d490)
