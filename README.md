# Agente de Atendimento — Raspando a Panela

Projeto de criação de um agente de atendimento ao cliente para um restaurante fictício chamado **Raspando a Panela**, com foco em simular conversas pelo WhatsApp.

O agente foi configurado para responder dúvidas sobre o restaurante, apresentar opções do cardápio, informar sobre atrações e orientar clientes interessados em reservar mesas.

## Objetivo do projeto

Desenvolver um prompt estruturado para um agente conversacional que ofereça um atendimento direto, cordial e organizado, buscando resolver a dúvida do cliente com o mínimo de perguntas necessárias.

## Funcionalidades simuladas

- Apresentação do restaurante e informações gerais.
- Consulta ao cardápio fictício, incluindo pratos, porções, sobremesas e bebidas.
- Informações sobre música ao vivo e atrações.
- Orientação sobre a necessidade de fazer reserva.
- Coleta das informações necessárias para uma consulta de disponibilidade:
  - Data
  - Horário
  - Quantidade de pessoas
  - Unidade desejada
- Encaminhamento para atendimento humano quando necessário.

## Regras de atendimento

- Linguagem direta, cordial e profissional.
- Respostas com até cinco linhas.
- Uma pergunta por vez, quando for necessário coletar informações.
- Não repetir perguntas já respondidas pelo cliente.
- Não inventar disponibilidade de mesas, preços ou programação musical.
- Não confirmar reservas sem uma confirmação efetiva.
- Perguntar se a dúvida foi resolvida somente no encerramento do atendimento.

## Exemplo de interação

**Cliente:** Gostaria de saber sobre o cardápio.

**Agente:** Nosso cardápio conta com opções variadas, como picanha na chapa ou na grelha, filé de frango grelhado, parmegiana e feijoada. Também temos porções, sobremesas e diversas bebidas.

**Cliente:** A picanha pode ser feita na grelha?

**Agente:** Sim! A picanha pode ser preparada na grelha e acompanha arroz, farofa, vinagrete e mandioca.

## Arquivo principal

O prompt completo com as instruções do agente está disponível em:

[`prompt_agente_raspando_a_panela.md`](prompt_agente_raspando_a_panela.md)

## Como utilizar

1. Abra o arquivo `prompt_agente_raspando_a_panela.md`.
2. Copie o conteúdo completo.
3. Insira as instruções em uma ferramenta de IA conversacional.
4. Simule conversas para testar o comportamento do agente.

## Observações

Este é um projeto demonstrativo e educacional. O restaurante, o cardápio e os horários apresentados são fictícios. O projeto não está conectado a um sistema real de reservas ou atendimento.

## Autor

**Gerson Silva**

Projeto desenvolvido como prática de engenharia de prompts e criação de agentes conversacionais.
