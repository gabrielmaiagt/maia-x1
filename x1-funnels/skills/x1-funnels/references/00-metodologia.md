# X1 — Metodologia (visão geral)

X1 é venda um-a-um no WhatsApp: tráfego pago leva o lead para uma conversa onde um bot conduz da oferta até o pagamento e a entrega. Este doc é a porta de entrada; os outros cinco detalham cada pilar.

> **Série X1:** **0. Visão geral** · [1. Ofertas](01-ofertas.md) · [2. Estrutura do funil](02-estrutura-funil.md) · [3. Leona](03-leona.md) · [4. ZapData + entregáveis](04-zapdata-entregaveis.md) · [5. WhatsApps, criativos e otimização](05-whatsapps-criativos-otimizacao.md)

## O que é X1

Um anúncio leva a pessoa direto pra uma conversa no WhatsApp (formato CTWA — *click to WhatsApp*), e um bot assume o atendimento um-a-um, da primeira mensagem até a venda. O bot faz o papel de atendente e vendedor ao mesmo tempo.

- Tráfego: Meta Ads (principal) e TikTok Ads, sempre mandando pro WhatsApp.
- Plataformas de fluxo: **Leona** (Brasil, Pix) e **ZapData** (México, SPEI/Nalapay).
- O lead nunca pode "sumir": toda espera tem caminho de lembrete, e todo erro de IA re-tenta em vez de largar a pessoa.

## O fluxo do dinheiro

```mermaid
flowchart TD
    A[Criativo / anúncio] --> B[Clique abre o WhatsApp]
    B --> C[Boas-vindas + salva contato]
    C --> D[Oferta]
    D --> E[Forma de resposta<br/>texto com IA ou botões]
    E --> F[Pagamento<br/>Pix / SPEI]
    F --> G[Lead manda o comprovante]
    G --> H{IA valida o comprovante}
    H -- inválido --> G
    H -- ok --> I[Venda registrada]
    I --> J[Entrega do material]
    J --> K[Upsell]
    K --> L[Agradecimento + prova social]
```

## Os dois modelos de monetização

A escolha entre os dois depende de uma coisa só: a entrega tem custo marginal?

| Modelo | Como funciona | Quando usar |
| --- | --- | --- |
| Deliver-first | Entrega a isca (ou o material todo) **antes** do pagamento, depois pede o Pix "a partir de R$X / no valor que fizer sentido" | Entrega sem custo (PDF, pacote pronto). Baixa fricção, converte muito |
| Pay-first | Pitch → preço → paga → comprovante → **só então** entrega | Entrega que custa (geração de imagem/vídeo queima token) ou ticket mais alto |

Regra prática: se entregar de graça te quebra, é pay-first. Se não, deliver-first quase sempre vende mais.

## Princípios inegociáveis

- **Nunca perder o lead.** Todo bloco de espera tem timeout que cutuca e volta pro fluxo; todo erro/comprovante inválido re-tenta em vez de encerrar.
- **Entregar o que promete.** Produto real, comprovante de verdade, copy alinhada ao que a entrega realmente faz. Sem bônus/prazo/área de membros inventados.
- **Testar antes de escalar.** Conferir a entrega (PDF legível, imagem com semelhança) antes de pôr verba.
- **Um criativo, uma campanha.** Teste limpo, escala o vencedor.
- **IA com a chave OpenAI própria** (provider GPT), não a IA interna da plataforma.

## A biblioteca

1. [Ofertas](01-ofertas.md) — como achar, validar e precificar.
2. [Estrutura do funil](02-estrutura-funil.md) — a arquitetura padrão, etapa por etapa.
3. [Montagem no Leona](03-leona.md) — passo a passo técnico (Brasil / Pix).
4. [ZapData + entregáveis](04-zapdata-entregaveis.md) — México / SPEI e hospedagem de material.
5. [WhatsApps, criativos e otimização](05-whatsapps-criativos-otimizacao.md) — chip, tráfego e escala.
