# Figura 5.1 – Diagrama de Componentes

![image](https://github.com/user-attachments/assets/23fa5bc2-276d-4de1-89e4-467e2c921714)

# 5.2 Especificação de Táticas e padrões de projeto e arquitetura para decisão de projeto

A arquitetura da plataforma é baseada nos princípios da arquitetura orientada a serviços (SOA) e modelo MVC, promovendo escalabilidade, reuso e separação de responsabilidades. Para assegurar os atributos de qualidade como disponibilidade, desempenho e manutenibilidade, adotamos as seguintes táticas e padrões:

## Táticas Arquiteturais

### * Tática de Disponibilidade:
  * Monitoramento e Diagnóstico: Logs são gerados em cada requisição feita à API, e há integração com ferramentas de monitoramento (como Grafana/Prometheus em versões futuras).
  * Timeouts e Requisições Idempotentes: Para garantir que falhas não causem efeitos colaterais duplicados em reservas ou pagamentos.

### * Tática de Desempenho:
  * Cache Local: Dados como embarcações populares e histórico de reservas recentes podem ser armazenados temporariamente para reduzir a latência de acesso.
  * Balanceamento de carga (futuramente): A arquitetura está preparada para distribuição de requisições em múltiplas instâncias do serviço.

### * Tática de Segurança:
  * Autenticação e Autorização: As APIs são protegidas com JWT, e cada rota é autorizada por tipo de ator (Locatário, Proprietário, Instituição Financeira).
  * Criptografia de Dados Sensíveis: Dados pessoais e financeiros são armazenados e transmitidos com criptografia.

### * Tática de Manutenibilidade:
  * Modularização: Componentes bem definidos (Usuários, Embarcações, Reservas, Pagamentos) facilitam a manutenção isolada.
  * Interfaces desacopladas: Uso de interfaces e contratos bem definidos para permitir substituição e testes isolados.

## Padrões de Projeto

* MVC (Model-View-Controller): Adotado principalmente no front-end e back-end para garantir separação entre dados, regras de negócio e interface.
* Repository Pattern: Isola o acesso a dados em repositórios, facilitando testes e mudanças no mecanismo de persistência.
* Factory Method: Para criação de instâncias de entidades como Reserva e TransacaoPagamento com validações centralizadas.
* Observer Pattern: Possível aplicação no envio de notificações por e-mail ou push, quando o status da reserva muda.
* DTO (Data Transfer Object): Minimiza o acoplamento entre as camadas de controle e serviço, e evita exposição direta dos modelos do banco.

## Padrões Arquiteturais
  * RESTful Services: Interface de comunicação entre o front-end e os serviços, respeitando verbos HTTP, status codes e URIs bem definidas.
  * Microkernel (Plugin Architecture): A arquitetura prevê possíveis extensões, como aluguel por hora, serviços extras (ex: churrasqueiras, marinheiros), que poderão ser acoplados como plugins de lógica adicional.

---

Esse conjunto de decisões arquiteturais e de projeto visa garantir que a plataforma seja robusta, segura e preparada para evoluções futuras com o mínimo de impacto técnico.