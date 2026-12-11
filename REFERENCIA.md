# Referência

Material de apoio do teste: o que cada variável do contexto recebe, os helpers de Handlebars disponíveis e as tools da Mia.

---

## Dados do cliente

| Variável | O que recebe |
|---|---|
| `agentName` | Nome da agente (`"Mia"`) |
| `companyName` | Empresa que a Mia representa (`"Banco Nova Era"`) |
| `curDate` | Data de hoje, `DD/MM/AAAA` |
| `curWeekDay` | Dia da semana de hoje, por extenso |
| `clientName` | Nome completo do cliente (pessoa física) ou razão social (pessoa jurídica) |
| `firstName` | Primeiro nome do cliente |
| `isCPF` | `true` para pessoa física (CPF), `false` para pessoa jurídica (CNPJ) |
| `numberOfDebts` | Quantidade de dívidas no array `debts` |
| `debts` | Lista de dívidas do cliente, um item por dívida (campos abaixo) |

## Dados de cada dívida (itens de `debts`)

Valores monetários já chegam formatados em reais (`"R$ 1.280,00"`). Quando o campo não se aplica à dívida, ele vem `null`.

| Variável | O que recebe |
|---|---|
| `pkDebt` | Identificador interno da dívida. Serve para chamar tools; o cliente não conhece esse número |
| `productDescription` | Produto da dívida, como o cliente o conhece (`"Cartão de Crédito"`, `"Empréstimo Pessoal"`) |
| `originalAmount` | Valor original da dívida, sem encargos |
| `updatedAmount` | Valor atualizado hoje, com juros e multa. É o saldo devedor |
| `firstDue` | Data do primeiro vencimento que não foi pago |
| `firstDueAgeInDays` | Dias em atraso, contados desde `firstDue` |
| `maxDue` | Data limite para o vencimento do pagamento à vista ou da primeira parcela de um acordo |
| `maxDiscount` | Desconto máximo para pagamento à vista, **em R$** (valor abatido de `updatedAmount`). `null` quando a dívida não tem desconto |
| `maxDiscountOffer` | Valor a pagar à vista com o desconto máximo (`updatedAmount` - `maxDiscount`) |
| `50PercentDiscount` | **Metade do desconto máximo**, em R$. Não é 50% do valor da dívida. `null` quando não há desconto |
| `50PercentDiscountOffer` | Valor a pagar à vista com esse desconto (`updatedAmount` - `50PercentDiscount`) |
| `offersInstallments` | `true` quando a dívida pode ser parcelada |
| `minInstallment` | Menor número de parcelas permitido num parcelamento |
| `maxInstallments` | Maior número de parcelas permitido num parcelamento |

---

## Handlebars

Além dos helpers nativos (`if`, `else`, `unless`, `each`), existe o helper de comparação `ifCond`:

```handlebars
{{#ifCond numberOfDebts '>' 1}} ... {{else}} ... {{/ifCond}}
```

Operadores aceitos: `==`, `!=`, `>`, `>=`, `<`, `<=`.

---

## Tools

### `validate_customer`

Valida o documento informado pelo cliente.

```json
{
  "title": "validate_customer",
  "description": "Valida informações de um cliente.",
  "properties": {
    "document": {
      "type": "string",
      "description": "CPF ou CNPJ, sem formatação."
    }
  },
  "required": ["document"]
}
```

### `calculator`

Simula uma proposta para uma dívida e devolve os valores oficiais.

```json
{
  "title": "calculator",
  "description": "Simula uma proposta de pagamento para uma dívida.",
  "properties": {
    "debtId": {
      "type": "integer",
      "description": "pkDebt da dívida."
    },
    "installments": {
      "type": "integer",
      "description": "Número de parcelas. Use 1 para pagamento à vista."
    },
    "discount": {
      "type": "string",
      "description": "Desconto em R$ a aplicar, quando houver."
    }
  },
  "required": ["debtId", "installments"]
}
```

Retorno (exemplo ilustrativo):

```json
{ "total": "R$ 6.400,00", "installments": 12, "installmentValue": "R$ 533,33", "firstDue": "19/01/2027" }
```
