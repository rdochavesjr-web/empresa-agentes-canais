# Ferramentas do GitHub — Curadoria da Empresa

Curadoria do **Tonhão Ferramenta (CTO)**, pesquisada em 28/12/2026, para os canais de vídeo e a loja Shopee. Só ferramenta legítima e gratuita/open source: **nada de bots de views, engajamento falso, download de conteúdo de terceiros ou scraping que viole termos de plataforma.**

> Nota de 0 a 10 = utilidade prática para os nossos projetos hoje, considerando licença, maturidade e custo. Estrelas são as da data da pesquisa. Nenhuma ferramenta é adotada sem teste e aprovação do Raimundo; gasto novo continua proibido sem aval dele.

## Produção de vídeo e áudio com IA

| Ferramenta | Para que serve aqui | Licença | Nota |
|---|---|---|---|
| [SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper) | Legendas automáticas rápidas em português e inglês, com timestamps para .srt — todos os canais | MIT | **9,5** |
| [OHF-Voice/piper1-gpl](https://github.com/OHF-Voice/piper1-gpl) | Voz pt-BR local e rápida, sem custo por caractere — volume do Antes da Abertura (3/dia), Missão e canal para autistas | GPL-3.0 | **9** |
| [m-bain/whisperX](https://github.com/m-bain/whisperX) | Legenda palavra a palavra estilo Shorts; no Empires transcreve o inglês (tradução PT é etapa separada) | BSD-2-Clause | **9** |
| [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | Templates de vídeo programáveis: mini jornal de finanças, tarjas, legendas animadas, telas calmas. **Não é open source puro**: grátis para indivíduos/empresas pequenas, uso comercial maior pede licença paga — confirmar antes de escalar | Source-available | **9** |
| [ACE-Music/ACE-Step-1.5](https://github.com/ACE-Music/ACE-Step-1.5) | Geração local de música original — candidato às peças lofi do Mike Study sem custo por faixa; confirmar licença dos pesos antes de monetizar | MIT (repo) | **8,5** |
| [Zulko/moviepy](https://github.com/Zulko/moviepy) | Montagem simples em Python: loops longos do Mike Study, juntar cena + áudio + legenda, cortar Shorts. Complemento: [kkroening/ffmpeg-python](https://github.com/kkroening/ffmpeg-python) (Apache-2.0) | MIT | **8** |
| [python-pillow/Pillow](https://github.com/python-pillow/Pillow) | Thumbnails programáticas em lote, com template fixo por canal | HPND (permissiva) | **8** |
| [coqui-ai/TTS](https://github.com/coqui-ai/TTS) | TTS expressivo multilíngue (XTTS v2, suporta português). Só para protótipo: projeto parado desde 2024 e os pesos do XTTS restringem uso comercial | MPL-2.0 (código) | **7** |

**Fora de propósito:** `facebookresearch/audiocraft` (MusicGen) — pesos com licença não comercial, inadequado para canal que busca monetização. Clones de voz sem suporte bom a português também ficaram fora.

**Pipeline gratuito viável hoje:** Piper (voz) + faster-whisper/whisperX (legendas) + Remotion/MoviePy (montagem) + ACE-Step (lofi original) + Pillow (thumbnails). Voz paga só onde a expressividade importa.

## Postagem, agendamento e métricas (só API oficial)

| Ferramenta | Para que serve aqui | Licença | Nota |
|---|---|---|---|
| [youtube/api-samples](https://github.com/youtube/api-samples) | Exemplos oficiais do YouTube: upload, playlists, Analytics e live, inclusive em Python — base segura para upload agendado (`publishAt`) e relatórios dos próprios canais | Não exibida | **9,5** |
| [googleapis/google-api-python-client](https://github.com/googleapis/google-api-python-client) | Cliente Python oficial das APIs do Google (YouTube Data/Analytics) | Apache-2.0 | **9** |
| [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app) | Agendador open source multi-plataforma com calendário e analytics. Completo, mas infra pesada e exige app próprio aprovado pelo Google (pode levar semanas) | AGPL-3.0 | **8** |
| [tokland/youtube-upload](https://github.com/tokland/youtube-upload) | CLI simples de upload via API oficial com agendamento; projeto antigo, sem features novas | GPL-3.0 | **7,5** |
| [ZubeidHendricks/youtube-mcp-server](https://github.com/ZubeidHendricks/youtube-mcp-server) | Consulta de métricas públicas e concorrência via API. Não substitui o Analytics do próprio canal; não usar rotação de chaves para contornar quota | MIT | **6,5** |

**Atenção:** a Data API tem quota diária e projeto não auditado pelo Google pode ter upload restrito a vídeo privado. Verificar antes de prometer automação total. Upload via automação de navegador, API privada (InnerTube) e bots estão proibidos na casa.

## Dados financeiros brasileiros (Antes da Abertura, educacional)

| Ferramenta | Para que serve aqui | Licença | Nota |
|---|---|---|---|
| [wilsonfreitas/python-bcb](https://github.com/wilsonfreitas/python-bcb) | APIs oficiais do Banco Central: PTAX/câmbio, Selic, IPCA, Focus — fonte primária do mini jornal. Preferir SGS/PTAX via OData ao módulo de scraping | MIT | **9** |
| [ranaroussi/yfinance](https://github.com/ranaroussi/yfinance) | Ibovespa, dólar e ações para roteiro. Não é oficial e o uso é pessoal/educacional: conferir o número final em fonte primária e citar fonte/data na tela | Apache-2.0 | **8** |
| [0peters/brapi](https://github.com/0peters/brapi) | Cotações B3 com delay para maiores altas/quedas; usar como cruzamento, nunca fonte única | MIT | **6** |

Regra do canal continua valendo: educacional, sem recomendação nem promessa, todo número com fonte e data.

## Loja Shopee e precificação

Achado honesto: **há pouco material legítimo e maduro específico para vendedor Shopee no Brasil**. Os repositórios populares de "Shopee" são em geral scrapers e bots de flash sale — excluídos por violarem os termos da plataforma. Calculadoras brasileiras de taxas encontradas são minúsculas e sem licença clara: servem no máximo como referência de fórmula, sempre conferindo as taxas oficiais vigentes.

| Ferramenta | Para que serve aqui | Licença | Nota |
|---|---|---|---|
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | Base da precificação em massa: cruzar custo do fornecedor com preço, calcular margem, achar produto no prejuízo e gerar relatório semanal | BSD-3-Clause | **9** |
| [haris-musa/excel-mcp-server](https://github.com/haris-musa/excel-mcp-server) | Criar/editar planilhas de catálogo e margem com fórmulas, assistido por IA; exige backup e conferência das fórmulas | MIT | **8** |
| [EcomPHP/shopee-php](https://github.com/EcomPHP/shopee-php) | SDK para a Shopee Open Platform oficial (API v2) — a opção Shopee mais legítima; exige acesso oficial de parceiro | Apache-2.0 | **7** |
| [estrategistaemgrowth/calculadora-shopee](https://github.com/estrategistaemgrowth/calculadora-shopee) | Calculadora de preço/taxas da Shopee; projeto minúsculo, validar tudo na fonte oficial antes de usar | MIT | **6** |

Combinação recomendada para a loja: **pandas + planilha bem estruturada** (custo, taxas, piso de lucro, repricing), com a calculadora só como referência conferida.

## Acessibilidade e conteúdo calmo

| Ferramenta | Para que serve aqui | Licença | Nota |
|---|---|---|---|
| [dequelabs/axe-core](https://github.com/dequelabs/axe-core) | Testes automatizados de acessibilidade para páginas e materiais web do canal para autistas. Não substitui teste com pessoas autistas nem avaliação sensorial do vídeo | MPL-2.0 | **8** |
| [jacbz/Lofi](https://github.com/jacbz/Lofi) | Gerador de lo-fi para experimentos sonoros; verificar direitos comerciais das músicas geradas antes de publicar/monetizar | Apache-2.0 | **7** |

## Implementação (aprovada e executada em 28/12/2026, custo R$ 0)

Scripts e testes em `ferramentas/` na máquina da empresa (fora deste repo,
que guarda só a documentação):

| Ferramenta | Estado | Evidência do teste |
|---|---|---|
| **faster-whisper** 1.2.1 | ✅ instalado e testado | Legenda .srt do piloto da Missão (13,9 s) gerada em ~5 s, pt detectado; modelo `tiny` errou 1 palavra — produção usa `small` |
| **python-bcb** 0.5.1 + PTAX OData | ✅ instalado e testado | Dólar PTAX R$ 5,6691 e euro R$ 6,0529 (28/12/2026), Selic 13,75% a.a. (SGS 432) |
| **Piper** 1.9.2 (voz pt-BR Faber) | ✅ já instalado, testado | Frase do Antes da Abertura gerada local, 3,85 s |
| **pandas** 2.1.4 | ✅ disponível, testado (só leitura) | 640 produtos: 0 abaixo do piso no preço novo; 280 no prejuízo no preço antigo |
| **API do YouTube** | 📋 só plano | Aguarda aprovação para criar projeto no Google Cloud (quota/auditoria no plano) |

Achados honestos do teste:

- **Yuan não tem PTAX:** a API PTAX do BCB cobre só 10 moedas e CNY não está
  nela; o `currency.get` do python-bcb 0.5.1 falhou para USD/EUR/CNY, então
  dólar/euro vêm da API OData oficial do PTAX e a Selic do SGS — tudo BCB.
- **faster-whisper × PyAV 19:** decode interno incompatível; o script extrai
  WAV 16 kHz com ffmpeg e passa o áudio direto.

## Próximos passos (aguardando aprovação do Raimundo)

1. Testar **ACE-Step** com 2–3 peças lofi e comparar com a música atual do Mike Study, conferindo a licença dos pesos.
2. Criar o projeto da **API do YouTube** (Google Cloud + OAuth + auditoria) para upload agendado.
3. Fonte primária para o **yuan** no mini jornal (PTAX não cobre CNY).
