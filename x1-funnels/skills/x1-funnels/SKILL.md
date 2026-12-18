---
name: x1-funnels
description: Playbook de funis X1 no WhatsApp (Leona e ZapData) — oferta, preco, Pix/SPEI, comprovante com IA, entrega, upsell, criativos e lancamento. Use ao criar, clonar ou ajustar qualquer funil X1 / trafego direto.
---

# Montar funis X1 (trafego direto no WhatsApp)

Contexto: trafego pago (Meta/TikTok, principalmente CTWA — clique no anuncio que abre o WhatsApp) levando o lead para uma conversa 1-a-1 ("X1") onde um bot conduz da oferta ate a venda. Os funis rodam no **Leona** (Brasil, Pix) e no **ZapData** (Mexico, SPEI/Nalapay). Este skill e o resumo operacional; os docs em `references/` detalham cada pilar.

## Como o dinheiro entra (anatomia do X1)

`Criativo (anuncio) -> clique abre o WhatsApp -> boas-vindas -> oferta -> forma de resposta (texto/botoes) -> pagamento -> lead manda comprovante -> IA valida -> venda registrada -> entrega -> upsell -> agradecimento + prova social`.

O lead nunca pode "sumir": toda espera tem caminho de timeout que cutuca e volta pro fluxo, e todo erro de IA re-tenta em vez de largar a pessoa.

## Dois modelos de monetizacao — escolha pelo custo de entrega

**Deliver-first (recebe antes, paga depois / "apoio a partir de R$X").** Entrega uma isca (ou o material todo) ANTES do pagamento, depois pede o Pix no valor que a pessoa quiser a partir de um piso. Baixa friccao, converte muito. Usar quando a entrega **nao tem custo marginal** (PDF, pacote pronto).

**Pay-first (paga, manda comprovante, ai entrega).** Obrigatorio quando cada entrega **custa** (geracao de imagem/video por IA queima token) ou quando o ticket e mais alto.

Regra pratica: se entregar de graca te quebra, e pay-first. Se nao, deliver-first quase sempre vende mais.

## Preco, moeda e pacotes

- **Moeda da praca**: Brasil = BRL/Pix; Mexico = MXN/SPEI; LATAM dolar = USD. Nunca cotar em real um funil de Mexico.
- **Escada consistente**: mais unidades = mais barato por unidade (desconto de volume), nunca o contrario.
- **A entrada cobre CAC + custo de entrega.** Entrada baixa demais perde dinheiro no front; o lucro vem do upsell.
- Pacotes tipicos: Basico / Completo, ou por quantidade. Ancorar o do meio.

## Validacao de comprovante com IA (coracao do funil)

O lead paga e manda print/PDF do comprovante. Um bloco de IA com leitura de recibo extrai e confere os dados; se bater, registra a venda.

No Leona o bloco `ai` (`ai_call`) faz isso com `understand_receipt: true` e `expected_pix_key`, `expected_recipient_name`, `validate_receipt_pix_key: true`, `validate_receipt_recipient: true`. Saidas: `comprovante` (ok) / `comprovante_invalido` / `comprovante_pix_errada` / `comprovante_nome_errado`, mais `fallback_output_key` e caminho de `failure`. Usa `provider: "gpt"` com a chave OpenAI propria (nao a IA interna da plataforma). Cada saida de erro tem mensagem + reenvio que volta pra IA.

## Estrutura padrao de um funil (ordem dos nos)

1. Boas-vindas + "salva meu contato".
2. Oferta (texto + imagem/video de exemplo + beneficios).
3. Consentimento (deliver-first: "posso te enviar agora?" com IA sim/duvida/nao) ou menu de pacotes (pay-first: botoes).
4. Entrega da isca (deliver-first) ou direto pro pagamento (pay-first).
5. Pix/SPEI + pedido de comprovante.
6. Espera do comprovante -> IA classifica -> IA valida recibo.
7. Venda aprovada -> entrega do restante/completo.
8. Upsell (pay-first): pitch -> Pix -> comprovante -> entrega.
9. Agradecimento + prova social (pede comentario no anuncio).
10. Lembretes e loops de erro em todas as esperas.

## Gotchas tecnicos ja resolvidos

- **Leona `send_file` entra um por um.** Varios `send_file` numa unica chamada colapsam pra um so. Entregavel com N PDFs: adicionar um de cada vez com `insert_flow_action` (position `after`). Varios `send_message` numa chamada funcionam normal.
- **Hospedar PDF.** Upload via `zapdata_media_upload` -> curl -> URL publica (supabase), limite 16 MB. O scanner bloqueia ebooks com "conteudo ativo" (JavaScript, `/URI`, `/AcroForm`, `/OpenAction`). Solucao: rasterizar as paginas pra PDF de imagem (pymupdf), mantendo cada arquivo abaixo de ~6,5 MB (senao da `WORKER_RESOURCE_LIMIT`); livro grande -> dividir em partes.
- **Nalapay/SPEI.** Confirma sozinho quando cai, mas o relatorio/`daily_metrics` do ZapData nao conta venda SPEI do Nalapay; medir pela etiqueta de pago.

## Ofertas de geracao de imagem

Categoria escalavel (ensaio do filho, livro infantil). Pay-first obrigatorio (geracao queima token). Ferramenta: KIE.ai. Testar a semelhanca com fotos reais antes de anunciar. Geracao ao vivo (receber a foto -> chamar a API -> aguardar -> entregar) e o ponto tecnico; confirmar se a plataforma faz a ponte ou se precisa de um backend.

## Checklist de lancamento

1. Oferta, escada de preco e moeda.
2. Pagamento (Pix direto / gateway / SPEI Nalapay).
3. Entregaveis hospedados (rasterizar PDFs se precisar).
4. Produto(s) criado(s).
5. Fluxo com entrega + comprovante + venda aprovada + upsell + lembretes + loops de erro.
6. Chave OpenAI nas IAs.
7. Revisar como rascunho -> conectar ao numero -> ativar.
8. Subir criativos (1 por campanha) com UTM.

## Boas praticas honestas

- Entregar o que promete: produto real, comprovante de verdade, copy alinhada ao resultado.
- Nao inventar bonus, prazo, certificado ou area de membros que nao existem.
- Testar a qualidade da entrega antes de escalar.

## Documentacao detalhada (references/)

- `references/00-metodologia.md` — visao geral, fluxo do dinheiro, modelos, principios.
- `references/01-ofertas.md` — criar, validar e precificar.
- `references/02-estrutura-funil.md` — arquitetura no a no, IA, comprovante, upsell, exemplos de copy.
- `references/03-leona.md` — montagem tecnica no Leona (Brasil/Pix).
- `references/04-zapdata-entregaveis.md` — ZapData (Mexico/SPEI) e hospedagem de material.
- `references/05-whatsapps-criativos-otimizacao.md` — chip, trafego e escala.
