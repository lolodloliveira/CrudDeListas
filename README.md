# CRUD de Listas

Aplicação web para organizar tarefas individuais e trabalhos em grupo. Cada conta pode criar listas, definir prazos, dividir tarefas em checklists e compartilhar o trabalho com outras pessoas. A interface, inspirada no app Notas do iPhone, reúne as listas na barra lateral, as tarefas no centro e os detalhes da tarefa selecionada em um painel de edição.

**Versão 0.9.0** · Protótipo acadêmico · Node.js e Express · HTML, CSS e JavaScript · Persistência em JSON

[Executar localmente](#executar-localmente) · [Experimentar a demonstração](#experimentar-a-demonstração) · [Guia de uso](#guia-de-uso) · [Arquitetura e dados](#arquitetura-e-dados) · [Referência da API](#referência-da-api) · [Testes](#testes) · [Publicação](#publicação)

## Executar localmente

Use Git para clonar o repositório e Node.js com npm para executá-lo. O ambiente de referência para os comandos abaixo é o Node.js 24. O próprio Express serve a interface e a API na mesma porta. O protótipo funciona com o sistema de arquivos local e dispensa a configuração de um banco externo.

```bash
git clone https://github.com/lolodloliveira/CrudDeListas.git
cd CrudDeListas
npm ci
npm start
```

Abra [http://localhost:3000](http://localhost:3000). Para verificar apenas se o servidor está respondendo, acesse [http://localhost:3000/api/health](http://localhost:3000/api/health). A resposta esperada é `{"status":"ok"}`.

| Comando | Quando usar |
| --- | --- |
| `npm ci` | Instala as versões de dependências registradas no `package-lock.json`. |
| `npm start` | Inicia o servidor com `node src/server.js`. |
| `npm run dev` | Inicia o servidor em modo de observação. Alterações no código do servidor reiniciam o processo. |
| `npm test` | Executa os testes de integração da API. A própria suíte inicia um servidor temporário. |

### Alterar a porta

O servidor lê `PORT` do ambiente e usa `3000` por padrão. Por exemplo, para abrir a aplicação em `http://localhost:4000`, execute na raiz do projeto um dos comandos abaixo.

| Terminal | Comando |
| --- | --- |
| Bash ou Zsh | `PORT=4000 npm start` |
| PowerShell | Execute `$env:PORT = '4000'` e, em seguida, `npm start`. |

O script `npm start` lê as variáveis exportadas no terminal. O arquivo [`.env.example`](./.env.example) também documenta valores previstos para MongoDB e JWT. Copiar esse arquivo para `.env` por si só não altera a porta nem ativa essas integrações.

## Experimentar a demonstração

Na primeira operação que consulta o armazenamento, a aplicação cria uma conta de demonstração com duas listas, **Faculdade** e **Pessoal**. Para entrar nessa conta local, use `demo@demo.com` e a senha `demo123`. Quem preferir começar com uma área vazia pode selecionar **Cadastre-se** na tela inicial.

1. Abra **Faculdade**. Na base inicial, uma das três tarefas está concluída e a barra mostra **33%**. A tarefa **Entregar protótipo de Arquitetura** já está fixada e tem uma anotação.
2. Clique na linha dessa tarefa para expandir o checklist. Marque **Testar npm install** e observe o contador de itens passar de **1/3** para **2/3**. O progresso da lista continua em **33%**, porque ele conta tarefas inteiras.
3. Clique no lápis **Detalhes**, edite a anotação ou o prazo e selecione **Salvar alterações**. Use o controle ao lado da descrição da tarefa para marcar a própria tarefa como concluída. O progresso da lista passa para **67%**.
4. Na busca lateral, digite `Arroz`. A tarefa **Comprar mantimentos**, da lista **Pessoal**, aparece porque um dos itens do seu checklist contém essa palavra. Limpe a busca para voltar à lista.

## Guia de uso

### Listas, tarefas e progresso

| O que você quer fazer | Como fazer |
| --- | --- |
| Organizar um projeto | Clique em **Nova lista**, escreva o nome e escolha uma cor da paleta ou do seletor personalizado. Arraste uma lista na barra lateral para mudar sua posição. |
| Registrar uma tarefa | Selecione a lista, preencha **O que precisa ser feito?** e clique em **Adicionar**. A etiqueta é opcional. A nova tarefa começa como pendente. |
| Editar uma tarefa | Abra **Detalhes** no lápis. Você pode alterar a descrição, a etiqueta, o prazo, a anotação e o estado de conclusão. Confirme em **Salvar alterações**. |
| Dividir uma tarefa em etapas | Clique na linha ou na seta da tarefa. Digite cada etapa em **Adicionar item…**. Cada item pode ser marcado, desmarcado ou removido separadamente. |
| Escrever uma nota | No painel **Detalhes**, escreva em **Anotação**. A barra de formatação oferece título, subtítulo, corpo, negrito, itálico e lista com marcadores. |
| Destacar prioridades | Use o alfinete em **Detalhes** para fixar a tarefa no topo. Tarefas pendentes com prazo vencido recebem a indicação **Atrasada**. As que vencem na data atual exibem **Hoje**. |
| Ajustar a ordem das tarefas | Abra a lista, limpe a busca, escolha **Todas** no filtro de etiqueta e desative **Ocultar concluídas**. Recolha o checklist da tarefa que deseja arrastar. As fixadas aparecem primeiro. |
| Acompanhar o avanço | A barra mostra tarefas concluídas sobre o total da lista, mesmo com filtros ativos. O número ao lado de cada lista na barra lateral conta as tarefas pendentes. |

A escolha entre tema claro e escuro fica salva no navegador. Em telas estreitas, a barra lateral e o conteúdo passam para uma coluna e o painel de detalhes ocupa a tela inteira.

### Etiquetas, filtros e busca

- **Criar uma etiqueta.** Digite um nome ao criar ou editar uma tarefa. No primeiro uso, o sistema adiciona o nome ao catálogo da sua conta e atribui uma cor. Cada tarefa aceita uma etiqueta.
- **Gerenciar etiquetas.** Abra **Gerenciar etiquetas** para alterar a cor, renomear ou excluir. A renomeação e a exclusão atualizam as tarefas correspondentes nas listas de sua propriedade. Excluir a etiqueta conserva as tarefas.
- **Filtrar a lista aberta.** O seletor de etiqueta mostra os nomes usados naquela lista. Combine-o com **Ocultar concluídas** para ver, por exemplo, apenas as tarefas pendentes marcadas como `Estudo`.
- **Pesquisar em todas as listas.** A busca compara o termo com a descrição, o nome da etiqueta, o texto da anotação e os itens do checklist. Ela ignora diferenças de maiúsculas e minúsculas, inclui listas compartilhadas e identifica a lista de origem em cada resultado.

### Compartilhar uma lista

Na sua lista, clique em **Compartilhar**, digite o e-mail de uma conta já cadastrada na mesma instalação e selecione **Adicionar**. O acesso é concedido diretamente. Para experimentar com duas pessoas no mesmo computador, abra a segunda conta em uma janela privativa e recarregue a página para buscar a lista compartilhada e as edições mais recentes.

| Ação | Proprietário | Colaborador |
| --- | --- | --- |
| Ver a lista e editar tarefas, notas e checklists | Sim | Sim |
| Alterar o título ou a cor de uma lista existente pela API | Sim | Sim |
| Adicionar pessoas ou remover o acesso de um membro | Sim | Ação reservada ao proprietário |
| Usar a lixeira da lista | Exclui a lista e suas tarefas para todos | Sai da lista e preserva o conteúdo para os demais |

## Arquitetura e dados

O Express entrega os arquivos de `public/` e recebe as chamadas `fetch` do navegador. Ao adicionar um item de checklist, por exemplo, a interface envia o texto à rota da tarefa. O controller localiza a lista acessível e a tarefa, cria o item e chama o módulo de armazenamento. O servidor grava o JSON e devolve o item com seu ID. A interface usa essa resposta para atualizar o checklist.

| Parte do projeto | Onde ler | Responsabilidade |
| --- | --- | --- |
| Interface | [HTML](./public/index.html), [CSS](./public/css/style.css), [JavaScript](./public/js/app.js) | Formulários, temas, busca, filtros, edição e chamadas à API. As fontes Outfit são servidas a partir de `public/fonts/`. |
| Inicialização | [server.js](./src/server.js) e [app.js](./src/app.js) | Seleção da porta, arquivos estáticos, leitura de JSON, identificação da conta e registro das rotas. |
| Rotas | [src/routes/](./src/routes) | Mapeamento de método e caminho HTTP para a operação de autenticação, lista, tarefa ou etiqueta. |
| Controllers | [src/controllers/](./src/controllers) | Cadastro, regras de acesso às listas, validações de entrada, compartilhamento e atualizações de tarefas. |
| Persistência | [store.js](./src/store.js) | Criação da base de exemplo, geração de IDs e leitura e escrita de `data/db.json`. |
| Estrutura prevista para evolução | [Modelos](./src/models), [conexão com banco](./src/config/database.js) e [middleware JWT](./src/middlewares/auth.js) | Esboços para MongoDB/Mongoose e autenticação por token. O servidor da versão 0.9.0 usa o armazenamento JSON e a identificação descrita abaixo. |

Para acompanhar a implementação arquivo por arquivo, consulte o [Guia do código](./GUIA_DO_CODIGO.md).

### Como os dados são representados

A raiz de `data/db.json` contém três coleções, `usuarios`, `listas` e `etiquetas`. As tarefas ficam dentro da lista à qual pertencem, e os itens de checklist ficam dentro de cada tarefa.

| Registro | Campos relevantes | Relação com os demais |
| --- | --- | --- |
| Usuário | `id`, `nome`, `email`, `senha`, `criadoEm` | Possui listas e etiquetas. O campo `senha` armazena um hash SHA-256. Cadastro e login retornam apenas `id`, `nome` e `email`. |
| Lista | `id`, `usuarioId`, `colaboradores`, `titulo`, `cor_hex`, `criadaEm`, `tarefas` | `usuarioId` identifica o proprietário. `colaboradores` contém IDs das contas com acesso. |
| Tarefa | `id`, `descricao`, `status`, `prazo`, `etiqueta`, `fixada`, `anotacao`, `checklist`, `criadaEm` | `status` usa `pendente` ou `concluida` na interface. O prazo usa `AAAA-MM-DD` ou `null`. A anotação conserva a formatação em HTML. |
| Item de checklist | `id`, `texto`, `concluido` | Pertence a uma tarefa e controla sua própria conclusão com um valor booleano. |
| Etiqueta | `id`, `usuarioId`, `nome`, `cor` | A cor pertence ao catálogo da conta. A tarefa guarda o **nome** da etiqueta. |

O arquivo de dados fica fora do Git. Contas e tarefas permanecem disponíveis após reiniciar o servidor se `data/db.json` for preservado. O navegador guarda o perfil da conta e a preferência de tema no `localStorage`. As alterações nas listas são gravadas no servidor.

## Referência da API

A API usa o prefixo `/api`. Requisições com corpo usam JSON e o cabeçalho `Content-Type: application/json`. Para listas, tarefas, checklists e etiquetas, o cliente envia `X-Usuario-Id` com o `id` recebido no cadastro ou no login. Essa identificação é simplificada para a demonstração acadêmica. O servidor atual confia no ID informado pelo cliente. Uma implantação com dados reais requer autenticação de sessão verificada pelo servidor e armazenamento de senhas apropriado para produção.

### Serviço e contas

| Método | Caminho | Entrada | Resposta de sucesso |
| --- | --- | --- | --- |
| `GET` | `/api/health` | — | `200` com `{"status":"ok"}`. |
| `POST` | `/api/auth/cadastro` | `nome`, `email`, `senha` (mínimo de 4 caracteres) | `201` com `id`, `nome` e `email`. |
| `POST` | `/api/auth/login` | `email`, `senha` | `200` com `id`, `nome` e `email`. |

### Listas e compartilhamento

Os caminhos da tabela são relativos a `/api/listas`. Assim, `/:id` representa `/api/listas/:id`.

| Método | Caminho | Entrada | Resposta de sucesso |
| --- | --- | --- | --- |
| `GET` | `/` | — | `200`, listas próprias e compartilhadas, incluindo tarefas e checklists. Cada lista inclui `ehDono`, `dono` e `membros`. |
| `POST` | `/` | `titulo` obrigatório, `cor_hex` opcional | `201`, lista criada. A cor padrão é `#4F86C6`. |
| `PUT` | `/:id` | `titulo` e/ou `cor_hex` | `200`, lista atualizada. |
| `DELETE` | `/:id` | — | `204`, lista excluída pelo proprietário ou saída do colaborador. |
| `PATCH` | `/reordenar` | `{"ordem":["id1","id2"]}` | `200`, listas acessíveis na nova ordem. |
| `POST` | `/:id/compartilhar` | `email` de uma conta existente | `201`, lista com os membros atualizados. |
| `DELETE` | `/:id/compartilhar/:userId` | ID do colaborador no caminho | `200`, lista com o acesso removido. |

### Tarefas e checklists

Os caminhos abaixo são relativos a `/api/listas/:listaId/tarefas`. A leitura das tarefas é feita junto com `GET /api/listas`.

| Método | Caminho | Entrada | Resposta de sucesso |
| --- | --- | --- | --- |
| `POST` | `/` | `descricao` obrigatória, `etiqueta` e `prazo` opcionais | `201`, tarefa pendente com checklist vazio. |
| `PUT` | `/:tarefaId` | Um ou mais de `descricao`, `etiqueta`, `status`, `anotacao`, `prazo`, `fixada` | `200`, tarefa atualizada. Use `null` em `prazo` para limpar a data. |
| `PATCH` | `/:tarefaId/status` | — | `200`, tarefa com o estado alternado entre `pendente` e `concluida`. |
| `PATCH` | `/:tarefaId/fixar` | — | `200`, tarefa com o valor de `fixada` invertido. |
| `DELETE` | `/:tarefaId` | — | `204`, tarefa removida. |
| `PATCH` | `/reordenar` | `ordem` com os IDs das tarefas | `200`, tarefas da lista na nova ordem. |
| `POST` | `/:tarefaId/checklist` | `texto` obrigatório | `201`, item com `concluido: false`. |
| `PATCH` | `/:tarefaId/checklist/:itemId` | — | `200`, item com o estado de conclusão alternado. |
| `DELETE` | `/:tarefaId/checklist/:itemId` | — | `204`, sem corpo. |

### Etiquetas

| Método | Caminho | Entrada | Resposta de sucesso |
| --- | --- | --- | --- |
| `GET` | `/api/etiquetas` | — | `200`, catálogo de etiquetas da conta. |
| `PUT` | `/api/etiquetas/:id` | `nome` e/ou `cor` | `200`, etiqueta atualizada. |
| `DELETE` | `/api/etiquetas/:id` | — | `204`, etiqueta removida. |

O cadastro de uma etiqueta acontece ao atribuir um novo nome a uma tarefa. As respostas de erro dos controllers usam o formato `{"erro":"mensagem"}`. Casos comuns incluem `400` para campos obrigatórios ausentes, `401` para credenciais inválidas ou falta do cabeçalho de identificação, `404` para um recurso inexistente ou uma lista inacessível e `409` para e-mail já cadastrado ou compartilhamento repetido.

### Exemplo com curl

Com a aplicação rodando, execute os comandos em Bash, Zsh ou Git Bash. O primeiro autentica a conta de demonstração na base inicial. Ele retorna `{"id":"u1","nome":"Estudante Demo","email":"demo@demo.com"}`. O segundo usa esse `id` para consultar as listas. Para repetir com sua própria conta, substitua as credenciais e o ID pelos seus valores.

```bash
curl -sS http://localhost:3000/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"demo@demo.com","senha":"demo123"}'

curl -sS http://localhost:3000/api/listas \
  -H 'X-Usuario-Id: u1'
```

### Usar a coleção do Postman

1. Importe a [coleção do projeto](./docs/CRUDdeListas.postman_collection.json). Ela contém exemplos de autenticação, listas, tarefas e checklists.
2. Mantenha `base` em `http://localhost:3000` ou ajuste a porta para a da sua instalação.
3. Execute **Cadastro** ou **Login** e copie o `id` da resposta para `userId` nas variáveis da coleção.
4. Execute **Criar lista** e copie o ID retornado para `listaId`. Repita com **Criar tarefa** para obter `tarefaId` e com **Adicionar item** para obter `itemId`. As requisições seguintes reutilizam essas variáveis.

## Testes

```bash
npm test
```

A [suíte da API](./tests/api.test.js) usa `node:test`, `node:assert` e requisições HTTP reais contra o Express em uma porta atribuída automaticamente. Os sete testes cobrem os seguintes cenários.

| Cenário | Comportamento verificado |
| --- | --- |
| Cadastro e login | A conta recebe um ID e consegue entrar com a senha cadastrada. |
| Senha incorreta | O login retorna `401`. |
| Identificação ausente | A consulta às listas sem cabeçalho retorna `401`. |
| Ciclo de lista e tarefa | Cria uma lista e uma tarefa, conclui a tarefa, adiciona um item de checklist e exclui a tarefa. |
| Lista sem título | A tentativa de criação retorna `400`. |
| Separação entre contas | Uma segunda conta começa sem acesso à lista privada da primeira. |
| Compartilhamento | A lista passa a aparecer para o colaborador com `ehDono: false`. |

Os testes usam o mesmo `data/db.json` da aplicação e deixam os registros criados durante a execução. Para manter uma base de demonstração intacta, rode a suíte em uma cópia separada do projeto.

## Publicação

O serviço de hospedagem precisa executar Node.js, instalar as dependências e iniciar `npm start`. O processo aceita a porta fornecida em `PORT`. Para preservar as contas e listas entre implantações, o diretório `data/` precisa estar em armazenamento persistente. Em disco efêmero, a perda do arquivo faz a aplicação recriar apenas a base de demonstração no próximo acesso aos dados. O repositório inclui um [guia de publicação no Render](./docs/DEPLOY.md).

### Limites da versão e evolução prevista

- **Colaboração.** As contas compartilham a mesma lista no servidor. Para ver alterações feitas em outro navegador, recarregue a página. A versão atual não distribui atualizações em tempo real.
- **Persistência.** O módulo de armazenamento lê e regrava o arquivo JSON inteiro. A migração para MongoDB está prevista para substituir essa estratégia. Os modelos existentes servem de ponto de partida para a integração.
- **Prazos.** Os indicadores **Hoje** e **Atrasada** aparecem nas tarefas de cada lista. Uma visão reunindo as pendências por prazo entre listas está prevista como evolução.

## Equipe e contexto acadêmico

Projeto acadêmico da disciplina de **Engenharia de Software – Projeto e Desenvolvimento**, com foco em Arquitetura de Software. Desenvolvido por **Augusto Feltrin**, **Matheus Tresguerras**, **Lorenzo de Oliveira** e **Lucas Mendes**. A versão documentada demonstra a separação entre interface, rotas HTTP, regras de negócio e persistência em uma aplicação colaborativa.

O projeto é apresentado para uso acadêmico. O [package.json](./package.json) declara a licença MIT. O repositório não inclui um arquivo `LICENSE` separado.
