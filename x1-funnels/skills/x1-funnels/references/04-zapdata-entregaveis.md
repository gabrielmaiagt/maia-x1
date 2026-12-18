# X1 — ZapData + entregáveis (México / SPEI)

ZapData é a plataforma de fluxo que usamos no México, com pagamento por SPEI/Nalapay. Este doc cobre os blocos, o pagamento, e o perrengue de hospedar PDF — que vale pros dois países.

> **Série X1:** [0. Visão geral](00-metodologia.md) · [1. Ofertas](01-ofertas.md) · [2. Estrutura do funil](02-estrutura-funil.md) · [3. Leona](03-leona.md) · **4. ZapData + entregáveis** · [5. WhatsApps, criativos e otimização](05-whatsapps-criativos-otimizacao.md)

## Rascunho nasce desligado

Todo rascunho de fluxo nasce **desligado**; só ativar com OK. Ler o guia do ZapData (modelos / instruções) antes de montar.

## Blocos

`text`, `image`, `audio`, `document`, `waitInput`, `interactiveBlock`/lista (botões), `pixApi` (Nalapay SPEI), `aiResponder`, `condition` (type `ia`), `tag`, `delay`, `comment` (nota em cada etapa).

## `aiResponder`

- Faz loop a cada mensagem do lead; só sai por `expiration` (ligar `enableExpiration` + minutos) ou `error`.
- `respondOnEntry: true` já processa na entrada.
- Usa a integração OpenAI conectada.

## `condition` type `ia`

Classifica a resposta com `iaPromptYes` / `iaPromptNo` — útil pra separar aceite de recusa/dúvida.

## Pagamento SPEI / Nalapay

- Bloco `pixApi`. O Nalapay **confirma sozinho** quando o pagamento cai.
- **Atenção:** o `daily_metrics`/relatório do ZapData **não conta** venda SPEI do Nalapay. Medir as vendas pela **etiqueta de pago** nas conversas, não pelo relatório.

## Hospedar entregável (o perrengue dos PDFs)

PDF entra no funil por URL pública. O caminho e as armadilhas:

- Upload via `zapdata_media_upload` → roda o `curl` que ele devolve → volta uma URL pública. Limite **16 MB**, uso único por ticket.
- **O scanner bloqueia ebooks** com "conteúdo ativo": JavaScript, ações `/URI` (links), `/AcroForm`, `/OpenAction`. Só limpar isso às vezes não basta.
- **Solução que funciona:** rasterizar as páginas pra PDF de imagem (pymupdf) — vira tipo "escaneado" e passa no scanner.
- Manter cada arquivo **abaixo de ~6,5 MB**, senão dá `WORKER_RESOURCE_LIMIT`. Livro grande → dividir em partes.
- **Trade-off:** o texto deixa de ser selecionável e a qualidade cai um pouco (ok pra entrega no zap). Se precisar da qualidade original, usar outro host.

### Receita de rasterização (pymupdf)

```python
import fitz  # pymupdf
def rasterizar(src, dst, dpi=100, q=60):
    d = fitz.open(src)
    out = fitz.open()
    for p in d:
        pix = p.get_pixmap(dpi=dpi)
        img = pix.tobytes("jpeg", jpg_quality=q)
        pg = out.new_page(width=p.rect.width, height=p.rect.height)
        pg.insert_image(pg.rect, stream=img)
    out.save(dst, garbage=4, deflate=True, clean=True)
# Ajuste dpi/qualidade pra baixo até o arquivo ficar < ~6,5 MB.
```

## No Leona (referência cruzada)

`upload_media` aceita imagem/áudio (base64 ou URL). PDF é melhor hospedar fora (mesmo caminho acima) e usar `file_url` no `send_file`. Ver [Montagem no Leona](03-leona.md).
