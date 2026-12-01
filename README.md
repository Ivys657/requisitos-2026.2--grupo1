
# Sistema de Apoio ao ENADE

**Disciplina:** Requisitos e Modelagem de Sistemas  
**Semestre:** 2026.2  
**Grupo:** 1  
**Instituição:** Universidade de Fortaleza (UNIFOR)

Consulte o [documento consolidado do projeto](docs/00-projeto-consolidado.md).

## Sobre o Projeto

O projeto tem como objetivo especificar um Sistema de Apoio ao ENADE, oferecendo recursos para auxiliar alunos na preparação para o exame.

Entre as funcionalidades propostas estão:

- Consulta e filtragem de questões anteriores;
- Realização de simulados cronometrados;
- Visualização de gabaritos comentados;
- Acompanhamento do desempenho;
- Fórum de discussão de questões;
- Gestão de provas preparatórias, questões, usuários e moderação.

## Sprint 1 — Milestone M1

**Período:** 20/10/2026 a 02/11/2026

A primeira sprint contempla a elicitação de requisitos, a definição das funcionalidades e a modelagem UML inicial.

**Perfis do sistema:** Aluno e Gestor Acadêmico. A gestão reúne provas preparatórias, questões, comentários pedagógicos, desempenho agregado dos cursos autorizados, fórum e moderação e gestão de contas. Consulte o [SRS](docs/08-srs-sprint2.md#22-perfis-de-usuários).

**Elicitação exploratória:** foi documentada uma simulação de entrevista com o perfil de professor da área de TI, utilizada para levantar hipóteses de necessidades e relacioná-las aos requisitos do projeto. A validação com stakeholders reais permanece pendente.

### Documentação

| Documento | Acesso |
|-----------|--------|
| Documento de Visão | [Visualizar](docs/01-documento-de-visao.md) |
| Stakeholders | [Visualizar](docs/02-stakeholders.md) |
| Entrevistas | [Visualizar](docs/03-entrevistas.md) |
| Requisitos Funcionais e Não Funcionais | [Visualizar](docs/04-requisitos.md) |
| Regras de Negócio | [Visualizar](docs/05-regras-de-negocio.md) |
| Backlog Priorizado | [Visualizar](docs/06-backlog-priorizado.md) |
| Modelagem UML | [Visualizar](docs/07-uml.md) |

### Diagramas UML

| Diagrama | Visualização | Código-fonte |
|----------|--------------|--------------|
| Casos de Uso | [SVG](docs/diagramas/casos-de-uso.svg) | [PlantUML](docs/diagramas/casos-de-uso.puml) |
| Componentes | [SVG](docs/diagramas/componentes.svg) | [PlantUML](docs/diagramas/componentes.puml) |
| Implantação | [SVG](docs/diagramas/implantacao.svg) | [PlantUML](docs/diagramas/implantacao.puml) |

## Gerenciamento do Projeto

As atividades são organizadas por meio das Issues e Milestones do GitHub, permitindo o acompanhamento das entregas e o versionamento dos artefatos.

### Rastreabilidade da Sprint 1

| Entregável | Issues |
|------------|--------|
| Documento de Visão | #1 |
| Identificação de Stakeholders | #2 |
| Roteiro e resultados de entrevistas | #3, #4 |
| Requisitos funcionais e não funcionais | #5, #6 |
| Regras de negócio | #7 |
| Backlog priorizado | #8 |
| Diagramas UML | #9, #10, #11 |

### Convenções

- RF: Requisito Funcional
- RNF: Requisito Não Funcional
- RN: Regra de Negócio
- UC: Caso de Uso
- US: História de Usuário
- Priorização: MoSCoW
- Diagramas UML: PlantUML (.puml), exportados em SVG


## Integrantes

- Cristian Henrique
- João Ivys

## Referências

- Repositório LAPIS/UNIFOR do professor:
  https://github.com/marcelobezerra-dotcom/Lapis-unifor

- Projeto de referência Feira Livre:
  https://github.com/marcelobezerra-dotcom/requisitos-projeto-feira-livre-2026-01


## Sprint 2 — Especificação e Prototipagem

Nesta etapa, o Sistema de Apoio ao ENADE foi desenvolvido em nível de especificação e prototipagem, com base nos requisitos e nos 15 casos de uso definidos no projeto.

### Protótipo navegável

**Ferramenta:** Google Stitch

**Projeto em revisão:** [Google Stitch](https://stitch.google.com/projects/15476296152150392378). A prévia de entrega depende da validação dos caminhos em [Prototipagem](docs/prototipos/README.md).

O protótipo acadêmico deve demonstrar as interfaces de autenticação, banco de questões, simulados cronometrados, gabaritos comentados, estatísticas, fórum e gestão acadêmica.

As telas utilizam dados fictícios e representam comportamentos previstos nos requisitos. Não se trata de um sistema implementado ou oficialmente vinculado à UNIFOR, ao MEC ou ao INEP.

### Documentação

- `docs/08-srs-sprint2.md` — Documento de Especificação de Requisitos de Software (SRS).
- `docs/09-revisao-consistencia.md` — Revisão de consistência entre requisitos e UML.
- `docs/casos-de-uso/` — Especificações dos casos de uso.
- `docs/prototipos/` — Materiais de apoio à prototipagem.

## Sprint 3 — Pitch Final (M3)

**Período:** 24/11 a 30/11/2026  
**Apresentação final:** 01/12/2026

A Sprint 3 reúne os slides, o roteiro e o ensaio do pitch. A apresentação mostra a evolução do projeto nas três sprints e demonstra uma prova publicada pelo Gestor Acadêmico e resolvida pelo Aluno no protótipo HTML.

- [#17 — Criar slides do pitch](https://github.com/Ivys657/requisitos-2026.2--grupo1/issues/17)
- [#18 — Definir storytelling](https://github.com/Ivys657/requisitos-2026.2--grupo1/issues/18)
- [#19 — Ensaiar apresentação](https://github.com/Ivys657/requisitos-2026.2--grupo1/issues/19)

[Acompanhar o marco M3 — Pitch](https://github.com/Ivys657/requisitos-2026.2--grupo1/milestone/3)
