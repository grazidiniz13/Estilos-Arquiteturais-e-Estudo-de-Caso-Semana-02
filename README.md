# Estudo de Caso: Escolha de Estilos Arquiteturais

Estudo de caso teórico e de modelagem (100% conceitual, sem código) analisando três sistemas fictícios — **E-commerce**, **App Bancário** e **Jogo Multiplayer** — com foco em requisitos não-funcionais críticos, escolha fundamentada de estilos arquiteturais, *trade-offs* e contexto de negócio.

## Organização do Repositório

* `README.md`: Visão geral do projeto, resumo das decisões arquiteturais e reflexão.
* `docs/docs-estudo-de-caso.pdf`: Documentação completa e detalhada da análise dos 3 sistemas e justificativas.
* `slides/`: Apresentação em PDF utilizada na defesa oral em sala.
* `diagramas/diagrama-jogo-multiplayer.pdf`: Diagrama visual de alto nível mostrando a comunicação do **Jogo Multiplayer** (bônus).

---

## Parte 1 – Análise dos Sistemas e Requisitos Não-Funcionais Críticos

| Sistema | Contexto do Domínio | Requisitos Não-Funcionais Críticos |
| :--- | :--- | :--- |
| **E-commerce** | Plataforma de compras online com catálogo, carrinho, checkout e pagamentos, sujeita a picos bruscos de acesso (como *Black Friday*). | Alta escalabilidade horizontal, tolerância a falhas e consistência eventual. |
| **App Bancário** | Aplicativo financeiro para consulta de saldo, transferências (Pix/TED), pagamentos e gestão de contas sob rigor regulatório. | Segurança extrema, consistência forte (ACID) e auditoria. |
| **Jogo Multiplayer** | Jogo competitivo/cooperativo em tempo real com salas de matchmaking, ações simultâneas e estado compartilhado entre jogadores. | Latência ultrabaixa, comunicação em tempo real e sincronização de estado. |

---

## Parte 2 – Escolha de Estilos Arquiteturais e Justificativas

* **E-commerce → Microsserviços (com comunicação assíncrona por eventos)**
  * **Justificativa:** Permite escalar independentemente apenas os módulos sob alta demanda (como catálogo, carrinho e checkout) durante picos sazonais e dá autonomia para equipes distintas realizarem *deploys* sem acoplamento.
  * **Trade-off:** Eleva a complexidade operacional, de rede, monitoramento distribuído e consistência eventual, exigindo maturidade em DevOps.

* **App Bancário → Monolito Modular**
  * **Justificativa:** Prioriza transações ACID coesas, consistência forte nos saldos, controle centralizado de segurança e facilidade de auditoria, evitando a complexidade e o risco de transações distribuídas no núcleo financeiro.
  * **Trade-off:** Exige disciplina arquitetural rigorosa para manter as fronteiras entre módulos bem isoladas e evitar acoplamento excessivo ao longo do crescimento.

* **Jogo Multiplayer → Cliente-Servidor em Tempo Real (WebSocket / UDP)**
  * **Justificativa:** Utiliza conexões persistentes e um servidor de partida autoritativo para garantir baixa latência e sincronização rápida de estado em memória, evitando a sobrecarga de encadear múltiplas chamadas HTTP entre microsserviços a cada ação do jogador.
  * **Trade-off:** Exige gestão cuidadosa de sessões ativas, balanceamento de partidas em tempo real e recuperação rápida em caso de oscilação de rede.

---

## Parte 3 – Apresentação e Diagrama de Comunicação (Bônus)

* **Apresentação Oral:** Os slides de apoio sintetizando as decisões e *trade-offs* estão disponíveis na pasta `slides/`.
* **Diagrama de Alto Nível (Jogo Multiplayer):** Disponível em `diagramas/diagrama-jogo-multiplayer.pdf`, ilustrando o fluxo entre **Cliente do Jogador**, **Serviço de Matchmaking & Sessão**, **Servidor de Partida Autoritativo**, **Cache em Memória (Redis)** e **Banco de Dados Principal**.

---

## Parte 4 – Reflexão: Por que Não Existe "Bala de Prata"?

Na engenharia de software, não existe uma arquitetura única perfeita para todos os cenários porque **toda decisão arquitetural envolve trade-offs**: resolver um problema (como escalabilidade extrema ou autonomia de times) inevitavelmente introduz outro custo (como maior complexidade operacional, latência de rede ou curva de manutenção).

Além dos requisitos técnicos, o **contexto de negócio** orienta diretamente a escolha do estilo:
* **Orçamento:** Arquiteturas distribuídas exigem mais infraestrutura, observabilidade e automação, o que pode inviabilizar projetos com verba enxuta.
* **Tamanho e maturidade da equipe:** Um time pequeno ganha produtividade com um Monolito Modular bem organizado, enquanto grandes equipes divididas por domínio aproveitam melhor os Microsserviços.
* **Tempo de mercado (*time-to-market*):** Validar rapidamente um produto pede simplicidade estrutural inicial, deixando a distribuição avançada para quando houver demanda real comprovada.

Assim como a planta de uma casa, desenhar a arquitetura antes de codificar evita retrabalho, antecipa gargalos e cria uma linguagem visual comum entre a equipe técnica, gestores e *stakeholders*.
