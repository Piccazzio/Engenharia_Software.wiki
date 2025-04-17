## 3. Casos de Uso e Requisitos

<summary><h3>3.1 Diagrama de Casos de Uso</h3></summary>

![image](https://github.com/user-attachments/assets/43566992-82d5-49e0-9081-480a1822b178)

<summary><h3>3.2 Especificação do Cenário de Caso de Uso</h3></summary>

### Caso de Uso AFILIAR-SE (LOCATÁRIO)
**Ator:** Locatário <br>
**Pré-condições:** O usuário acessa a plataforma e ainda não possui uma conta. <br>

**Fluxo Básico**
| Ator | Sistema |
|------------------|-----------|
| 1. O usuário acessa a plataforma e clica em “Cadastrar”. | 2.	O sistema exibe um formulário de cadastro, com a opção de escolher entre “Locador” e “Locatário”. A opção “Locador” vem selecionada por padrão. |
| 3. O usuário seleciona a opção “Locatário”.| 4. O sistema atualiza o formulário, exibindo os campos específicos para cadastro de locatário.|
| 5. O usuário preenche o formulário com seus dados e clica em “Cadastrar-se”. | 6. O sistema valida os dados fornecidos (como formato da senha) e verifica se os “Termos de uso” foram aceitos. Se tudo estiver correto, envia um e-mail com um código de confirmação. |
| 7. O usuário insere o código recebido por e-mail e clica em “Confirmar”. | 8.	O sistema valida o código. Caso seja válido, finaliza o cadastro e redireciona o usuário para a tela principal da plataforma. |

**Fluxo Alternativo - E-mail já vinculado**
| Ator | Sistema |
|------------------|-----------|
| 1. No passo 5 do fluxo principal, o usuário informa um e-mail que já está cadastrado na plataforma.| 2. O sistema exibe uma mensagem de erro informando que o e-mail já está em uso.|
| 3. O usuário informa um novo e-mail e clica novamente em “Cadastrar-se”. | 4.	O sistema verifica se o novo e-mail não está vinculado a outra conta. Caso esteja disponível, prossegue com a validação dos dados e envia o código de confirmação para o novo e-mail informado. |

**Fluxo Alternativo - Dados inválidos** 
| Ator | Sistema |
|------------------|-----------|
| 1. No passo 5 do fluxo principal, o usuário deixa campos obrigatórios em branco ou insere dados inválidos (como uma senha fraca ou CPF mal formatado).| 2. O sistema exibe uma mensagem de erro indicando os campos com problemas e destaca visualmente os mesmos.|
| 3. O usuário corrige e preenche os campos novamente. | 4. O sistema realiza uma nova validação. Caso todos os dados estejam corretos, o sistema envia um e-mail com o código de confirmação para o e-mail informado.|

**Pós-condições:** Conta de locatário criada e usuário autenticado, com acesso liberado à busca e reserva de embarcações. <br> <br>

                                                                                                                       
### Caso de Uso AFILIAR-SE (LOCADOR)
**Ator:** Locador <br>
**Pré-condições:** O usuário acessa a plataforma e ainda não possui uma conta cadastrada na plataforma. <br>

**Fluxo Básico**
| Ator | Sistema |
|------------------|-----------|
| 1. O usuário acessa a plataforma e clica em “Cadastrar”. | 2.	O sistema exibe o formulário de cadastro, com a opção de escolher entre “Locador” e “Locatário”. A opção “Locador” vem selecionada por padrão. |
| 3. O usuário preenche o formulário com seus dados, anexa documento de identidade e clica em “Cadastrar-se”. | 4. O sistema valida os dados pessoais (nome, formato da senha, aceite dos termos de uso) e envia um e-mail com código de confirmação. Dados sensíveis (como conta bancária e documento de identidade) são encaminhados à equipe de validação manual. |
| 5. O usuário insere o código recebido por e-mail e clica em “Confirmar”. | 6. O sistema valida o código. Se válido, finaliza o cadastro, redireciona o usuário para a tela principal, e exibe um pop-up informando que o perfil está em análise de validação. |

**Fluxo Alternativo - Documentos recusados**
| Ator | Sistema |
|------------------|-----------|
| 1. Após o passo 6 do fluxo principal, o usuário aguarda o retorno da validação de seus documentos.| 2. O sistema realiza a validação e detecta inconsistências ou erros nos documentos enviados. O status do cadastro como Locador é alterado para "Incompleto". Os motivos da recusa são exibidos ao usuário (como documento ilegível, divergência de dados ou ausência de conta bancária). |
| 3. O usuário corrige ou reenvia os documentos solicitados e submete novamente para validação. | 4. O sistema reencaminha os documentos para a equipe de validação. |

**Pós-condições:** Conta de locador criada, com o status “em análise” até aprovação da verificação. Após aprovação, o locador pode cadastrar e publicar embarcações. <br> <br>


### Caso de Uso AVALIAR (LOCATÁRIO)
**Ator:** Locatário <br>
**Pré-condições:** A reserva foi concluída com sucesso (check-out realizado). <br>

**Fluxo Básico**
| Ator | Sistema |
|------------------|-----------|
| 1. O usuário acessa a seção “Minhas Reservas” e seleciona a reserva desejada para avaliar. Por protocolo, somente reservas finalizadas há no máximo 30 dias estão disponíveis para avaliação. | 2. O sistema verifica a elegibilidade da reserva. Caso esteja dentro do prazo, exibe um formulário de avaliação com campos para comentário e nota. Se uma avaliação já tiver sido feita, o sistema carrega os dados anteriormente salvos para possível edição (se permitido). |
| 3. O usuário escreve um comentário e atribui uma nota ao locador e à embarcação. Em seguida, clica no botão “Avaliar”. | 4. O sistema realiza a validação do conteúdo textual, identificando possíveis xingamentos ou termos ofensivos explícitos. Se o conteúdo for adequado, a avaliação é salva e exibida no perfil do locador e/ou na página da embarcação correspondente. |

**Fluxo Alternativo - Documentos recusados**
| Ator | Sistema |
|------------------|-----------|
| 1. Na etapa 3, o usuário escreve um comentário com linguagem ofensiva explícita e tenta enviar a avaliação.| 2. O sistema realiza a validação do conteúdo textual e detecta termos inadequados (palavrões e xingamentos). O envio da avaliação é bloqueado. Exibindo uma mensagem de alerta ao usuário. |
| 3. O usuário edita o comentário e tenta reenviar a avaliação. | 4. O sistema reanálise o conteúdo. Se agora estiver dentro dos padrões, prossegue com o fluxo principal: salva a avaliação e a exibe no perfil correspondente. |

**Pós-condições:** Avaliação registrada e visível no perfil do locador e/ou embarcação avaliada. <br> <br>


### Caso de Uso AVALIAR (LOCADOR)
**Ator:** Locador <br>
**Pré-condições:** A reserva foi concluída com sucesso (check-out realizado). <br>

**Fluxo Básico**
| Ator | Sistema |
|------------------|-----------|
| 1. O usuário acessa a seção “Minhas Reservas” e seleciona a reserva desejada para avaliar. Por protocolo, somente reservas finalizadas há no máximo 30 dias estão disponíveis para avaliação. | 2. O sistema verifica a elegibilidade da reserva. Caso esteja dentro do prazo, exibe um formulário de avaliação com campos para comentário e nota. Se uma avaliação já tiver sido feita, o sistema carrega os dados anteriormente salvos para possível edição (se permitido). |
| 3. O usuário escreve um comentário e atribui uma nota ao locatário. Em seguida, clica no botão “Avaliar”. | 4. O sistema realiza a validação do conteúdo textual, identificando possíveis xingamentos ou termos ofensivos explícitos. Se o conteúdo for adequado, a avaliação é salva e exibida no perfil do locatário. |

**Fluxo Alternativo - Comentário com Linguagem Inadequada**
| Ator | Sistema |
|------------------|-----------|
| 1. Na etapa 3, o usuário escreve um comentário com linguagem ofensiva explícita e tenta enviar a avaliação. | 2. O sistema realiza a validação do conteúdo textual e detecta termos inadequados (palavrões e xingamentos). O envio da avaliação é bloqueado. Exibindo uma mensagem de alerta ao usuário. |
| 3. O usuário edita o comentário e tenta reenviar a avaliação. | 4. O sistema reanálise o conteúdo. Se agora estiver dentro dos padrões, prossegue com o fluxo principal: salva a avaliação e a exibe no perfil correspondente. |

**Pós-condições:** Avaliação registrada e visível no perfil do locatário avaliado. <br> <br>


### Caso de Uso RESERVAR
**Atores:** Locatário e Instituição Financeira
**Pré-condições:** O locatário deve estar logado no sistema e a embarcação estar disponível nas datas selecionadas.

**Fluxo Básico**
| Ator | Sistema |
|------------------|-----------|
| 1. O locatário seleciona a embarcação desejada, define as datas e clica em “Reservar”. | 2. O sistema calcula o valor e exibe as condições de pagamento. |
| 3. O locatário seleciona a forma de pagamento de sua preferência. | 4. O sistema redireciona para o gateway de pagamento. |
| 5. A instituição financeira processa o pagamento. | 6. O sistema confirma a reserva. |

**Fluxo Alternativo - Pagamento Recusado**
| Ator | Sistema |
|------------------|-----------|
| 1. No passo 5 do fluxo básico, a instituição financeira não consegue processar o pagamento. | 2. O sistema exibe uma mensagem de falha no pagamento. |
| 3. O locatário tenta novamente, com a mesma forma de pagamento ou uma alternativa. | |

**Pós-condições:** Reserva registrada com sucesso e pagamento confirmado. <br> <br>


### Caso de Uso CANCELAR RESERVA (LOCATÁRIO)
**Atores:** Locatário
**Pré-condições:** A reserva foi confirmada, mas a data de início (check-in) não chegou.

**Fluxo Básico**
| Ator | Sistema |
|------------------|-----------|
| 1. O locatário acessa a seção “Minhas Reservas” e seleciona a reserva que deseja cancelar. | 2. O sistema verifica se a data de check-in ainda não chegou. Caso positivo, exibe a opção “Cancelar Reserva”. |
| 3. O locatário clica em “Cancelar Reserva”. | 4. O sistema exibe uma solicitação de confirmação. |
| 5. O locatário confirma o cancelamento. | 6. O sistema envia uma notificação à instituição financeira para iniciar o processo de reembolso (integral ou parcial, conforme a política de cancelamento). O locador também é notificado sobre o cancelamento. |

**Fluxo Alternativo - Reembolso parcial**
| Ator | Sistema |
|------------------|-----------|
| 1. O locatário realiza o cancelamento dentro de um prazo em que a política prevê reembolso parcial | 2. O sistema calcula o valor conforme a política de reembolso e exibe uma mensagem informando o valor a ser reembolsado, conforme a política de cancelamento. |
| 3. O locatário confirma o cancelamento. | 4. O sistema prossegue com o cancelamento e aciona a instituição financeira para processar o reembolso parcial. |

**Pós-condições:** Reserva cancelada. Reembolso iniciado (total ou parcial) e locador notificado. <br> <br>

### Caso de Uso CANCELAR RESERVA (LOCADOR)
**Ator:** Locador e Instituição Financeira.
**Pré-condições:** A reserva foi confirmada, mas a data de check-in ainda não chegou.

**Fluxo Básico**
| Ator | Sistema |
|------------------|-----------|
| 1. O locador acessa a seção “Minhas Reservas” e seleciona a reserva que deseja cancelar | 2. O sistema verifica se a data de check-in ainda não chegou. Caso positivo, exibe a opção “Cancelar Reserva”. |
| 3. O locador clica em “Cancelar Reserva”. | 4. O sistema exibe uma solicitação de confirmação. |
| 5. O locatário confirma o cancelamento. | 6. O sistema envia uma notificação à instituição financeira para iniciar o processo de reembolso integral ao locatário. O locatário também é notificado sobre o cancelamento. |

**Fluxo Alternativo - Falha na comunicação com a Instituição Financeira**
| Ator | Sistema |
|------------------|-----------|
| 1. A instituição financeira aguarda a notificação do sistema.  | 2. O sistema tenta notificar a instituição financeira, mas ocorre uma falha na integração. O sistema exibe uma mensagem de erro ao usuário. |
| 3. O locatário seleciona “Mais Detalhes”. | 4. O sistema exibe a mensagem: “Cancelamento registrado, mas houve um erro no processamento do reembolso. O suporte foi notificado.” |  | 5. O sistema registra automaticamente um ticket contendo o erro. |

**Pós-condições:** Reserva cancelada, reembolso integral processado para o locatário e histórico de reservas atualizado no perfil do locador. <br> <br>


### Caso de Uso CHECK-IN
**Ator:** Locatário e locador. 
**Pré-condições:** A reserva está ativa e a data do check-in da locação chegou. 

**Fluxo Básico**
| Ator | Sistema |
|------------------|-----------|
| 1. O locatário chega ao local da embarcação no horário agendado e acessa a seção “Minhas Reservas”, selecionando a reserva do check-in em questão. | 2. O sistema notifica o locador sobre o check-in do locatário. |
| 3. O locador autoriza a realização do check-in, confirmando o início da utilização da embarcação por parte do locatário. | 4. O sistema registra o check-in e marca a reserva como "Em andamento". |

**Fluxo Alternativo (Atraso do Locador)**
| Ator | Sistema |
|------------------|-----------|
| 1. O locador ainda não chegou no local ou não confirmou o check-in. | 2. O sistema exibe ao locatário: “Aguardando confirmação do locador para iniciar o check-in”. |
| 3. O usuário decide em acionar o suporte da plataforma ou aguardar. | |

**Pós-condições**: Check-in registrado, a embarcação está liberada para uso e a reserva passa a ser considerada “Em andamento”. <br> <br>

### Caso de Uso CHECK-OUT
**Ator:** Locatário e locador. 
**Pré-condições:** A reserva está em andamento e o período contratual terminou. 

**Fluxo Básico**
| Ator | Sistema |
|------------------|-----------|
| 1. O locatário retorna à embarcação ao local combinado e acessa a seção “Minhas Reservas”, selecionando a reserva do check-out em questão. | 2. O sistema notifica o locador sobre o check-out do locatário. |
| 3. O locador autoriza a realização do check-out.  | 4. O sistema registra o check-out, marca a reserva como "Finalizada". O sistema libera a opção de avaliação. |

**Fluxo Alternativo (Locador ausente)**
| Ator | Sistema |
|------------------|-----------|
| 1. O locatário chegou no destino do check-out, mas o locador não está presente. | 2. O sistema orienta o locatário a registrar fotos e finalizar sua parte do processo. |
| 3. O locador poderá confirmar posteriormente ou abrir uma disputa.| |

**Fluxo Alternativo (Divergência sobre o estado da embarcação)**
| Ator | Sistema |
|------------------|-----------|
| 1. O locatário devolve a embarcação em condições diferentes do que o locador alega. | 2. O sistema orienta a registrar imagens e comentários. |
| | 3. Caso haja disputa, a plataforma entra em contato com ambas as partes. | 

**Pós-condições**: Check-out realizado, reserva finalizada e avaliações disponíveis para preenchimento. <br> <br>


### Caso de Uso GERENCIAR ANÚNCIO
**Ator:** Locador
**Pré-condições:** Locador autenticado na plataforma.

**Fluxo Básico**
| Ator | Sistema |
|------------------|-----------|
| 1. O locador acessa sua área de anúncios. | 2. O sistema retorna os anúncios já cadastrados e opções de alteração. |
| 3. O locador escolhe entre publicar, editar ou remover um anúncio, inserindo ou alterando informações da embarcação. Por final, salva as alterações.  | 4. O sistema registra ou atualiza o anúncio, informando uma mensagem de sucesso ou erro. |

**Fluxo Alternativo - Dados inválidos**
| Ator | Sistema |
|------------------|-----------|
| 1. O locador ao preencher o formulário, deixa campos obrigatórios em branco. | 2. O sistema exibe mensagem de erro, delimitando os campos em questão. |
| 3. O locador preenche os campos em branco.  | |

**Fluxo Alternativo - Tentativa de remoção de anúncio com reserva ativa**
| Ator | Sistema |
|------------------|-----------|
| 1. O locador tenta remover um anúncio vinculado a uma reserva futura ou em andamento. | 2. O sistema bloqueia a ação e exibe: “Este anúncio não pode ser removido, pois está vinculado a uma reserva ativa.” |

**Pós-condições**: Anúncio criado ou atualizado com sucesso.

<summary><h3>3.3 Diagrama de Estados</h3></summary>

![image](https://github.com/user-attachments/assets/c915ca4e-aef1-4bf1-9133-5beeedb8049b)

### 3.4 Protótipo

TELA DE LOGIN

![image](https://github.com/user-attachments/assets/721b6d98-9b2d-4cc1-ad28-eb92cb7985b1)

CADASTRO (LOCADOR)

![image](https://github.com/user-attachments/assets/27834345-4fa5-4e19-a9ee-80a715fb861c)

CADASTRO (LOCATÁRIO)

![image](https://github.com/user-attachments/assets/600a71e9-6f88-491b-bf17-c9d9ad395eae)

PÁGINA PRINCIPAL

![image](https://github.com/user-attachments/assets/da4069e6-0819-472b-9931-3a5911926e5a)

RESERVAR

![image](https://github.com/user-attachments/assets/ce9a8642-cd07-4894-bfb9-82a2e1485d95)

ÁREA DO LOCATÁRIO

![image](https://github.com/user-attachments/assets/746e7e5c-e9ac-4740-898c-dd4a73f63e99)

ÁREA DO LOCADOR

![image](https://github.com/user-attachments/assets/3cbe8403-d476-44fe-9879-5b4257e5fcb3)

CANCELAR RESERVA (LOCADOR)

![image](https://github.com/user-attachments/assets/ec6b0377-34b1-4657-ac1d-dfe28feb072a)

CANCELAR RESERVA (LOCATÁRIO)

![image](https://github.com/user-attachments/assets/fca987ca-fac5-4bfa-add6-c2d50de299d2)

AVALIAR (LOCATÁRIO)

![image](https://github.com/user-attachments/assets/5aaaf4cd-3383-4b42-b151-52050ba25218)

AVALIAR (LOCADOR)

![image](https://github.com/user-attachments/assets/ea4dc571-ee3f-4e76-b7d4-31560ee34080)

PAGAMENTO

![image](https://github.com/user-attachments/assets/e4f575a0-daa0-4b08-aab4-aaa0753b23d9)

### 3.5 Requisitos Funcionais

| **ID RF** | **Descrição**                                                                 |
|-----------|--------------------------------------------------------------------------------|
| RF01      | O sistema deve permitir que o usuário se cadastre como Locador ou Locatário.  |
| RF02      | O sistema deve permitir que Locadores publiquem, editem e removam anúncios.   |
| RF03      | O sistema deve permitir que Locatários realizem reservas de embarcações.      |
| RF04      | O sistema deve permitir que Locatários e Locadores realizem check-in e check-out. |
| RF05      | O sistema deve permitir o cancelamento de reservas por ambas as partes.       |
| RF06      | O sistema deve processar reembolsos automaticamente conforme a política de cancelamento. |
| RF07      | O sistema deve permitir que Locadores avaliem Locatários e vice-versa após o check-out. |
| RF08      | O sistema deve notificar as partes envolvidas em cada etapa da reserva.       |
| RF09      | O sistema deve registrar e exibir o histórico de avaliações de usuários.      |
| RF10      | O sistema deve permitir à Instituição Financeira intermediar os pagamentos e reembolsos. |

### 3.6 Requisitos Não Funcionais

| **ID RNF** | **Descrição**                                                                                      | **Classificação**         |
|------------|-----------------------------------------------------------------------------------------------------|----------------------------|
| RNF01      | O sistema deve estar disponível 24 horas por dia, 7 dias por semana.                               | Disponibilidade            |
| RNF02      | O sistema deve responder a qualquer requisição em até 2 segundos.                                  | Desempenho                 |
| RNF03      | Os dados dos usuários devem ser armazenados de forma criptografada.                                | Segurança                  |
| RNF04      | O sistema deve ser acessível por navegadores modernos e dispositivos móveis.                       | Usabilidade/Portabilidade  |
| RNF05      | O sistema deve realizar backups automáticos diariamente.                                           | Confiabilidade             |
| RNF06      | A plataforma deve seguir as normas da LGPD para tratamento de dados pessoais.                      | Regulamentação/Segurança   |
| RNF07      | A interface do sistema deve seguir padrões de acessibilidade (ex: contraste, navegação por teclado).| Usabilidade/Acessibilidade |
| RNF08      | O sistema deve suportar até 10 mil usuários simultâneos.                                           | Escalabilidade             |
| RNF09      | A aplicação deve ser desenvolvida utilizando arquitetura de microsserviços.                        | Arquitetura                |
| RNF10      | O sistema deve ter logs de todas as operações críticas (check-in, check-out, pagamento etc).       | Auditabilidade/Segurança   |

