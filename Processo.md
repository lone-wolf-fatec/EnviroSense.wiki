# DoR e DoD — EnviroSense

## DoR — Definition of Ready
### O que precisa estar pronto antes de começar uma tarefa

**Funcionalidade clara:** Sei exatamente o que a funcionalidade precisa fazer — por exemplo, antes de desenvolver os Alertas, já sei que precisa ter severidade, vínculo com estação e status ativo/resolvido.

**Banco de dados definido:** A estrutura da tabela no PostgreSQL está planejada — quais colunas, quais tipos e como se relaciona com as outras tabelas antes de escrever uma linha de código.

**Rota do backend planejada:** Sei qual endpoint vou criar, qual método HTTP vai usar (GET, POST, PUT, DELETE) e o que vai receber e retornar antes de abrir o controller.

**Frontend alinhado com o backend:** Sei quais dados o frontend vai precisar buscar e como o modal ou a tabela vai funcionar antes de começar a criar o componente React.

**Critério de conclusão definido:** Sei o que precisa estar funcionando para considerar a tarefa terminada — por exemplo, o botão Criar salva no banco e aparece na tabela sem precisar recarregar a página.

**Ambiente funcionando:** O backend está rodando, o banco está conectado e o frontend está acessível antes de começar — sem impedimentos técnicos que travem o desenvolvimento.

---

## DoD — Definition of Done
### O que precisa estar feito para considerar uma tarefa concluída

**Funciona no navegador:** A funcionalidade foi testada manualmente no site — criar, editar, deletar e listar funcionam sem erros visíveis no console do navegador.

**Salva no banco:** Os dados chegam ao PostgreSQL corretamente — verificado no pgAdmin ou pelo retorno da API.

**Backend protegido:** As rotas que exigem autenticação estão protegidas pelo JWT — um usuário não logado não consegue acessar e um usuário público não consegue executar ações de admin.

**CI passou:** O push foi feito para a branch main e o workflow do GitHub Actions ficou verde — build do frontend compilou e sintaxe do backend foi validada sem erros.

**Código no repositório:** O código está commitado no GitHub com mensagem clara no padrão `feat:`, `fix:` ou `refactor:` descrevendo o que foi feito.

**Sem quebrar o que já existia:** As funcionalidades anteriores continuam funcionando depois da nova entrega — Estações, Parâmetros, Alertas e Usuários foram verificados rapidamente após cada nova implementação.

**Documentação atualizada:** Se a funcionalidade afeta a infraestrutura ou o deploy, o Wiki do GitHub foi atualizado para refletir a mudança.