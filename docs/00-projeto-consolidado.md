# Sistema de Apoio ao ENADE · Grupo 1

Especificação de referência para a prototipação · versão 1.0

A plataforma reúne questões, gabaritos comentados, simulados, histórico de desempenho e discussão por questão. A gestão pode preparar e publicar provas para os alunos e acompanhar indicadores agregados.

| Perfil | Operações |
|---|---|
| Aluno | Cadastrar conta, consultar e resolver questões, realizar treinos e provas publicadas para seu curso, consultar o próprio desempenho e participar do fórum. |
| Gestor Acadêmico | Montar e publicar provas, administrar questões, elaborar comentários pedagógicos, consultar dados agregados de cursos autorizados, participar do fórum, moderar e gerenciar contas. |

Cada conta possui um perfil. O cadastro público atribui Aluno. Os dois perfis podem entrar, recuperar senha e participar do fórum. O papel institucional de alguém citado na elicitação não determina um perfil adicional na aplicação.

## Percursos do protótipo

| Início | Sequência | Referência |
|---|---|---|
| Login | Entrar → painel correspondente. No acesso público, criar conta de Aluno ou recuperar senha. | UC01, UC02, UC09 |
| Banco de questões | Filtrar → abrir questão → responder → conferir gabarito e explicação. | UC03, UC04, UC06 |
| Simulados | Abrir prova publicada para o curso ou configurar treino → responder → finalizar → rever gabarito. | UC05, UC06 |
| Meu desempenho | Ver tentativa recém-concluída, acertos por componente e histórico individual. | UC07 |
| Fórum | Abrir discussão da questão, publicar, responder ou denunciar. O gestor decide na fila de moderação. | UC08, UC13 |
| Gestão acadêmica | Abrir Provas, Questões e gabaritos, Desempenho do curso, Fórum e moderação ou Usuários. | UC08, UC10–UC15 |

**Percurso de apresentação.** O gestor monta “Revisão do Grupo 1” com três questões, salva o rascunho, revisa e publica. O aluno do curso abre essa prova em Simulados, acerta duas questões e deixa uma em branco. O resultado é 66,7%, com acesso ao gabarito, ao histórico e ao fórum da mesma questão.

## Regras que a interface deve representar

- Gabarito somente após responder a questão individual ou finalizar o simulado. Questões com peso igual, com as não respondidas contadas como incorretas.
- Simulados usam questões ativas. A Formação Geral pode ser compartilhada e o Conhecimento Específico respeita o curso. O histórico é preservado após desativação.
- Um rascunho é privado à gestão. Provas preparatórias publicadas aparecem para alunos do curso correspondente.
- O aluno vê seu desempenho individual. O gestor vê dados agregados e anonimizados em cursos autorizados, com no mínimo cinco alunos por agrupamento.
- Três denúncias de contas distintas ocultam a publicação até revisão do gestor.
- Cinco falhas consecutivas causam bloqueio temporário de login, com duração em aberto. Retomada de simulado em até 30 minutos, com respostas e tempo restante preservados. O comportamento do cronômetro durante a queda e o destino da tentativa após o prazo permanecem em definição.

## Especificação e diagramas

- [Visão e escopo](01-documento-de-visao.md) · [Partes interessadas](02-stakeholders.md) · [Elicitação](03-entrevistas.md)
- [Requisitos funcionais e não funcionais](04-requisitos.md) · [Regras de negócio](05-regras-de-negocio.md) · [Backlog](06-backlog-priorizado.md)
- [SRS completo](08-srs-sprint2.md) · [Casos de uso UC01–UC15](casos-de-uso/) · [Revisão de consistência](09-revisao-consistencia.md)
- [Modelagem UML](07-uml.md) com os diagramas de [casos de uso](diagramas/casos-de-uso.svg), [componentes](diagramas/componentes.svg) e [implantação](diagramas/implantacao.svg)
- [Mapa de telas](prototipos/mapa-telas-casos-de-uso.md) · [Wireframes](prototipos/wireframes/) · [Prompt atualizado](prototipos/prompt-stitch-sprint2.txt)

Os fluxos representam um produto acadêmico de demonstração. O aceite da prévia navegável deve ser registrado após testar as conexões. Os indicadores de uso da plataforma (RF24) seguem pendentes. A publicação de provas preparatórias é detalhada em RF25, RN19 e UC15.
