# prompt.md - Assistente de Vendas para Loja Gamer

Este repositório contém um prompt-base para criar um assistente de vendas focado em loja gamer. A ideia é usar o conteúdo de [prompt.md](prompt.md) como instrução principal para modelos como Gemini e ChatGPT/OpenAI, adaptando a forma de uso conforme a plataforma.

## O que este prompt faz

O prompt orienta o modelo a atuar como um assistente especializado em vendas de loja gamer, com foco em:

- identificar a intenção do cliente;
- classificar a oportunidade entre high ticket, low ticket ou misto;
- fazer perguntas de qualificação;
- sugerir oferta principal;
- propor cross-sell e upsell com lógica;
- responder em um formato pronto para copiar e colar no WhatsApp, Instagram ou atendimento direto.

## Como usar o prompt

O arquivo [prompt.md](prompt.md) foi pensado para funcionar como instrução inicial do assistente. Na prática, você pode usá-lo de 3 formas principais:

1. Como prompt único, colando tudo no início da conversa.
2. Como instrução fixa, quando a plataforma permitir prompt personalizado ou instruções personalizadas.
3. Como base de um atendimento recorrente, enviando apenas o interesse do cliente depois que o papel do assistente já estiver definido.

## Uso no Gemini

No Gemini, a forma mais simples é iniciar uma conversa nova e colar o conteúdo de [prompt.md](prompt.md) logo no começo. Depois disso, envie apenas a informação do cliente.

Exemplo de entrada:

```text
Interesse: o cliente quer um notebook para estudar e jogar à noite.
```

Se a interface que você estiver usando oferecer instruções personalizadas, coloque o conteúdo do prompt lá e mantenha a conversa só para os casos de venda.

## Uso no ChatGPT / OpenAI

No ChatGPT, você pode usar o prompt de duas maneiras:

### 1. Como mensagem inicial da conversa

Cole o conteúdo de [prompt.md](prompt.md) na primeira mensagem e, em seguida, envie o caso do cliente.

Exemplo:

```text
Você é meu assistente especializado em loja gamer...

Interesse: quero deixar o setup mais bonito.
```

### 2. Em instruções personalizadas

Se você estiver usando um plano ou interface com instruções personalizadas, coloque o conteúdo do prompt na área de instruções fixas. Assim, você não precisa repetir o contexto a cada conversa.

Isso funciona bem quando você quer:

- manter o mesmo padrão de resposta;
- acelerar atendimentos;
- evitar que o modelo esqueça as regras de venda.

## Fluxo recomendado de uso

1. Cole o conteúdo de [prompt.md](prompt.md) na plataforma escolhida.
2. Envie o interesse do cliente em uma frase curta.
3. Se possível, acrescente orçamento, uso principal e jogos favoritos.
4. Peça a resposta no formato do prompt.

Exemplos de entrada:

```text
Interesse: o cliente quer um PC só para jogos, principalmente Warzone.
```

```text
Interesse: quero um notebook para faculdade e para jogar.
```

```text
Interesse: o cliente quer um mouse bom para FPS.
```

## Boas práticas

- Use o prompt como base fixa e altere apenas os dados do cliente.
- Se o cliente não informar orçamento, peça a faixa antes de fechar a recomendação.
- Se o cliente falar sobre desempenho, travamento ou jogos competitivos, deixe o assistente avaliar se cabe upsell.
- Se o foco for estética, priorize itens de setup, decoração e periféricos visuais.

## Estrutura do arquivo prompt.md

O [prompt.md](prompt.md) já traz:

- papel e objetivo do assistente;
- tipo de entrada esperada;
- formato obrigatório de resposta;
- regras de ouro;
- gatilhos de oportunidade;
- exemplos de uso.

Se você quiser, basta manter esse arquivo como referência principal e adaptar o texto para a plataforma em que vai rodar o atendimento.

## Exemplo de uso completo

```text
Interesse: o cliente quer um notebook para estudar e jogar à noite.
```

Resposta esperada do assistente:

- resumo do interesse;
- diagnóstico da oportunidade;
- perguntas de qualificação;
- oferta principal;
- complementos;
- forma de ancorar valor.

## Licença de uso interno

Este material pode ser enviado para o GitHub como documentação do fluxo de atendimento e adaptação do prompt para diferentes modelos de IA.