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


| **Ator**         | Locador |
|------------------|---------|
| **Pré-condições**| A reserva foi concluída com sucesso (check-out realizado). |
| **Fluxo básico** | 1. O locador acessa a seção de avaliações. <br> 2. Visualiza a lista de reservas finalizadas. <br> 3. Escolhe a reserva que deseja avaliar. <br> 4. Atribui uma nota ao locatário. <br> 5. Escreve um comentário sobre o comportamento do locatário durante a locação (ex: pontualidade, cuidado com a embarcação, comunicação). <br> 6. Clica em “Enviar Avaliação”. <br> 7. O sistema salva a avaliação e a exibe no perfil do locatário. |
| **Fluxo alternativo 1 – Reserva ainda não concluída** | 3a. O sistema detecta que a reserva ainda está em andamento. <br> 3b. Exibe a mensagem: “A avaliação só pode ser feita após o check-out.” |
| **Pós-condições** | Avaliação registrada e visível no perfil do locatário avaliado. |

RESERVAR

| **Atores**       | Locatário, Instituição Financeira |
|------------------|------------------------------------|
| **Pré-condições**| O locatário está logado e a embarcação está disponível nas datas selecionadas. |
| **Fluxo básico** | 1. O locatário seleciona a embarcação desejada e define as datas. <br> 2. Clica em “Reservar”. <br> 3. O sistema calcula o valor e exibe as condições de pagamento. <br> 4. O locatário escolhe a forma de pagamento. <br> 5. O sistema redireciona para o gateway de pagamento. <br> 6. O pagamento é processado. <br> 7. O sistema confirma a reserva. |
| **Fluxo alternativo 1 – Pagamento recusado** | 6a. O sistema exibe mensagem de falha no pagamento. <br> 6b. O locatário pode tentar novamente com outra forma. |
| **Fluxo alternativo 2 – Embarcação não disponível** | 1a. O sistema informa que a embarcação já está reservada para o período. |
| **Pós-condições** | Reserva registrada e pagamento confirmado. |

CANCELAR RESERVA (LOCATÁRIO)

| **Atores**       | Locatário, Instituição Financeira |
|------------------|------------------------------------|
| **Pré-condições**| A reserva foi confirmada, mas a data de início ainda não chegou. |
| **Fluxo básico** | 1. O locatário acessa sua lista de reservas. <br> 2. Seleciona a reserva que deseja cancelar. <br> 3. Clica em “Cancelar Reserva”. <br> 4. O sistema solicita confirmação. <br> 5. Após confirmação, o sistema cancela a reserva. <br> 6. O sistema notifica a Instituição Financeira para iniciar o processo de reembolso (integral ou parcial, conforme política). <br> 7. O locador é notificado sobre o cancelamento. |
| **Fluxo alternativo 1 – Cancelamento fora do prazo** | 3a. O sistema detecta que o prazo para cancelamento expirou. <br> 3b. Exibe a mensagem: “Não é possível cancelar a reserva. O prazo permitido foi excedido.” |
| **Fluxo alternativo 2 – Erro técnico no momento do cancelamento** | 4a. O usuário confirma o cancelamento. <br> 4b. O sistema tenta processar o cancelamento, mas ocorre uma falha interna (ex: timeout, erro de banco de dados). <br> 4c. O sistema exibe a mensagem: “Não foi possível concluir o cancelamento. Tente novamente ou entre em contato com o suporte.” |
| **Pós-condições** | Reserva cancelada. Reembolso iniciado (total ou parcial) e locador notificado. |

CANCELAR RESERVA (LOCADOR)

| **Ator**         | Locador |
|------------------|---------|
| **Pré-condições**| A reserva foi confirmada, mas a data de início ainda não chegou. |
| **Fluxo básico** | 1. O locador acessa sua lista de reservas. <br> 2. Seleciona a reserva que deseja cancelar. <br> 3. Clica em “Cancelar Reserva”. <br> 4. O sistema solicita confirmação. <br> 5. Após confirmação, o sistema cancela a reserva. <br> 6. O sistema notifica a Instituição Financeira para processar o reembolso integral ao locatário. <br> 7. O locatário é notificado sobre o cancelamento. |
| **Fluxo alternativo 1 – Cancelamento fora do prazo técnico (erro ou instabilidade)** | 3a. O sistema detecta instabilidade ou impossibilidade de processar o cancelamento. <br> 3b. Exibe mensagem informando erro e orienta a tentar novamente ou contatar o suporte. |
| **Fluxo alternativo 2 – Falha na comunicação com a Instituição Financeira** | 6a. O sistema tenta notificar a Instituição Financeira para o reembolso, mas ocorre uma falha na integração. <br> 6b. O sistema exibe a mensagem: “Cancelamento registrado, mas houve um erro no processamento do reembolso. O suporte foi notificado.” <br> 6c. O erro é registrado e um ticket automático é gerado para análise da equipe técnica. |
| **Pós-condições** | Reserva cancelada. Reembolso integral processado para o locatário. Histórico atualizado no perfil do locador. |

CHECK-IN (LOCATARIO)

| **Ator**         | Locatário |
|------------------|-----------|
| **Pré-condições**| A reserva está ativa e a data/hora de início da locação foi atingida. |
| **Fluxo básico** | 1. O locatário chega ao local da embarcação no horário agendado. <br> 2. Acessa a área de check-in da reserva na plataforma. <br> 3. Aguarda a confirmação de presença e autorização do locador. <br> 4. Confirma o início da utilização na plataforma. <br> 5. O sistema registra o check-in e marca a reserva como "Em andamento". |
| **Fluxo alternativo 1 – Atraso do locador** | 2a. O locador ainda não chegou ao local ou não confirmou presença. <br> 2b. O sistema exibe: “Aguardando confirmação do locador para iniciar o check-in.” <br> 2c. O locatário pode acionar suporte ou aguardar. |
| **Fluxo alternativo 2 – Problemas na embarcação identificados** | 3a. O locatário encontra problemas na embarcação e opta por não confirmar o check-in. <br> 3b. O sistema oferece a opção de registrar a ocorrência e solicitar ajuda da plataforma. |
| **Pós-condições** | Check-in registrado. A embarcação está liberada para uso e a reserva passa a ser considerada “Em andamento”. |

CHECK-IN (LOCADOR)

| **Ator**         | Locador |
|------------------|---------|
| **Pré-condições**| A reserva está ativa e a data/hora de início da locação foi atingida. |
| **Fluxo básico** | 1. O locador chega ao local da embarcação no horário agendado. <br> 2. Acessa a área de check-in da reserva na plataforma. <br> 3. Verifica a presença do locatário e as condições da embarcação. <br> 4. Confirma o início da utilização na plataforma. <br> 5. O sistema registra o check-in e marca a reserva como "Em andamento". |
| **Fluxo alternativo 1 – Atraso do locatário** | 2a. O locatário ainda não chegou ao local. <br> 2b. O sistema exibe: “Aguardando confirmação do locatário para iniciar o check-in.” <br> 2c. O locador pode contatar o locatário ou aguardar o tempo de tolerância. |
| **Fluxo alternativo 2 – Locatário não aparece** | 3a. O locador aguarda por um período definido (ex: 30 minutos) e o locatário não aparece. <br> 3b. O sistema oferece a opção de registrar ausência e cancelar a reserva por “no-show”, aplicando políticas previstas. |
| **Pós-condições** | Check-in registrado com sucesso e uso da embarcação iniciado. Reserva marcada como "Em andamento". |

CHECK-OUT (LOCATARIO)

| **Ator**         | Locatário |
|------------------|-----------|
| **Pré-condições**| A reserva está em andamento e o período contratado chegou ao fim. |
| **Fluxo básico** | 1. O locatário retorna a embarcação ao local combinado. <br> 2. Acessa a área de check-out na plataforma. <br> 3. Confirma o término da utilização. <br> 4. Aguarda a confirmação do locador. <br> 5. O sistema registra o check-out. <br> 6. A plataforma libera a opção de avaliação. |
| **Fluxo alternativo 1 – Locador ausente** | 4a. O locador não está presente para confirmar o check-out. <br> 4b. O sistema orienta o locatário a registrar fotos e finalizar sua parte do processo. <br> 4c. O locador poderá confirmar posteriormente ou abrir uma disputa. |
| **Fluxo alternativo 2 – Divergência sobre o estado da embarcação** | 3a. O locatário devolve a embarcação em condições diferentes do que o locador alega. <br> 3b. O sistema orienta a registrar imagens e comentários. <br> 3c. Caso haja disputa, a plataforma entra em contato com ambas as partes. |
| **Pós-condições** | Check-out realizado. Reserva finalizada. Avaliações disponíveis para preenchimento. |

CHECK-OUT (LOCADOR)

| **Ator**         | Locador |
|------------------|---------|
| **Pré-condições**| A reserva está em andamento e o período contratado chegou ao fim. |
| **Fluxo básico** | 1. O locador recebe a embarcação devolvida pelo locatário. <br> 2. Acessa a área de check-out na plataforma. <br> 3. Verifica o estado da embarcação. <br> 4. Confirma o término da reserva. <br> 5. O sistema registra o check-out. <br> 6. A plataforma libera a opção de avaliação. |
| **Fluxo alternativo 1 – Danos na embarcação** | 3a. O locador identifica danos ou anormalidades. <br> 3b. Registra o ocorrido na plataforma com fotos e comentários. <br> 3c. O sistema inicia processo de disputa ou encaminha para o suporte. |
| **Fluxo alternativo 2 – Locatário ausente no momento da devolução** | 2a. O locador vai até o local combinado e o locatário não aparece. <br> 2b. O sistema orienta o locador a registrar a tentativa de recebimento e aguardar um período definido. <br> 2c. Caso o locatário não se manifeste, o sistema marca como devolução incompleta e abre disputa. |
| **Pós-condições** | Check-out registrado. Reserva finalizada. Avaliações liberadas. Eventuais disputas encaminhadas, se aplicável. |

GERENCIAR ANÚNCIO

| **Ator**         | Locador |
|------------------|---------|
| **Pré-condições**| Locador autenticado na plataforma. |
| **Fluxo básico** | 1. O locador acessa sua área de anúncios. <br> 2. Escolhe entre publicar, editar ou remover um anúncio. <br> 3. Insere ou altera informações da embarcação (fotos, descrição, preço, disponibilidade). <br> 4. Salva as alterações. <br> 5. O sistema atualiza o anúncio. |
| **Fluxo alternativo 1 – Dados inválidos** | 3a. O locador deixa campos obrigatórios em branco. <br> 4a. O sistema exibe mensagem de erro. |
| **Fluxo alternativo 2 – Tentativa de remoção de anúncio com reserva ativa** | 2a. O locador tenta remover um anúncio vinculado a uma reserva futura ou em andamento. <br> 2b. O sistema bloqueia a ação e exibe: “Este anúncio não pode ser removido, pois está vinculado a uma reserva ativa.” |
| **Fluxo alternativo 3 – Erro de conexão ou falha de sistema** | 4a. O locador preenche tudo corretamente e clica em "Salvar", mas ocorre um erro interno. <br> 4b. O sistema exibe: “Erro ao salvar o anúncio. Tente novamente ou contate o suporte.” <br> 4c. As alterações são armazenadas localmente (cache) e o sistema oferece tentativa posterior automática. |
| **Pós-condições** | Anúncio criado ou atualizado com sucesso. |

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

