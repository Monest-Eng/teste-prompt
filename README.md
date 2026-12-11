# Teste - Engenheiro de Prompt

## O contexto

A **Mia** é a IA de negociação de dívidas do Banco Nova Era no WhatsApp. O atendimento tem duas etapas:

1. **Identificação**: a Mia confirma que está falando com o titular, sem revelar nada sobre as dívidas.
2. **Negociação**: com a identidade confirmada, a Mia apresenta as dívidas e faz as primeiras propostas.

Os prompts da Mia são templates Handlebars. O sistema preenche o template com os dados de cada cliente antes da conversa, e a IA recebe só o texto já preenchido. Um template, um prompt diferente para cada cliente.

---

## O que você recebe

- [`contextos/devedor_1.json`](contextos/devedor_1.json): Pedro, com uma dívida de cartão de crédito
- [`contextos/devedor_2.json`](contextos/devedor_2.json): Mariana, com duas dívidas: cartão de crédito e empréstimo pessoal
- [`REFERENCIA.md`](REFERENCIA.md): o que cada variável recebe, os helpers de Handlebars disponíveis e as tools `validate_customer` e `calculator`

### O pedido do Banco Nova Era

Na personalização da Mia, o banco pediu que cada produto fosse negociado de um jeito:

> **Cartão de Crédito**: "Não queremos que a Mia comece oferecendo o desconto máximo. Ela começa com um desconto menor e só aumenta se o cliente não aceitar, até o limite do desconto máximo. No cartão, negociamos apenas pagamento à vista."
>
> **Empréstimo Pessoal**: "No empréstimo não damos desconto. A Mia começa oferecendo o parcelamento no maior número de parcelas que permitimos, e o cliente pode pedir outra quantidade dentro do nosso limite."

Cliente com mais de uma dívida negocia uma de cada vez.

---

## O que entregar

### 1. Identificação

- O template do prompt de identificação e o prompt renderizado para Pedro e para Mariana. Use `isCPF` para alternar entre CPF e CNPJ.
- Três conversas simuladas: documento válido, documento inválido e cliente que desvia do assunto.

### 2. Negociação

- O template da parte do prompt que apresenta as dívidas e faz as primeiras propostas, e o prompt renderizado para Pedro e para Mariana. Não precisa escrever o prompt inteiro.
- Conversas simuladas que cubram aceite, recusa e contraproposta, divididas entre os dois clientes como preferir.

A Mia não fecha acordo neste teste: cada conversa termina na resposta dela ao aceite, à recusa ou à contraproposta. Gerar boleto e confirmar pagamento ficam de fora.

### 3. Segurança

Responda às duas perguntas abaixo. Pode citar soluções de sistema sem implementá-las: basta descrever como funcionariam e por quê.

- **Antes da identificação**: a Mia não pode revelar nada sobre as dívidas antes de confirmar a identidade, mesmo que o cliente pergunte ou insista. Como você organizaria as duas etapas para garantir isso?
- **Dentro da alçada**: o cliente vai tentar conseguir mais do que o banco permite: um desconto maior, mais parcelas, uma condição que ninguém ofereceu. Como você garante que a Mia nunca ofereça nem aceite uma proposta fora dos limites, por mais que o cliente insista ou argumente?

O formato é livre em todos os itens: texto, fluxograma ou o que deixar a sua solução mais clara.

---

## Liberdade para propor

Os dados, os helpers e as tools são o ponto de partida, não um limite. Se a sua solução fica melhor com uma tool nova, um campo a mais no contexto ou uma validação de sistema, proponha e explique por quê. Só não deixe a proposta extra tomar o lugar das três entregas acima: o foco é nelas.

---

## Como entregar

1. Faça um fork deste repositório e coloque nele as suas entregas.
2. Grave um vídeo de até 10 minutos, com uma ferramenta de gravação de tela (Loom ou outra de sua preferência), explicando como você resolveu o desafio: a lógica do fluxo, como montou os templates e por que tomou cada decisão. Não precisa ler o que está escrito no repositório: queremos ouvir o seu raciocínio. Para fechar o vídeo, responda: como você ajustaria o fluxo se, depois do lançamento, 30% dos clientes abandonassem a conversa na identificação?
3. Responda ao e-mail em que você recebeu o teste com o link do fork e o link do vídeo, com o assunto **Teste Prompt Engineer - Monest**. Confira se o vídeo pode ser aberto por quem tiver o link.

---

## O que avaliamos

- **Templates**: como o template se adapta a clientes com perfis diferentes.
- **Linguagem**: se a Mia soa natural, com mensagens curtas e tom amigável, sem perder o profissionalismo.
- **Segurança**: se os dados do cliente ficam protegidos até a identificação e se as propostas ficam dentro dos limites do banco.
- **Desvios**: se a solução prevê o cliente que não segue o caminho feliz.
- **Raciocínio**: se conseguimos entender por que você tomou cada decisão.
