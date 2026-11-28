**Casos de uso da área A no diagrama geral (item 9).** Os nomes e os atores abaixo são os que o diagrama deve usar (critério C10.8).

| UC | Nome | Ator | Relacionamentos | RF e estória |
|---|---|---|---|---|
| UC01 | Autenticar acesso do usuário | Usuário (ator abstrato) | — | RF-1, US001 |
| UC02 | Gerenciar cadastro de usuários e perfis | Administrador do Sistema | — | RF-2, US002 |
| UC03 | Abrir turnaround da aeronave | Coordenador de Turnaround | — | RF-3, US003 |
| UC04 | Criar modelo de tarefas | Coordenador de Turnaround | estendido por UC07 e UC08 | RF-4, US004 |
| UC05 | Confirmar plano inicial do turnaround | Coordenador de Turnaround | estendido por UC08 | RF-5, US005 |
| UC06 | Aplicar modelo de tarefas | Coordenador de Turnaround | — | RF-6, US006 |
| UC07 | Configurar pontos de confirmação das tarefas | Coordenador de Turnaround | «extend» UC04 | RF-7, US007 |
| UC08 | Definir dependências entre tarefas | Coordenador de Turnaround | «extend» UC04 e UC05 | RF-8, US008 |
| UC09 | Gerenciar cadastro de equipes e especialidades | Administrador do Sistema | — | RF-9, US009 |
| UC10 | Atualizar referências de previsão do turnaround | Coordenador de Turnaround | — | RF-10, US010 |
| UC11 | Configurar política de abastecimento | Coordenador de Turnaround | — | RF-11, US011 |

## UC01 – Autenticar acesso do usuário

| Campo | |
|---|---|
| **Nome do caso de uso** | UC01 – Autenticar acesso do usuário |
| **Ator(es)** | Usuário (abstrato), generalizando Operador de Solo/Rampa, Coordenador de Turnaround, Autoridade de Liberação e Administrador do Sistema (ADR-0010) |
| **Descrição** | O usuário informa credenciais e acessa a visão correspondente ao perfil cadastrado, e pode encerrar a sessão quando quiser. Atende ao RF-1 e à US001. |
| **Pré-condições** | 1. Existe cadastro com identificador, credencial e um dos quatro perfis humanos.<br>2. A tela de autenticação está acessível. |
| **Pós-condições** | Sucesso: sessão autenticada e visão do perfil exibida.<br>Recusa: nenhuma sessão criada nem dado protegido exibido.<br>Saída: sessão encerrada no servidor. |
| **Regras de negócio** | **RN1.** RF-1 exige cadastro ativo e credenciais válidas; Usuário não é um quinto perfil selecionável.<br>**RN2.** O perfil vem do cadastro, não de uma escolha no login. Identificador inexistente, senha incorreta e usuário desativado recebem a mesma mensagem.<br>**RN3.** A autorização é verificada em cada operação; desativação revoga o acesso na próxima requisição (RNF-1).<br>**RN4.** Encerrar a sessão a invalida no servidor, e não só na tela: a ação seguinte feita com ela é recusada, como na expiração por inatividade do RNF-5 (ADR-0010). |
| **Protótipo(s) de tela** | Autenticação pelo identificador de acesso e senha, no computador e no celular.<br>![UC01 – autenticação web](prototipos/uc-a1-autenticar-web.png) ![UC01 – autenticação no celular](prototipos/uc-a1-autenticar-celular.png) |

### Fluxo básico

| Ações do ator | Ações do sistema |
|---|---|
| 1. O Usuário abre a tela de autenticação. |  |
|  | 2. O sistema exibe Identificador de acesso, Senha e Entrar. |
| 3. O Usuário preenche os campos e seleciona Entrar (**E2**). |  |
|  | 4. O sistema verifica credenciais, situação e perfil (**E1**, **E3**). |
|  | 5. O sistema cria a sessão e abre tarefas do operador, painel do coordenador, pendências da autoridade ou usuários do administrador. O caso de uso termina. |

### Fluxo alternativo A1 – Cancelar (passo 3)

| Ações do ator | Ações do sistema |
|---|---|
| A1.1. O Usuário fecha a tela sem enviar. |  |
|  | A1.2. Nenhuma sessão é criada. |

### Fluxo alternativo A2 – Encerrar a sessão (depois do passo 5)

| Ações do ator | Ações do sistema |
|---|---|
| A2.1. O Usuário autenticado seleciona Sair. |  |
|  | A2.2. O sistema encerra a sessão no servidor, exibe a tela de autenticação e recusa a ação seguinte feita com a sessão encerrada (RN4). O caso de uso termina. |

### Fluxo de exceção E1 – Credenciais inválidas ou usuário desativado (passo 4)

| Ações do ator | Ações do sistema |
|---|---|
|  | E1.1. O sistema exibe "Não foi possível autenticar. Verifique suas credenciais ou contate o administrador" e volta ao passo 3 sem sessão. |

### Fluxo de exceção E2 – Campo vazio (passo 3)

| Ações do ator | Ações do sistema |
|---|---|
|  | E2.1. O sistema indica o campo obrigatório e mantém a tela para correção. |

### Fluxo de exceção E3 – Serviço indisponível (passo 4)

| Ações do ator | Ações do sistema |
|---|---|
|  | E3.1. O sistema informa a falha e permite nova tentativa, sem apresentar o usuário como autenticado. |

## UC02 – Gerenciar cadastro de usuários e perfis

| Campo | |
|---|---|
| **Nome do caso de uso** | UC02 – Gerenciar cadastro de usuários e perfis |
| **Ator(es)** | Administrador do Sistema |
| **Descrição** | O administrador cadastra, altera e desativa usuários e define perfil, equipe e companhia. Atende ao RF-2 e à US002. |
| **Pré-condições** | 1. O Administrador do Sistema está autenticado e ativo.<br>2. Há equipes ativas disponíveis quando o cadastro for de operador e companhias cadastradas quando for de Autoridade de Liberação. |
| **Pós-condições** | Sucesso: usuário criado, alterado ou desativado com auditoria.<br>Recusa ou cancelamento: cadastro anterior preservado. |
| **Regras de negócio** | **RN1.** RF-2 exige nome, identificador único, perfil e, na criação, senha inicial protegida pelo RNF-3. Operador de Solo/Rampa também exige equipe ativa, e a Autoridade de Liberação, a companhia aérea que representa (UC32).<br>**RN2.** Somente o Administrador do Sistema executa a gestão. Administrar não concede permissão de atuar nos turnarounds.<br>**RN3.** Desativar preserva histórico e vínculos e revoga o acesso. Desativar um Operador de Solo/Rampa com tarefa pendente (fora de "Concluída" e "Não aplicável") em turnaround não encerrado é recusado até a tarefa ser reatribuída (UC05 antes do início das tarefas; UC30 depois); o sistema não reatribui sozinho. Trocar a equipe desse operador é recusado pelo mesmo motivo. Contam como pendentes as tarefas regulares do plano, confirmado ou ainda não; os serviços sob demanda do catálogo ainda não acionados não contam. Editar dados não reativa um cadastro desativado.<br>**RN4.** Editar perfil ou equipe mantém a senha, sem exibi-la. A senha inicial é entregue por canal autorizado fora deste caso, nunca pela auditoria ou resposta de cadastro. |
| **Protótipo(s) de tela** | Lista de usuários e cadastro com identificador de acesso, senha inicial, perfil e equipe do operador.<br>![UC02 – gerenciar usuários](prototipos/uc-a2-gerenciar-usuarios.png) |

### Fluxo básico

| Ações do ator | Ações do sistema |
|---|---|
| 1. O Administrador do Sistema abre Usuários e seleciona Novo usuário. |  |
|  | 2. O sistema apresenta o formulário. |
| 3. O administrador informa nome, identificador, senha inicial, perfil, equipe se for operador e companhia se for Autoridade de Liberação. |  |
| 4. O administrador seleciona Salvar usuário. |  |
|  | 5. O sistema verifica autorização, campos, unicidade e equipe ativa (**E1**, **E2**). |
|  | 6. O sistema protege a senha inicial conforme RNF-3, salva o cadastro ativo e a auditoria e apresenta o usuário na lista sem a credencial (**E3**). |
|  | 7. O caso de uso termina. |

### Fluxo alternativo A1 – Alterar (passo 1)

| Ações do ator | Ações do sistema |
|---|---|
| A1.1. O administrador abre um usuário, edita e salva. |  |
|  | A1.2. O sistema valida os mesmos campos, sem exigir nova senha. |
|  | A1.3. Salva as alterações e a auditoria, mantendo identificador interno, senha e situação ativa/desativada, e encerra no passo 7. |
|  | A1.4. Dados inválidos seguem E1. |

### Fluxo alternativo A2 – Desativar (passo 1)

| Ações do ator | Ações do sistema |
|---|---|
| A2.1. O administrador seleciona usuário ativo e Desativar. |  |
|  | A2.2. O sistema pede confirmação e, se confirmada, verifica autorização, preserva o histórico e registra desativação e auditoria. |

### Fluxo alternativo A3 – Cancelar (passo 4 ou A2)

| Ações do ator | Ações do sistema |
|---|---|
| A3.1. O administrador cancela e retorna à lista sem gravar. |  |

### Fluxo de exceção E1 – Campo inválido (passo 5)

| Ações do ator | Ações do sistema |
|---|---|
|  | E1.1. Dados obrigatórios ausentes, senha inicial vazia na criação, identificador duplicado, perfil inválido, equipe ausente/inativa ou companhia ausente para Autoridade de Liberação são indicados. |
|  | E1.2. Não há gravação e o fluxo volta ao passo 3. |

### Fluxo de exceção E2 – Acesso revogado (passo 5 ou A2)

| Ações do ator | Ações do sistema |
|---|---|
|  | E2.1. O sistema recusa sem alterar dados. |

### Fluxo de exceção E3 – Falha ao salvar (passo 6)

| Ações do ator | Ações do sistema |
|---|---|
|  | E3.1. O sistema informa a falha, mantém os dados anteriores e permite nova tentativa. |

### Fluxo de exceção E4 – Operador com tarefa pendente (A2)

| Ações do ator | Ações do sistema |
|---|---|
|  | E4.1. O usuário a desativar é Operador de Solo/Rampa com tarefa pendente em turnaround não encerrado. |
|  | E4.2. O sistema recusa a desativação, lista as tarefas a reatribuir e o usuário continua ativo (RN3; US002, critério 7). |

### Fluxo de exceção E5 – Troca de equipe de operador com tarefa pendente (A1)

| Ações do ator | Ações do sistema |
|---|---|
|  | E5.1. A alteração troca a equipe de um Operador de Solo/Rampa com tarefa pendente em turnaround não encerrado. |
|  | E5.2. O sistema recusa a troca, lista as tarefas a reatribuir e o operador continua na equipe atual (RN3; US002, critério 8). |

## UC03 – Abrir turnaround da aeronave

| Campo | |
|---|---|
| **Nome do caso de uso** | UC03 – Abrir turnaround da aeronave |
| **Ator(es)** | Coordenador de Turnaround |
| **Descrição** | O coordenador reúne voos existentes e suas referências em um cadastro para planejamento. Atende ao RF-3 e à US003. |
| **Pré-condições** | 1. O Coordenador de Turnaround está autenticado e ativo.<br>2. Há dados dos voos com as datas, companhia operadora, aeronave, serviço, posição e referências de tempo. |
| **Pós-condições** | Sucesso: cadastro único com identificador, referências e auditoria, disponível para aplicação de modelo.<br>Recusa ou cancelamento: nenhum novo cadastro criado. |
| **Regras de negócio** | **RN1.** RF-3 exige voos e datas, companhia operadora, aeronave, serviço, posição, horário programado de chegada à posição (SIBT), horário programado de saída da posição (SOBT), horário estimado de chegada à posição (EIBT), horário-alvo de prontidão (TOBT) e tempo mínimo de turnaround (MTTT) em minutos positivos [2][4].<br>**RN2.** Horários têm data e fuso. TOBT planejado é fixo e o vigente começa igual a ele (ADR-0003).<br>**RN3.** Só pode existir um turnaround para os mesmos voos e datas. A programação dos voos não é alterada.<br>**RN4.** Abrir não registra horário real de chegada à posição (AIBT) [2][4], não entra em "Em solo" nem inicia tarefas. A chegada é registrada no UC12. |
| **Protótipo(s) de tela** | Abertura do turnaround com voos e datas, companhia, aeronave, serviço, posição e referências de tempo.<br>![UC03 – abrir turnaround](prototipos/uc-a3-abrir-turnaround.png) |

### Fluxo básico

| Ações do ator | Ações do sistema |
|---|---|
| 1. O Coordenador de Turnaround seleciona Novo turnaround. |  |
|  | 2. O sistema apresenta os dados de voo com as datas, companhia, aeronave, serviço, posição e referências de tempo. |
| 3. O coordenador preenche os campos e seleciona Abrir turnaround. |  |
|  | 4. O sistema verifica autorização, campos, formatos, MTTT positivo e duplicidade (**E1**, **E2**). |
|  | 5. O sistema grava cadastro e auditoria, mantendo TOBT planejado fixo e inicializando o vigente (**E3**). |
|  | 6. O sistema exibe identificador e dados com acesso à aplicação de modelo. O caso de uso termina. |

### Fluxo alternativo A1 – Virada do dia (passo 3)

| Ações do ator | Ações do sistema |
|---|---|
| A1.1. O coordenador informa a partida e a prontidão na data seguinte. |  |
|  | A1.2. O sistema preserva as datas e segue no passo 4. |

### Fluxo alternativo A2 – Cancelar (passo 3)

| Ações do ator | Ações do sistema |
|---|---|
| A2.1. O coordenador cancela. |  |
|  | A2.2. O sistema fecha o formulário sem criar cadastro. |

### Fluxo de exceção E1 – Dado inválido (passo 4)

| Ações do ator | Ações do sistema |
|---|---|
|  | E1.1. O sistema indica campo obrigatório, horário inválido ou MTTT não positivo e retorna ao passo 3 sem gravar. |

### Fluxo de exceção E2 – Duplicidade (passo 4)

| Ações do ator | Ações do sistema |
|---|---|
|  | E2.1. O sistema apresenta o identificador existente e não cria outro cadastro. |

### Fluxo de exceção E3 – Resposta perdida (passo 5)

| Ações do ator | Ações do sistema |
|---|---|
|  | E3.1. A nova tentativa consulta os voos e datas e mostra o cadastro existente, sem criar outro. |

## UC04 – Criar modelo de tarefas

| Campo | |
|---|---|
| **Nome do caso de uso** | UC04 – Criar modelo de tarefas |
| **Ator(es)** | Coordenador de Turnaround |
| **Descrição** | O coordenador define ou altera um modelo reutilizável por tipo de aeronave e serviço, com tarefas classificadas. Pode ser estendido pelo UC07 (pontos de confirmação) e pelo UC08 (dependências). Atende ao RF-4 e à US004. |
| **Pré-condições** | 1. O Coordenador de Turnaround está autenticado e ativo.<br>2. Há equipes ativas cadastradas. |
| **Pós-condições** | Sucesso: modelo e configurações de tarefas gravados com auditoria.<br>Recusa ou cancelamento: nenhum modelo criado nem alterado. |
| **Regras de negócio** | **RN1.** RF-4 exige nome do modelo, tipo de aeronave, serviço e ao menos uma tarefa com nome, tipo de atividade, equipe ativa, duração positiva, obrigatoriedade, permissão de "Não aplicável" e indicação "sob demanda".<br>**RN2.** Embarque, desembarque e abastecimento têm tipos explícitos; a identificação não depende do nome digitado. Para serviço com embarque de passageiros, exatamente uma tarefa representa o embarque [22][45].<br>**RN3.** Criar modelo não copia tarefas para turnaround nem atribui operadores. Dependências e pontos são configurados nos casos próprios.<br>**RN4.** A permissão de "Não aplicável" é por tarefa e não muda sua situação durante a criação do modelo.<br>**RN5.** Tarefas marcadas "sob demanda" ficam no catálogo, com tipo, equipe e duração planejada. Não entram no plano até serem acionadas pelo Coordenador de Turnaround (ADR-0014) [69][70][71]. |
| **Protótipo(s) de tela** | Criação do modelo com configurações das tarefas regulares e do catálogo sob demanda.<br>![UC04 – criar modelo](prototipos/uc-a4-criar-modelo.png) |

### Fluxo básico

| Ações do ator | Ações do sistema |
|---|---|
| 1. O Coordenador de Turnaround abre Modelos e seleciona Novo modelo. |  |
|  | 2. O sistema apresenta identificação do modelo e lista de tarefas. |
| 3. O coordenador informa nome, tipo de aeronave e serviço e adiciona tarefas com seus campos. |  |
| 4. O coordenador seleciona Salvar modelo. |  |
|  | 5. O sistema verifica os campos, as equipes ativas, durações positivas e a identificação do embarque (**E1**). |
|  | 6. O sistema grava o modelo e a auditoria e exibe a configuração salva (**E2**). O caso de uso termina. |

### Fluxo alternativo A1 – Serviço sem embarque de passageiros (passo 3)

| Ações do ator | Ações do sistema |
|---|---|
| A1.1. O coordenador escolhe esse serviço. |  |
|  | A1.2. O sistema não exige tarefa de embarque. |

### Fluxo alternativo A2 – Cancelar (passo 4)

| Ações do ator | Ações do sistema |
|---|---|
| A2.1. O coordenador cancela sem salvar. |  |

### Fluxo alternativo A3 – Serviço sob demanda (passo 3)

| Ações do ator | Ações do sistema |
|---|---|
| A3.1. O coordenador marca uma tarefa, como limpeza profunda, como "sob demanda". |  |
|  | A3.2. O sistema a mantém no catálogo sem incluir automaticamente no plano. |

### Fluxo alternativo A4 – Alterar modelo existente (passo 1)

| Ações do ator | Ações do sistema |
|---|---|
| A4.1. O coordenador abre um modelo existente, altera a identificação ou as tarefas e seleciona Salvar modelo. |  |
|  | A4.2. O sistema aplica as verificações do passo 5 (**E1**). |
|  | A4.3. O sistema grava as alterações com valores anteriores e novos e a auditoria, sem alterar as cópias já aplicadas a turnarounds (UC06, RN4), e segue no passo 6. |

### Fluxo de exceção E1 – Configuração inválida (passo 5)

| Ações do ator | Ações do sistema |
|---|---|
|  | E1.1. Campo vazio, equipe inativa, duração não positiva ou número inválido de tarefas de embarque são indicados. |
|  | E1.2. O fluxo volta ao passo 3 sem gravação. |

### Fluxo de exceção E2 – Falha de gravação (passo 6)

| Ações do ator | Ações do sistema |
|---|---|
|  | E2.1. Não é persistido modelo parcial nem apresentada confirmação de sucesso. |

## UC05 – Confirmar plano inicial do turnaround

| Campo | |
|---|---|
| **Nome do caso de uso** | UC05 – Confirmar plano inicial do turnaround |
| **Ator(es)** | Coordenador de Turnaround |
| **Descrição** | O coordenador define responsáveis e horários e confirma o plano antes do início das tarefas. Pode ser estendido pelo UC08 (dependências). Atende ao RF-5 e à US005. |
| **Pré-condições** | 1. O Coordenador de Turnaround está autenticado e ativo.<br>2. Há modelo aplicado e nenhuma tarefa iniciada.<br>3. Há operadores ativos das equipes necessárias. |
| **Pós-condições** | Sucesso: plano completo confirmado com responsáveis, horários, obrigatoriedade e auditoria.<br>Recusa ou cancelamento: último plano confirmado preservado e nenhum início real registrado. |
| **Regras de negócio** | **RN1.** RF-5 exige um operador ativo da equipe correspondente para 100% das tarefas; equipe do operador e da tarefa devem coincidir.<br>**RN2.** Horários planejados incluem data e fuso; o fim deve ser posterior ao início. O início planejado da sucessora deve ser igual ou posterior ao fim planejado das predecessoras. A duração planejada de cada tarefa, inclusive a do serviço sob demanda acionado (A4), passa a ser o fim planejado menos o início planejado; a duração do modelo (RF-4) não limita a janela, e o recálculo da projeção soma a duração do plano (UC24, RN2; RF-5), como no replanejamento (UC35, RN3).<br>**RN3.** Dependências não têm ciclos e respeitam a política de abastecimento. Tarefas independentes podem se sobrepor com operadores distintos.<br>**RN4.** O sistema verifica ausência de tarefa iniciada também ao salvar. Depois do primeiro início, alterações operacionais ficam no UC35.<br>**RN5.** Plano e auditoria são salvos juntos, sem salvar apenas parte das tarefas (RNF-2 e RNF-4).<br>**RN6.** Serviço sob demanda já conhecido pode ser acionado do catálogo e incluído no plano inicial, com responsável, janela, dependências e política válidos (RF-4, RF-8 e RF-11; ADR-0014). Os serviços não acionados permanecem fora do plano. |
| **Protótipo(s) de tela** | Plano inicial com responsáveis, janelas, dependências, obrigatoriedade e inclusão de serviço sob demanda.<br>![UC05 – confirmar plano inicial](prototipos/uc-a5-confirmar-plano.png) |

### Fluxo básico

| Ações do ator | Ações do sistema |
|---|---|
| 1. O Coordenador de Turnaround abre o planejamento. |  |
|  | 2. O sistema exibe tarefas, equipes, tipos, obrigatoriedade, dependências e política de abastecimento, com os operadores ativos da equipe de cada tarefa para seleção. |
| 3. O coordenador atribui um operador e janela de início e fim a cada tarefa e define obrigatoriedade. |  |
| 4. O coordenador seleciona Confirmar plano. |  |
|  | 5. O sistema verifica autorização, ausência de início, responsáveis, janelas, dependências e política (**E1**, **E2**, **E3**). |
|  | 6. O sistema salva o plano completo e a auditoria e apresenta a confirmação (**E4**). O caso de uso termina. |

### Fluxo alternativo A1 – Revisar antes do início (passo 1)

| Ações do ator | Ações do sistema |
|---|---|
| A1.1. O coordenador abre um plano confirmado ainda sem início, altera os dados e segue no passo 4. |  |

### Fluxo alternativo A2 – Tarefas paralelas (passo 3)

| Ações do ator | Ações do sistema |
|---|---|
| A2.1. O coordenador atribui operadores distintos a tarefas independentes com janelas sobrepostas. |  |
|  | A2.2. O sistema aceita se as demais validações forem satisfeitas. |

### Fluxo alternativo A3 – Cancelar (passo 4)

| Ações do ator | Ações do sistema |
|---|---|
| A3.1. O coordenador cancela e preserva o plano anterior. |  |

### Fluxo alternativo A4 – Acionar serviço conhecido (passo 3)

| Ações do ator | Ações do sistema |
|---|---|
| A4.1. O coordenador seleciona um serviço do catálogo sob demanda, inclui no plano e define responsável, janela e dependências. |  |
|  | A4.2. Segue no passo 4. |
|  | A4.3. O sistema aplica todas as validações do plano. |

### Fluxo de exceção E1 – Responsável inválido (passo 5)

| Ações do ator | Ações do sistema |
|---|---|
|  | E1.1. O sistema lista tarefas sem operador ativo da equipe correspondente e não confirma. |

### Fluxo de exceção E2 – Janela, dependência ou política inválida (passo 5)

| Ações do ator | Ações do sistema |
|---|---|
|  | E2.1. O sistema indica o conflito e retorna ao passo 3 sem alterar o último plano. |

### Fluxo de exceção E3 – Operação iniciada durante a edição (passo 5)

| Ações do ator | Ações do sistema |
|---|---|
|  | E3.1. O sistema recusa a alteração e preserva o plano em vigor. |

### Fluxo de exceção E4 – Falha ao salvar (passo 6)

| Ações do ator | Ações do sistema |
|---|---|
|  | E4.1. O sistema informa a falha. |
|  | E4.2. Uma nova tentativa consulta o plano atual. |

## UC06 – Aplicar modelo de tarefas

| Campo | |
|---|---|
| **Nome do caso de uso** | UC06 – Aplicar modelo de tarefas |
| **Ator(es)** | Coordenador de Turnaround |
| **Descrição** | O coordenador copia um modelo compatível para preparar as tarefas de um turnaround. Atende ao RF-6 e à US006. |
| **Pré-condições** | 1. O Coordenador de Turnaround está autenticado e ativo.<br>2. O turnaround existe, não tem plano confirmado e nenhuma tarefa foi iniciada.<br>3. Existe um modelo compatível com aeronave e serviço e uma política de abastecimento da companhia, usando padrão desabilitado na ausência de configuração. |
| **Pós-condições** | Sucesso: cópia independente das tarefas regulares, do catálogo sob demanda e de suas configurações, com auditoria.<br>Recusa ou cancelamento: cópia anterior e modelo original preservados. |
| **Regras de negócio** | **RN1.** RF-6 exige compatibilidade de tipo de aeronave e serviço; não é permitido substituir tarefas com plano confirmado ou tarefa iniciada.<br>**RN2.** Tarefas e pontos de código de resposta rápida (QR Code) recebem identificadores próprios. As dependências e os pontos ficam ligados às tarefas copiadas.<br>**RN3.** A cópia preserva tipo, equipe, duração, obrigatoriedade, permissão de "Não aplicável" e indicação "sob demanda". A política da companhia é copiada com versão; com permissão desabilitada, a sequência de abastecimento é exigida.<br>**RN4.** Substituição exige confirmação. Copiar não atribui operadores, não inicia tarefas e não modifica o modelo original; edições futuras no modelo não alteram cópias existentes.<br>**RN5.** O catálogo sob demanda é copiado com dependências e pontos, mas suas tarefas ficam fora do plano até acionamento pelo RF-5 ou UC35 (ADR-0014). |
| **Protótipo(s) de tela** | Seleção do modelo compatível e confirmação da cópia de tarefas, catálogo, dependências, pontos e política.<br>![UC06 – aplicar modelo](prototipos/uc-a6-aplicar-modelo.png) |

### Fluxo básico

| Ações do ator | Ações do sistema |
|---|---|
| 1. O Coordenador de Turnaround abre o turnaround e seleciona Aplicar modelo. |  |
|  | 2. O sistema lista os modelos compatíveis. |
| 3. O coordenador seleciona um modelo. |  |
|  | 4. O sistema exibe as tarefas regulares, o catálogo sob demanda, dependências, pontos e política que serão copiados. |
| 5. O coordenador confirma Aplicar modelo. |  |
|  | 6. O sistema verifica autorização e pré-condições, copia integralmente os dados e grava auditoria (**E1**, **E2**, **E3**). |
|  | 7. O sistema apresenta a cópia, distinguindo tarefas no plano e serviços ainda no catálogo, e acesso ao planejamento. O caso de uso termina. |

### Fluxo alternativo A1 – Substituir cópia (passo 5)

| Ações do ator | Ações do sistema |
|---|---|
|  | A1.1. Sem plano confirmado ou tarefa iniciada, o sistema pede confirmação para substituir a cópia anterior. |
|  | A1.2. Se o coordenador cancelar, mantém a anterior. |

### Fluxo alternativo A2 – Cancelar (passo 5)

| Ações do ator | Ações do sistema |
|---|---|
| A2.1. O coordenador cancela sem copiar. |  |

### Fluxo de exceção E1 – Modelo incompatível, plano confirmado ou tarefa iniciada (passo 6)

| Ações do ator | Ações do sistema |
|---|---|
|  | E1.1. O sistema explica o impedimento e mantém os dados atuais. |

### Fluxo de exceção E2 – Modelo sem configuração compatível com a política (passo 6)

| Ações do ator | Ações do sistema |
|---|---|
|  | E2.1. O sistema indica as tarefas faltantes ou conflitantes e não copia. |

### Fluxo de exceção E3 – Falha ao copiar (passo 6)

| Ações do ator | Ações do sistema |
|---|---|
|  | E3.1. A cópia anterior permanece, sem tarefas parcialmente copiadas. |

## UC07 – Configurar pontos de confirmação das tarefas

| Campo | |
|---|---|
| **Nome do caso de uso** | UC07 – Configurar pontos de confirmação das tarefas |
| **Ator(es)** | Coordenador de Turnaround |
| **Descrição** | O coordenador define no modelo os pontos cuja confirmação será exigida na execução. Estende o UC04. Atende ao RF-7 e à US007. |
| **Pré-condições** | 1. O Coordenador de Turnaround está autenticado e ativo.<br>2. Existe tarefa no modelo para configurar. |
| **Pós-condições** | Sucesso: lista de pontos exigidos salva no modelo com auditoria.<br>Recusa ou cancelamento: configuração anterior preservada. |
| **Regras de negócio** | **RN1.** RF-7 permite definir pontos de código de resposta rápida (QR Code), cada um com nome e identificador únicos na mesma tarefa (ADR-0007).<br>**RN2.** Sem pontos cadastrados, não há exigência de leitura por pontos. A leitura fica no UC19 e o bloqueio da conclusão no UC16.<br>**RN3.** Os pontos são copiados quando o modelo é aplicado; editar o modelo não altera uma cópia existente nem confirma pontos automaticamente. |
| **Protótipo(s) de tela** | Configuração dos pontos de confirmação da tarefa, com nome e identificador.<br>![UC07 – pontos de confirmação](prototipos/uc-a7-pontos-de-confirmacao.png) |

### Fluxo básico

| Ações do ator | Ações do sistema |
|---|---|
| 1. O Coordenador de Turnaround abre uma tarefa do modelo e seleciona Pontos de confirmação. |  |
|  | 2. O sistema apresenta os pontos existentes e a ação Adicionar ponto. |
| 3. O coordenador informa nome e identificador dos pontos exigidos. |  |
| 4. O coordenador seleciona Salvar pontos. |  |
|  | 5. O sistema verifica autorização, campos e unicidade dentro da tarefa (**E1**). |
|  | 6. O sistema salva a lista e a auditoria e exibe a configuração (**E2**). O caso de uso termina. |

### Fluxo alternativo A1 – Sem pontos (passo 3)

| Ações do ator | Ações do sistema |
|---|---|
| A1.1. O coordenador mantém a lista vazia e salva. |  |
|  | A1.2. O sistema registra que a tarefa não exige confirmação por pontos. |

### Fluxo alternativo A2 – Remover ponto (passo 3)

| Ações do ator | Ações do sistema |
|---|---|
| A2.1. O coordenador remove um ponto do modelo e segue no passo 4, sem alterar cópias existentes. |  |

### Fluxo alternativo A3 – Cancelar (passo 4)

| Ações do ator | Ações do sistema |
|---|---|
|  | A3.1. A lista anterior é preservada. |

### Fluxo de exceção E1 – Dado vazio ou duplicado (passo 5)

| Ações do ator | Ações do sistema |
|---|---|
|  | E1.1. O sistema indica o ponto e não salva. |

### Fluxo de exceção E2 – Falha de gravação (passo 6)

| Ações do ator | Ações do sistema |
|---|---|
|  | E2.1. A configuração anterior permanece e o sistema permite nova tentativa. |

## UC08 – Definir dependências entre tarefas

| Campo | |
|---|---|
| **Nome do caso de uso** | UC08 – Definir dependências entre tarefas |
| **Ator(es)** | Coordenador de Turnaround |
| **Descrição** | O coordenador define predecessoras no modelo ou plano inicial para coordenar a ordem das tarefas. Estende o UC04 e o UC05. Atende ao RF-8 e à US008. |
| **Pré-condições** | 1. O Coordenador de Turnaround está autenticado e ativo.<br>2. Existe modelo ou conjunto de tarefas no turnaround; no plano inicial, nenhuma tarefa começou. |
| **Pós-condições** | Sucesso: dependências válidas gravadas com auditoria.<br>Recusa ou cancelamento: dependências anteriores preservadas. |
| **Regras de negócio** | **RN1.** RF-8 define predecessoras: tarefas que precisam terminar antes de outra. Só aceita tarefas do mesmo modelo ou turnaround; recusa tarefa inexistente, a própria tarefa e ciclos (como A depender de B e B depender de A).<br>**RN2.** Ao confirmar o plano, o início planejado de cada tarefa deve ser igual ou posterior ao fim planejado de todas as suas predecessoras.<br>**RN3.** Tarefas independentes podem executar em paralelo com operadores distintos, respeitada a política de abastecimento [22][45].<br>**RN4.** Editar o modelo não muda suas cópias. Alterações do plano durante a operação ficam no UC35. |
| **Protótipo(s) de tela** | Configuração das predecessoras, com vínculos exigidos pela política de abastecimento.<br>![UC08 – definir dependências](prototipos/uc-a8-definir-dependencias.png) |

### Fluxo básico

| Ações do ator | Ações do sistema |
|---|---|
| 1. O Coordenador de Turnaround abre Dependências no modelo ou plano inicial. |  |
|  | 2. O sistema apresenta tarefas e predecessoras atuais. |
| 3. O coordenador adiciona ou remove relações entre tarefas. |  |
| 4. O coordenador seleciona Salvar dependências. |  |
|  | 5. O sistema verifica autorização, referências, ausência de ciclos, política e, no plano, ausência de início e compatibilidade com as janelas (**E1**, **E2**, **E3**). |
|  | 6. O sistema grava as dependências e a auditoria e exibe as relações. O caso de uso termina. |

### Fluxo alternativo A1 – Tarefa independente (passo 3)

| Ações do ator | Ações do sistema |
|---|---|
| A1.1. O coordenador remove uma relação opcional. |  |
|  | A1.2. O sistema aceita se não violar a política de abastecimento. |

### Fluxo alternativo A2 – Cancelar (passo 4)

| Ações do ator | Ações do sistema |
|---|---|
|  | A2.1. Relações anteriores são preservadas. |

### Fluxo de exceção E1 – Ciclo ou referência inválida (passo 5)

| Ações do ator | Ações do sistema |
|---|---|
|  | E1.1. O sistema identifica as tarefas e não salva. |

### Fluxo de exceção E2 – Janela ou política conflitante (passo 5)

| Ações do ator | Ações do sistema |
|---|---|
|  | E2.1. O sistema informa o conflito e retorna ao passo 3 sem alterar o plano. |

### Fluxo de exceção E3 – Tarefa iniciada durante a edição (passo 5)

| Ações do ator | Ações do sistema |
|---|---|
|  | E3.1. O sistema recusa a alteração do plano inicial. |

## UC09 – Gerenciar cadastro de equipes e especialidades

| Campo | |
|---|---|
| **Nome do caso de uso** | UC09 – Gerenciar cadastro de equipes e especialidades |
| **Ator(es)** | Administrador do Sistema |
| **Descrição** | O administrador mantém equipes que serão vinculadas aos operadores e às tarefas. Atende ao RF-9 e à US009. |
| **Pré-condições** | 1. O Administrador do Sistema está autenticado e ativo. |
| **Pós-condições** | Sucesso: equipe criada, alterada ou desativada com auditoria e histórico preservado.<br>Recusa ou cancelamento: cadastro anterior preservado. |
| **Regras de negócio** | **RN1.** RF-9 exige nome e identificador único de equipe ou especialidade; equipe é dado cadastral, não novo ator (ADR-0010).<br>**RN2.** Equipe desativada não aceita novos vínculos. Desativação é recusada com usuários ativos vinculados ou tarefas pendentes em turnarounds não encerrados. Contam como pendentes as tarefas regulares do plano, confirmado ou ainda não; os serviços sob demanda do catálogo ainda não acionados não contam.<br>**RN3.** Alterar nome preserva identificador interno e vínculos. Modelos com equipe desativada não podem gerar novas atribuições até sua revisão.<br>**RN4.** O administrador não reatribui tarefas operacionais para resolver um impedimento; isso fica no UC30 (reatribuir tarefa). |
| **Protótipo(s) de tela** | Lista e cadastro de equipes ou especialidades, com nome, identificador e situação.<br>![UC09 – gerenciar equipes](prototipos/uc-a9-gerenciar-equipes.png) |

### Fluxo básico

| Ações do ator | Ações do sistema |
|---|---|
| 1. O Administrador do Sistema abre Equipes e seleciona Nova equipe. |  |
|  | 2. O sistema apresenta Nome e Identificador. |
| 3. O administrador preenche e seleciona Salvar equipe. |  |
|  | 4. O sistema verifica autorização, campos e unicidade (**E1**). |
|  | 5. O sistema cria a equipe ativa e a auditoria e apresenta a lista (**E3**). O caso de uso termina. |

### Fluxo alternativo A1 – Alterar (passo 1)

| Ações do ator | Ações do sistema |
|---|---|
| A1.1. O administrador abre uma equipe, altera o nome e salva. |  |
|  | A1.2. O sistema preserva identificador e vínculos e audita a alteração. |

### Fluxo alternativo A2 – Desativar (passo 1)

| Ações do ator | Ações do sistema |
|---|---|
| A2.1. O administrador escolhe Desativar e confirma. |  |
|  | A2.2. O sistema verifica os impedimentos, desativa e grava auditoria sem apagar histórico. |

### Fluxo alternativo A3 – Cancelar (passo 3 ou A2)

| Ações do ator | Ações do sistema |
|---|---|
|  | A3.1. Cadastro anterior preservado. |

### Fluxo de exceção E1 – Dado inválido (passo 4)

| Ações do ator | Ações do sistema |
|---|---|
|  | E1.1. Nome vazio ou identificador duplicado é indicado e não há gravação. |

### Fluxo de exceção E2 – Vínculos impeditivos (A2)

| Ações do ator | Ações do sistema |
|---|---|
|  | E2.1. O sistema lista usuários ativos ou tarefas pendentes e recusa a desativação. |

### Fluxo de exceção E3 – Falha de gravação (passo 5)

| Ações do ator | Ações do sistema |
|---|---|
|  | E3.1. Cadastro e auditoria não são confirmados parcialmente. |

## UC10 – Atualizar referências de previsão do turnaround

| Campo | |
|---|---|
| **Nome do caso de uso** | UC10 – Atualizar referências de previsão do turnaround |
| **Ator(es)** | Coordenador de Turnaround |
| **Descrição** | O coordenador atualiza dados de chegada estimada e tempo mínimo até o registro da chegada real (RF-12). Atende ao RF-10 e à US010. |
| **Pré-condições** | 1. O Coordenador de Turnaround está autenticado e ativo.<br>2. O turnaround existe e não tem chegada registrada. |
| **Pós-condições** | Sucesso: referências atualizadas e auditadas, disponíveis para o Motor de Eventos.<br>Recusa ou cancelamento: referências anteriores preservadas. |
| **Regras de negócio** | **RN1.** RF-10 permite alterar horário estimado de chegada à posição (EIBT) com data e fuso e tempo mínimo de turnaround (MTTT) em minutos positivos [3][7].<br>**RN2.** A edição não muda o horário-alvo de prontidão (TOBT) planejado fixo ou o vigente; atualização do vigente fica no UC34.<br>**RN3.** Ao salvar, o sistema confere novamente se a chegada ainda não foi registrada. A checagem de viabilidade e os alertas ficam no UC25; este caso fornece os dados.<br>**RN4.** Editar a previsão não registra a chegada nem altera os estados operacionais. |
| **Protótipo(s) de tela** | Atualização do EIBT e do MTTT antes do registro da chegada, com horários-alvo somente para consulta.<br>![UC10 – atualizar previsão](prototipos/uc-a10-atualizar-previsao.png) |

### Fluxo básico

| Ações do ator | Ações do sistema |
|---|---|
| 1. O Coordenador de Turnaround abre as referências de previsão do turnaround. |  |
|  | 2. O sistema exibe EIBT e MTTT atuais e os horários-alvo somente para consulta. |
| 3. O coordenador altera um ou ambos os campos e seleciona Salvar previsão. |  |
|  | 4. O sistema verifica autorização, formatos, MTTT positivo e ausência de chegada registrada (**E1**, **E2**). |
|  | 5. O sistema grava valores anteriores e novos e auditoria e disponibiliza o evento ao Motor de Eventos (**E3**). |
|  | 6. O sistema apresenta os novos valores e preserva os horários-alvo. O caso de uso termina. |

### Fluxo alternativo A1 – Um único campo (passo 3)

| Ações do ator | Ações do sistema |
|---|---|
|  | A1.1. Somente o campo alterado é atualizado. |
|  | A1.2. O outro permanece igual. |

### Fluxo alternativo A2 – Cancelar (passo 3)

| Ações do ator | Ações do sistema |
|---|---|
|  | A2.1. Nenhum valor é atualizado. |

### Fluxo de exceção E1 – Dados inválidos (passo 4)

| Ações do ator | Ações do sistema |
|---|---|
|  | E1.1. O sistema indica o campo e retorna ao passo 3 sem gravar. |

### Fluxo de exceção E2 – Chegada registrada durante a edição (passo 4)

| Ações do ator | Ações do sistema |
|---|---|
|  | E2.1. Atualização recusada sem alterar valores. |

### Fluxo de exceção E3 – Falha de gravação (passo 5)

| Ações do ator | Ações do sistema |
|---|---|
|  | E3.1. Não há sucesso nem alteração parcial. |

## UC11 – Configurar política de abastecimento

| Campo | |
|---|---|
| **Nome do caso de uso** | UC11 – Configurar política de abastecimento |
| **Ator(es)** | Coordenador de Turnaround |
| **Descrição** | O coordenador registra a política da companhia que determina se o abastecimento pode coincidir com o fluxo de passageiros. Atende ao RF-11 e à US011. |
| **Pré-condições** | 1. O Coordenador de Turnaround está autenticado e ativo.<br>2. A companhia operadora está identificada; para habilitar a regra, o coordenador dispõe da política operacional autorizada da companhia. |
| **Pós-condições** | Sucesso: política versionada com autor e horário, válida para os modelos aplicados depois.<br>Recusa ou cancelamento: política anterior preservada; turnarounds iniciados não mudam. |
| **Regras de negócio** | **RN1.** RF-11 usa padrão "não permitido" para abastecimento com passageiros a bordo; desabilitada, a regra exige desembarque antes do abastecimento e abastecimento antes do embarque (ADR-0005) [24][26][27].<br>**RN2.** Habilitar representa uma política previamente autorizada pela companhia, não uma autorização regulatória concedida pelo sistema. Permitir paralelismo não remove automaticamente outras dependências.<br>**RN3.** A configuração é copiada com versão ao turnaround quando o modelo é aplicado (UC06) e a cópia não muda depois. Alterar a política geral vale para os modelos aplicados depois da mudança, sem mudar cópias existentes.<br>**RN4.** A política e o plano não podem se contradizer. Antes de confirmar o plano, devem existir as tarefas e relações necessárias à sequência exigida; o sistema recusa a configuração incompatível.<br>**RN5.** A permissão pressupõe as condições da ADR-0005 e do Regulamento Brasileiro da Aviação Civil (RBAC) nº 91 da Agência Nacional de Aviação Civil (ANAC), seção 91.102(g) [27]:<br>• Procedimento aprovado e tripulante de voo supervisionando na cabine.<br>• Pelo menos 50% dos comissários requeridos e/ou pessoas treinadas para evacuação, com meios de evacuação disponíveis.<br>• Motores desligados, exceto a unidade auxiliar de energia (APU), e sistemas desnecessários desligados.<br>• Comunicação entre solo e cabine.<br>Essas condições são verificadas na operação real, não automaticamente pelo sistema. |
| **Protótipo(s) de tela** | Configuração da permissão de abastecimento com passageiros por companhia, com versão e histórico.<br>![UC11 – política de abastecimento](prototipos/uc-a11-politica-de-abastecimento.png) |

### Fluxo básico

| Ações do ator | Ações do sistema |
|---|---|
| 1. O Coordenador de Turnaround abre a política de abastecimento de uma companhia (**A3**). |  |
|  | 2. O sistema exibe a permissão atual e sua versão; se não existir configuração, exibe "Não permitido". |
| 3. O coordenador escolhe manter desabilitada ou habilitar conforme a política autorizada da companhia. |  |
|  | 4. O sistema apresenta a consequência da escolha e pede confirmação. |
| 5. O coordenador confirma. |  |
|  | 6. O sistema verifica autorização, salva nova versão com auditoria e informa que cópias existentes permanecem iguais (**E1**, **E2**). O caso de uso termina. |

### Fluxo alternativo A1 – Manter padrão (passo 3)

| Ações do ator | Ações do sistema |
|---|---|
| A1.1. O coordenador confirma "Não permitido". |  |
|  | A1.2. A configuração é salva com a sequência obrigatória. |

### Fluxo alternativo A2 – Cancelar (passo 5)

| Ações do ator | Ações do sistema |
|---|---|
|  | A2.1. Política anterior preservada. |

### Fluxo alternativo A3 – Abrir a política a partir de um turnaround com cópia (passo 1)

| Ações do ator | Ações do sistema |
|---|---|
| A3.1. O coordenador abre a política de abastecimento a partir de um turnaround que já tem a cópia. |  |
|  | A3.2. O sistema mostra a cópia do turnaround só para consulta, informa que ela é fixa (RN3) e que só a política geral da companhia pode ser alterada, valendo para os modelos aplicados depois. |

### Fluxo de exceção E1 – Acesso revogado (passo 6)

| Ações do ator | Ações do sistema |
|---|---|
|  | E1.1. A mudança é recusada sem gravar. |

### Fluxo de exceção E2 – Falha de gravação (passo 6)

| Ações do ator | Ações do sistema |
|---|---|
|  | E2.1. Política anterior e cópias operacionais permanecem inalteradas. |

Fontes citadas: [2], [3], [4], [7], [22], [24], [26], [27], [45], [69], [70] e [71], conforme `pesquisa/fontes.md`.
