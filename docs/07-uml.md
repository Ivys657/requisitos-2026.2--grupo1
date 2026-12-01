# 7. Modelagem UML

> Os diagramas UML foram desenvolvidos utilizando PlantUML e estão disponíveis em formato SVG para visualização direta no GitHub. Os arquivos-fonte .puml estão disponíveis em docs/diagramas/ para edição e versionamento.

## 7.1 Diagrama de Casos de Uso

### Atores
| Ator | Descrição |
|------|-----------|
| Aluno | Usuário que estuda, responde questões, faz simulados e participa do fórum |
| Gestor Acadêmico | Gerencia questões e contas, comenta questões, consulta desempenho agregado dos cursos autorizados, participa do fórum e modera conteúdo |

### Casos de uso
| ID | Caso de uso | Ator(es) | Requisitos |
|----|-------------|----------|-----------|
| UC01 | Cadastrar-se | Aluno | RF01 |
| UC02 | Autenticar-se | Aluno, Gestor Acadêmico | RF02, RF04 |
| UC03 | Consultar e filtrar questões | Aluno | RF05, RF06 |
| UC04 | Responder questão | Aluno | RF07; RF08 suplementar |
| UC05 | Realizar simulado cronometrado | Aluno | RF12–RF15; RF25 para prova publicada |
| UC06 | Ver gabarito comentado | Aluno | RF10 |
| UC07 | Ver estatísticas de desempenho | Aluno | RF16, RF17 |
| UC08 | Participar do fórum da questão | Aluno, Gestor Acadêmico | RF19, RF20, RF22 |
| UC09 | Recuperar senha | Aluno, Gestor Acadêmico | RF03 |
| UC10 | Gerenciar questões | Gestor Acadêmico | RF09 |
| UC11 | Comentar questão | Gestor Acadêmico | RF11 |
| UC12 | Acompanhar desempenho agregado | Gestor Acadêmico | RF18 |
| UC13 | Moderar fórum | Gestor Acadêmico | RF21 |
| UC14 | Gerenciar usuários | Gestor Acadêmico | RF23 |
| UC15 | Gerenciar provas preparatórias | Gestor Acadêmico | RF25 |

![Diagrama UML de Casos de Uso](diagramas/casos-de-uso.svg)


### Especificação resumida — UC05 Realizar simulado cronometrado
| Campo | Descrição |
|-------|-----------|
| Ator principal | Aluno |
| Pré-condição | Aluno autenticado |
| Fluxo principal | 1. Aluno seleciona uma prova publicada para seu curso ou configura um treino. 2. Sistema valida e inicia o simulado com cronômetro. 3. Aluno responde as questões. 4. Sistema salva cada resposta automaticamente. 5. Aluno finaliza ou o tempo se esgota. 6. Sistema calcula a nota e exibe resultado e revisão (UC06). |
| Fluxos alternativos | A1. Conexão cai → sistema permite retomar em até 30 min (RN18). A2. Tempo esgota → encerramento automático (RN07). |
| Pós-condição | Resultado registrado nas estatísticas do aluno |
| Regras | RN07, RN08, RN09, RN18 |

## 7.2 Diagrama de Componentes

![Diagrama UML de Componentes](diagramas/componentes.svg)


| Componente | Responsabilidade | Requisitos |
|-----------|------------------|-----------|
| Autenticação e Perfis | Cadastro, login, recuperação de senha, controle de acesso | RF01–RF04 |
| Questões | Banco, busca e filtros, resposta | RF05–RF08 |
| Simulados | Geração, cronômetro, correção | RF12–RF15 |
| Gabarito Comentado | Gabarito oficial e explicações | RF10, RF11 |
| Estatísticas | Desempenho individual e agregado | RF16–RF18 |
| Fórum e Moderação | Tópicos, respostas, denúncias | RF19–RF22 |
| Gestão acadêmica | Provas preparatórias, questões e usuários | RF09, RF23, RF25; RF24 pendente |
| Notificações | E-mails e avisos | RF03, RF22 |

## 7.3 Diagrama de Implantação

![Diagrama UML de Implantação](diagramas/implantacao.svg)


| Nó | Tecnologia sugerida (referência) | Observação |
|----|----------------------------------|-----------|
| Navegador / Mobile | Chrome, Firefox, Edge, Safari | Web responsiva (RNF03, RNF13) |
| Load Balancer | Nginx ou balanceador do provedor | TLS (RNF06) |
| API Back-end | Container (ex.: Node.js ou Java) | Stateless, escalável (RNF02) |
| Banco relacional | PostgreSQL | Backup diário (RNF10) |
| Cache | Redis | Estado dos simulados em andamento (RNF11) |

> As tecnologias são sugestões para fundamentar a implantação; o projeto é conceitual e não implementa código.
