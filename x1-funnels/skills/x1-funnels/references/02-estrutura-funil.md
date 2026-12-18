# X1 — Estrutura do funil

Todo funil X1 segue a mesma arquitetura de etapas; muda só o modelo (deliver-first ou pay-first) e a copy. Este doc é o mapa dos nós e da lógica que não deixa o lead cair.

> **Série X1:** [0. Visão geral](00-metodologia.md) · [1. Ofertas](01-ofertas.md) · **2. Estrutura do funil** · [3. Leona](03-leona.md) · [4. ZapData + entregáveis](04-zapdata-entregaveis.md) · [5. WhatsApps, criativos e otimização](05-whatsapps-criativos-otimizacao.md)

## A arquitetura padrão (etapa por etapa)

1. **Início** — gatilho de entrada do anúncio.
2. **Boas-vindas** + "salva meu contato".
3. **Oferta** — texto + imagem/vídeo de exemplo + lista de benefícios.
4. **Consentimento** (deliver-first: "posso te enviar agora?") **ou menu de pacotes** (pay-first: botões).
5. **Entrega da isca** (deliver-first) **ou ida direta pro pagamento** (pay-first).
6. **Pix / SPEI** + pedido de comprovante.
7. **Espera do comprovante.**
8. **IA classifica** — veio comprovante ou é dúvida?
9. **IA valida o recibo** — confere chave, favorecido e valor.
10. **Venda aprovada** — registra o produto.
11. **Entrega completa** — libera todo o material.
12. **Upsell** — pitch → Pix → comprovante → entrega.
13. **Agradecimento + prova social** — pede comentário no anúncio.

## O fluxo desenhado (deliver-first)

```mermaid
flowchart TD
    W[Boas-vindas] --> O[Oferta]
    O --> C{IA: consentimento}
    C -- dúvida --> Q[IA responde a dúvida] --> C
    C -- não --> X[Encerra com educação]
    C -- aceite --> D[Entrega a isca]
    D --> P[Pix + pede comprovante]
    P --> WR[Espera comprovante]
    WR -- timeout --> R[Lembrete] --> WR
    WR -- resposta --> CL{IA classifica}
    CL -- dúvida --> Q2[IA responde] --> WR
    CL -- comprovante --> V{IA valida recibo}
    V -- inválido / chave / nome --> RT[Pede reenvio] --> WR
    V -- ok --> S[Venda aprovada]
    S --> E[Entrega o pacote completo]
    E --> U[Upsell]
```

## Os blocos de IA (três papéis)

Todos usam a chave OpenAI própria (provider GPT), nunca a IA interna da plataforma.

- **Classificador de consentimento** — lê a resposta do lead e separa em *aceite* / *dúvida* / *negativo*.
- **Atendente de dúvida** — responde objeções (preço, é golpe?, posso pagar depois?) de forma curta e honesta, e convida a seguir. Não inventa bônus nem prazo.
- **Validador de comprovante** — lê o recibo (imagem/PDF) e confere os dados.

## Validação de comprovante

O bloco de IA de recibo confere automaticamente:

- Chave esperada (Pix/SPEI), favorecido esperado e valor mínimo.
- Saídas: *comprovante ok* / *inválido* / *chave errada* / *nome errado* / *falha*.
- Cada saída de erro tem uma mensagem específica + um reenvio que **volta pra IA** (o lead reenvia e tenta de novo).

## Nunca perder o lead

Essa é a regra que mais protege faturamento:

- Toda espera tem saída de **timeout** que manda um lembrete caloroso (repete a chave) e **volta** pro fluxo — nunca encerra.
- Encadear **2 a 3 lembretes** com intervalos crescentes (minutos → horas → 1-2 dias).
- Erro de IA ou de geração: **re-tentar e continuar respondendo**. Conversa morta = venda perdida.

## Upsell (sub-fluxo)

Depois da venda principal, um fluxo menor, sempre pay-first:

1. Pitch do add-on + preço.
2. Pix / SPEI + pedido de comprovante.
3. Espera → IA valida o recibo.
4. Venda aprovada → entrega do add-on.
5. Agradecimento final + pedido de prova social.

## Deliver-first vs pay-first na prática

A arquitetura é a mesma; o que muda é **onde entra o pagamento**:

- **Deliver-first:** entrega a isca no passo 5, pede o Pix depois, e libera o resto quando o comprovante é validado.
- **Pay-first:** mostra os pacotes no passo 4, cobra no passo 5, e só entrega após o comprovante.

## Exemplos reais de copy

Trechos de um funil deliver-first que já rodou. Adapte o produto e troque a chave Pix pela sua.

**Boas-vindas**
> Oi, tudo bem? 💛 *Salva meu contato*, que as receitas vão chegar por aqui. Já te explico como funciona 👇

**Oferta + isca**
> 🍩 *120 receitas de caseirinhos* para fazer e vender de casa. 💚 Apoio a partir de *R$ 9,90* via Pix. 🤝 Você recebe primeiro e contribui depois, se fizer sentido.

**Pedido de consentimento (deliver-first)**
> Posso confiar em você e te enviar as receitas agora? 😊

**Pix + confiança (escada de valor)**
> Aqui funciona na confiança 💛 Você já recebeu as receitas. Se o material te ajudar, escolhe o apoio: 🟢 R$ 9,90 · ⭐ R$ 14,90 · 🌸 R$ 19,90 · 💎 R$ 24,90.
> 🔑 *Chave Pix:* [sua chave] · 👤 *Favorecido:* [seu nome]

**Pedido de comprovante**
> Assim que fizer o Pix, me envia o comprovante aqui no WhatsApp, por favor? 🙏

**Lembrete (no timeout, não perder o lead)**
> Oi! 😊 Passando só pra conferir se chegou tudo certinho. Você conseguiu abrir as receitas? Fico no aguardo do seu comprovante 💛 🔑 Chave Pix: [sua chave]

**Confirmação pós-venda (libera o resto)**
> Recebi seu comprovante, muito obrigada pela confiança! 🙏💛 Como prometido, agora liberei *todo o restante do pacote*. 👇

**Upsell**
> 🔥 *Espere! Antes de ir, tenho um presente especial pra você* 🔥 ... por apenas *R$ 12,90* no Pix. Me envia o comprovante que eu libero na hora! 🙏

**Agradecimento + prova social**
> Muito obrigada pela confiança! 💛 Se o material te ajudou, comenta lá no anúncio que você recebeu certinho e gostou — ajuda demais o meu trabalho 😍
