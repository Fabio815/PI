# Bike Fácil — Sistema de Ordens de Serviço

O **Bike Fácil** é um sistema desenvolvido como Projeto Integrador do curso de Análise e Desenvolvimento de Sistemas do **Instituto Federal de Santa Catarina — Campus Gaspar**. Seu objetivo é auxiliar oficinas e lojas de bicicletas na organização dos atendimentos, no cadastro de clientes e usuários, no controle de peças e no acompanhamento das Ordens de Serviço (OS).

## Documentação

Este README apresenta o manual do usuário em Markdown, com texto e capturas extraídos da documentação fornecida pelo projeto.

- [Consultar ou baixar o manual original em PDF](docs/Documentacao-Bike-Facil.pdf).
- As imagens estão versionadas em [`docs/imagens/`](docs/imagens/).
- **Última revisão indicada no PDF de origem:** junho de 2026.

> As telas e regras descritas a seguir correspondem ao manual de origem. A conversão para Markdown organiza o conteúdo para consulta no repositório e não representa uma nova validação funcional do sistema.

## Autores

- Fábio Mota Marques
- Gabrielle Duarte Rodrigues
- Isis Sarah Vieira Heuer

- **Instituição:** Instituto Federal de Santa Catarina — Campus Gaspar
- **Curso:** Análise e Desenvolvimento de Sistemas
- **Disciplina:** Projeto Integrador I

## Sumário

- [1. Introdução](#introducao)
- [2. Página inicial](#pagina-inicial)
- [3. Primeiro acesso](#primeiro-acesso)
- [4. Gerenciamento de usuários](#usuarios)
  - [4.1. Cadastro de usuários](#usuarios-cadastro)
  - [4.2. Modificação de usuário](#usuarios-edicao)
  - [4.3. Ativação e desativação de usuário](#usuarios-ativacao)
- [5. Gerenciamento de clientes](#clientes)
  - [5.1. Cadastro de cliente](#clientes-cadastro)
  - [5.2. Modificação de cliente](#clientes-edicao)
  - [5.3. Ativação e desativação de cliente](#clientes-ativacao)
- [6. Gerenciamento de Ordens de Serviço](#ordens-de-servico)
  - [6.1. Cadastro de OS](#os-cadastro)
  - [6.2. Peças e fechamento da OS](#os-pecas)
  - [6.3. Visão geral do formulário](#os-formulario)
  - [6.4. Visualizar OS](#os-visualizar)
  - [6.5. Editar OS](#os-editar)
  - [6.6. Histórico da OS](#os-historico)
  - [6.7. Comentários da OS](#os-comentarios)
  - [6.8. Alterar situação](#os-situacao)
  - [6.9. Alterar responsável](#os-responsavel)
  - [6.10. Relatório de OS](#os-relatorio)
- [7. Estoque](#estoque)
- [8. Recuperação de senha](#recuperacao-senha)

<a id="introducao"></a>
## 1. Introdução

O Bike Fácil permite cadastrar clientes, produtos e usuários, além de emitir Ordens de Serviço para controlar as manutenções realizadas e as peças utilizadas em cada atendimento.

O sistema possui controle de acesso por nível de usuário. O **administrador** tem acesso completo às funcionalidades, enquanto o **funcionário** realiza as operações autorizadas para seu perfil, sem alterar informações administrativas.

<a id="pagina-inicial"></a>
## 2. Página inicial

Após realizar o login, o usuário é direcionado à tela inicial, onde estão disponíveis os módulos de navegação.

Na versão apresentada no manual, o sistema é executado em ambiente local (`localhost`), para desenvolvimento e demonstração.

![Página inicial do Bike Fácil com os módulos de navegação](docs/imagens/pagina-inicial.png)

<a id="primeiro-acesso"></a>
## 3. Primeiro acesso

Na tela de **Login**, informe o endereço de e-mail e a senha cadastrados previamente pelo administrador.

1. Preencha o campo **E-mail** com o endereço cadastrado no sistema.
2. Preencha o campo **Senha** com sua senha de acesso.
3. Clique em **Enviar**.
4. Se as credenciais estiverem corretas, o sistema abrirá a página inicial.

![Tela de login do Bike Fácil](docs/imagens/login.png)

<a id="usuarios"></a>
## 4. Gerenciamento de usuários

O módulo **Usuários** permite visualizar os perfis cadastrados e suas situações de acesso. A listagem apresenta nome, e-mail, telefone, perfil e situação do cadastro, que pode estar ativo ou inativo.

![Listagem de usuários cadastrados](docs/imagens/usuarios-listagem.png)

<a id="usuarios-cadastro"></a>
### 4.1. Cadastro de usuários

O cadastro de usuários é uma funcionalidade exclusiva do **administrador**.

1. Selecione **Usuários** no menu lateral.
2. Clique em **Adicionar (+)**.
3. Preencha o nome, e-mail, telefone e senha.
4. Selecione o perfil: **Funcionário** ou **Administrador**.
5. Clique em **Cadastrar** para concluir o registro.

![Formulário de cadastro de usuário](docs/imagens/usuarios-cadastro.png)

<a id="usuarios-edicao"></a>
### 4.2. Modificação de usuário

Os dados dos colaboradores podem ser alterados diretamente na listagem, sem abrir uma nova janela.

1. Localize o usuário e clique no registro para selecioná-lo.
2. Dê um duplo clique no campo que deseja modificar.
3. Altere o conteúdo diretamente na tabela.
4. Pressione **Enter** ou clique fora da linha para que as informações sejam atualizadas e salvas automaticamente.

![Seleção de usuário na tabela](docs/imagens/usuarios-selecao.png)

![Campo de usuário disponível para edição direta](docs/imagens/usuarios-edicao.png)

<a id="usuarios-ativacao"></a>
### 4.3. Ativação e desativação de usuário

O administrador pode alterar a situação de acesso pela coluna **Ativo**, bloqueando o acesso de um colaborador sem excluir seu histórico do banco de dados.

Para desativar um usuário:

1. Localize o registro na listagem.
2. Posicione o cursor sobre a caixa de seleção da coluna **Ativo**. O sistema exibirá a indicação **Inativar**.
3. Clique uma vez. A caixa será desmarcada e aparecerá a confirmação **Realmente inativar?**.
4. Confirme com um novo clique, conforme a indicação exibida.

![Indicações e confirmação de inativação de cadastro](docs/imagens/confirmacao-inativacao.png)

Após a desativação, o usuário é ocultado da listagem principal. Para consultar os usuários desativados ou reativá-los, utilize o filtro de desativados disponível na tela.

<a id="clientes"></a>
## 5. Gerenciamento de clientes

Selecione **Cadastro de Clientes** no menu lateral. A tela apresenta a relação de clientes, incluindo nome, telefone e endereço.

![Tela de cadastro e listagem de clientes](docs/imagens/clientes-listagem.png)

<a id="clientes-cadastro"></a>
### 5.1. Cadastro de cliente

1. Clique em **Adicionar (+)** na parte superior da tela.
2. Preencha os campos apresentados: **Nome**, **Telefone**, **Rua**, **Número**, **Logradouro** e **Complemento**.
3. Após informar os dados obrigatórios, clique em **Salvar**.

![Formulário de cadastro de cliente](docs/imagens/clientes-cadastro.png)

<a id="clientes-edicao"></a>
### 5.2. Modificação de cliente

Localize o cliente e dê um duplo clique no registro desejado. Os dados ficam disponíveis para edição diretamente na tabela, sem abrir outra janela. Após a alteração, as informações são atualizadas automaticamente no banco de dados.

![Edição direta dos dados de um cliente](docs/imagens/clientes-edicao.png)

<a id="clientes-ativacao"></a>
### 5.3. Ativação e desativação de cliente

Administradores e funcionários podem alterar a situação do cliente pela coluna **Ativo**, sem excluir seu histórico de compras ou Ordens de Serviço.

1. Posicione o cursor sobre a caixa de seleção do cliente para visualizar **Inativar**.
2. Clique uma vez para exibir **Realmente inativar?**.
3. Confirme a ação para inativar o cadastro.

![Confirmação de inativação utilizada nos cadastros](docs/imagens/confirmacao-inativacao.png)

<a id="ordens-de-servico"></a>
## 6. Gerenciamento de Ordens de Serviço

O módulo de OS permite registrar e acompanhar os serviços e manutenções realizados na oficina. Para acessá-lo, selecione **Cadastro de OS** no menu lateral.

A listagem apresenta informações como data de criação, cliente, valor total, situação e data de finalização. A coluna **Situação** utiliza cores para facilitar a identificação da etapa do atendimento.

![Listagem de Ordens de Serviço e suas situações](docs/imagens/os-listagem.png)

| Situação | Significado |
| --- | --- |
| Pendente | Atendimento aberto, aguardando início ou aprovação do cliente. |
| Em Andamento | Bicicleta na oficina, em manutenção. |
| Concluído | Serviço finalizado e entregue ao cliente. |
| Cancelado | Serviço reprovado pelo cliente ou cancelado pela loja. |

<a id="os-cadastro"></a>
### 6.1. Cadastro de OS

Clique em **Adicionar (+)** na tela de OS. O primeiro passo é identificar o cliente.

- **Busca por telefone:** ao digitar ou selecionar o número de celular, o sistema preenche automaticamente o nome do cliente com os dados cadastrados.
- **Cadastro rápido:** se o telefone não for encontrado, utilize o ícone **Adicionar Cliente**, representado por um usuário com o símbolo **+**, ao lado do nome. O novo cliente pode ser cadastrado sem sair do atendimento.

![Identificação do cliente e dados iniciais da OS](docs/imagens/os-identificacao-cliente.png)

Em seguida, preencha os dados da bicicleta e do serviço:

| Campo | Informação |
| --- | --- |
| Modelo/Marca | Modelo e marca da bicicleta. |
| Cor | Característica visual para identificar a bicicleta na oficina. |
| Mão de obra | Valor cobrado pelo serviço mecânico. |

<a id="os-pecas"></a>
### 6.2. Peças e fechamento da OS

A segunda parte do formulário reúne os componentes utilizados na manutenção e o fechamento do orçamento.

![Inclusão de peças, observações e orçamento da OS](docs/imagens/os-pecas-orcamento.png)

- **Adicionar peças:** utilize o botão **Adicionar (+)** acima da tabela de peças. A listagem apresenta código, nome da peça, quantidade (**Qtd**) e valor unitário.
- **Remover peças:** clique em **X (Remover)** na linha do item incluído incorretamente.
- **Observações:** registre o problema relatado pelo cliente ou as anotações técnicas do mecânico.
- **Orçamento:** confira a soma automática da mão de obra com as peças utilizadas.

Clique em **Cadastrar** para gravar a OS ou em **Cancelar** para descartar as informações inseridas.

<a id="os-formulario"></a>
### 6.3. Visão geral do formulário

O formulário reúne os dados do atendimento em uma única tela, permitindo revisar as informações antes de salvar.

![Visão completa do formulário de Ordem de Serviço](docs/imagens/os-formulario-completo.png)

O preenchimento está organizado em quatro blocos:

1. **Identificação:** vínculo do cliente pelo telefone e atalho para novos cadastros.
2. **Dados do veículo e serviço:** modelo, marca, cor e valor da mão de obra.
3. **Grade de produtos:** peças associadas à manutenção, com inclusão e remoção de itens.
4. **Fechamento:** observações, orçamento e botões **Cadastrar** e **Cancelar**.

<a id="os-visualizar"></a>
### 6.4. Visualizar OS

A opção **Visualizar OS** abre os dados do atendimento em modo de consulta, sem permitir alterações.

1. Localize a OS na listagem.
2. Clique no ícone de visualização correspondente ao registro.
3. Confira os dados na janela aberta.
4. Clique em **Sair** ou no **X** para retornar à listagem.

![Janela de visualização da OS em modo somente leitura](docs/imagens/os-visualizacao.png)

A janela apresenta os dados do cliente e de contato, modelo/marca e cor da bicicleta, responsável, situação, peças com quantidade e valor unitário, mão de obra, orçamento total e observações.

Todos os usuários com acesso ao módulo de OS podem consultar os registros, incluindo funcionários com permissão apenas de leitura. Para corrigir informações, utilize **Editar OS**.

<a id="os-editar"></a>
### 6.5. Editar OS

1. Localize a OS na listagem.
2. Clique no ícone de edição, representado por um lápis.
3. No formulário preenchido com os dados existentes, altere as informações necessárias.
4. Clique em **Cadastrar** para gravar ou em **Cancelar** para manter os dados anteriores.

![Acesso à edição de uma OS na listagem](docs/imagens/os-acesso-edicao.png)

Podem ser alterados os dados do cliente, as características da bicicleta, a mão de obra, a relação de peças e as observações. O orçamento é recalculado automaticamente conforme a mão de obra e as peças utilizadas.

**Regras descritas no manual:**

- Administradores podem editar OS de outros colaboradores.
- O funcionário edita apenas as OS pelas quais é responsável.
- Uma OS com situação **Concluído** fica bloqueada para edição, preservando o histórico e os valores do atendimento.
- As alterações são registradas automaticamente no histórico, com data, usuário e valores anterior e novo.

<a id="os-historico"></a>
### 6.6. Histórico da OS

O histórico funciona como uma trilha de auditoria, mostrando o que foi alterado, por quem e em qual momento.

1. Localize a OS na listagem.
2. Clique no ícone de histórico correspondente.
3. Consulte a janela **Histórico da OS**.

![Histórico da OS com eventos e informações anteriores e novas](docs/imagens/os-historico.png)

| Coluna | Informação |
| --- | --- |
| Data | Dia e hora da movimentação. |
| Evento | Classificação da ação, como criação, atribuição ou cancelamento. |
| Descrição | Explicação legível da movimentação. |
| Usuário | Usuário que realizou a alteração. |
| De | Informação anterior. |
| Para | Nova informação gravada. |
| Responsável alteração | Responsável definido no momento da ação. |

As colunas **De** e **Para** permitem comparar o estado anterior e o novo valor sem consultar versões antigas do registro.

**Recursos de consulta descritos no manual:** filtros por evento, período (**De** e **Até**) e usuário; campo de busca; paginação; e botão **Imprimir**, para gerar uma versão do histórico para arquivo ou documentação do atendimento.

Os registros são gerados automaticamente e não podem ser editados nem excluídos manualmente. Conforme o manual, o acesso ao histórico é permitido ao responsável pela OS e aos administradores.

<a id="os-comentarios"></a>
### 6.7. Comentários da OS

Os comentários registram anotações ao longo do atendimento e apoiam a comunicação entre atendimento, mecânico e administração.

Diferentemente do campo **Observações**, que integra o cadastro da OS, os comentários acompanham a evolução do serviço e podem ser adicionados ao longo do atendimento.

1. Localize a OS na listagem.
2. Clique no ícone de comentários.
3. Consulte a janela **Comentários da OS**.

![Janela de comentários da OS](docs/imagens/os-comentarios.png)

A tabela apresenta comentário, autor, data e hora de criação, indicação de edição e a coluna **Ação**, com o ícone de lápis para corrigir um comentário.

**Para adicionar:** digite o texto em **Novo comentário**, com até **4.000 caracteres**, e clique em **Enviar**. Use **Cancelar** para descartar o texto.

**Para editar:** clique no lápis do comentário, altere o conteúdo e confirme a atualização.

Os comentários não alteram os dados da OS, o valor da mão de obra, as peças ou o orçamento. Conforme o manual, o responsável pela OS e os administradores podem visualizar e cadastrar comentários.

<a id="os-situacao"></a>
### 6.8. Alterar situação

1. Localize a OS na listagem.
2. Clique no ícone de alteração de situação.
3. Na janela **Alterar situação da OS**, selecione a nova opção no campo **Situação**.
4. Confirme a alteração.

![Formulário para alterar a situação da OS](docs/imagens/os-alterar-situacao.png)

As situações disponíveis são **Pendente**, **Em Andamento**, **Concluído** e **Cancelado**.

Administradores podem alterar a situação de qualquer OS; funcionários alteram apenas as OS pelas quais são responsáveis. Conforme o manual, uma OS concluída fica bloqueada para edição. Toda mudança de situação é registrada no histórico, com o valor anterior e o novo.

<a id="os-responsavel"></a>
### 6.9. Alterar responsável

A troca de responsável transfere o atendimento para outro colaborador, preservando o histórico e os dados já registrados.

1. Localize a OS na listagem.
2. Clique no ícone de alteração de responsável.
3. Na janela **Atribuir responsável**, selecione o usuário no campo **Responsável**.
4. Confirme a alteração.

![Janela para atribuir um responsável à OS](docs/imagens/os-alterar-responsavel.png)

Somente usuários com perfil **Administrador** podem alterar o responsável de uma OS.

Após a troca, o novo responsável passa a acessar o histórico e os comentários e a editar a OS, desde que ela não esteja concluída. O responsável anterior deixa de ter essas permissões, mantendo o acesso de consulta conforme seu perfil.

A transferência é registrada no histórico como evento de atribuição, com responsável anterior, novo responsável, usuário que realizou a ação e data.

<a id="os-relatorio"></a>
### 6.10. Relatório de OS

O relatório reúne uma tabela detalhada e gráficos para analisar a demanda e os atendimentos da oficina.

1. No módulo de OS, clique no ícone de relatório.
2. Consulte a janela **Relatório de ordens de serviço**.
3. Ao terminar, clique em **Fechar**.

![Relatório de OS com tabela e gráficos por situação e por dia](docs/imagens/os-relatorio-graficos.png)

A grade apresenta número da OS, emissão, finalização, cliente, responsável, situação, status de registro ativo e valor total. Os controles de paginação informam a quantidade de registros exibidos.

**Gráficos disponíveis:**

- **Ordens por situação:** gráfico de barras com a quantidade de OS em cada etapa, utilizando as cores correspondentes às situações.
- **Emissões por dia:** gráfico de linhas com a quantidade de OS abertas por data de emissão.

O recurso **Ver dados do gráfico** abre uma tabela com os números utilizados na visualização.

O relatório ajuda a acompanhar a carga de trabalho dos colaboradores, verificar serviços pendentes, consultar os valores totais dos atendimentos por período e apoiar decisões administrativas.

<a id="estoque"></a>
## 7. Estoque

Selecione **Estoque** no menu lateral para consultar as peças e componentes disponíveis para utilização nas OS.

![Listagem de peças no estoque](docs/imagens/estoque.png)

| Coluna | Informação |
| --- | --- |
| Id | Identificador numérico do produto. |
| Nome da peça | Descrição comercial do componente. |
| Quantidade | Saldo de peças apresentado pelo sistema. |
| Preço | Valor unitário de venda. |
| Ativo | Indicador de que o item está habilitado para uso nos orçamentos. |

<a id="recuperacao-senha"></a>
## 8. Recuperação de senha

Se esquecer a senha, utilize o fluxo de recuperação disponível na tela de login.

1. Clique em **Recuperar senha**.
2. Informe o e-mail cadastrado no campo indicado.
3. Clique em **Enviar**.
4. Aguarde o e-mail com o link para redefinir a senha.

![Formulário de recuperação de senha](docs/imagens/recuperacao-senha.png)

---

O [PDF original](docs/Documentacao-Bike-Facil.pdf) foi preservado para consulta. As imagens deste README foram extraídas do próprio documento, sem substituir o manual anterior existente no repositório.
