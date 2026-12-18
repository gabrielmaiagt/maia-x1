# X1 — Montagem no Leona (Brasil / Pix)

Leona é a plataforma de fluxo que usamos no Brasil, com pagamento por Pix. Este doc é o passo a passo técnico de montar um funil nela, com os perrengues já resolvidos.

> **Série X1:** [0. Visão geral](00-metodologia.md) · [1. Ofertas](01-ofertas.md) · [2. Estrutura do funil](02-estrutura-funil.md) · **3. Leona** · [4. ZapData + entregáveis](04-zapdata-entregaveis.md) · [5. WhatsApps, criativos e otimização](05-whatsapps-criativos-otimizacao.md)

## Antes de montar

- Puxar o contexto do fluxo e dar `get_flow` num molde já pronto pra clonar.
- Conferir os tipos de nó que vai usar antes de criar.
- Montar o funil inteiro de uma vez — não parar no meio.

## Tipos de nó

`start`, `message`, `wait_response`, `ai`, `approved_sale`, `condition`, `tags`.

## Ações do nó `message`

- `send_message` — texto, ou mídia por `media_url` (HTTPS) + `media_type`.
- `send_file` — `file_name` + `file_url` (HTTPS). É o que manda PDF.
- `send_multi_media` — image/video/audio por url ou `asset_id`.
- `delay_between_messages`, `send_contact`, `send_sticker`.

## Gotcha nº1: `send_file` entra um por um

Vários `send_file` numa única chamada de criação/edição **colapsam pra um só** (fica só o último). Entregável com vários PDFs: adicionar **um de cada vez** com `insert_flow_action` (position `after`, ancorando no anterior). Vários `send_message` numa chamada funcionam normal — o problema é só `send_file`.

## `wait_response`

`wait_for_response` (`buffer`, `timeout_unit`, `timeout_value`) + `save_user_data` (`field_name`). Duas saídas: `client-response` e `timeout`.

## Bloco de IA (`ai_call`)

- `provider: "gpt"` + a **chave OpenAI própria**, `model`, `system_prompt`, `user_message: "{variável}"`.
- **Classificação:** `output_conditions` (cada uma com `output_key`) + `fallback_output_key`.
- **Validação de recibo:** `understand_receipt: true`, `expected_pix_key`, `expected_recipient_name`, `validate_receipt_pix_key`, `validate_receipt_recipient`, `understand_image/understand_pdf: true`.
- **Conversacional (atendente de dúvida):** `auto_send_response: true`.

## Venda aprovada (`approved_sale`)

`register_approved_sale` com `product_public_id` (de `create_product`), `amount_template: "{comprovante.valor}"`, `customer_name_template: "{comprovante.nome_pagador}"`, `utmify_integration_id` opcional.

## Ligar os nós (branching)

- Branch: `position_near_node_id` = pai, `auto_connect_to_flow_tail: false`, e ligar **cada saída** com `add_flow_connection` (no `condition_config`: `{output_key: ...}`, ou `response_type` `client-response`/`timeout`).
- Chain linear: omitir `connections` que ele auto-liga.
- No fim, conferir o `get_flow` — nenhum nó solto.

## Produtos e mídia

- `create_product` devolve o `public_id` usado na venda aprovada.
- `upload_media` aceita imagem/áudio (base64 ou URL pública). PDF é melhor hospedar fora e usar `file_url` (ver [ZapData + entregáveis](04-zapdata-entregaveis.md)).

## Conectar e ativar

1. Deixar como **rascunho**.
2. Revisar o fluxo inteiro.
3. Pôr a **chave OpenAI** em cada bloco de IA.
4. `list_connections` / `update_connection_default_flows` para ligar o fluxo num número.
5. Só então ativar.

## Pix padrão

Em clones de funis de amigos, o Pix vem com o do dono original — trocar pelo seu e avisar.
