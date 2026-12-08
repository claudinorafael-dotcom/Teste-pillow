# Minha Adega — estado do projeto (atualizado em 08/12/2026)

Documento de passagem: uma sessão nova do Claude lê este arquivo, o `PROTOCOLO.md` e o `XWINES-TESTE.md` e continua
sem depender da conversa original. Tudo em português com o Rafael.

## O que existe

- **App**: artifact privado https://claude.ai/artifact/BMNmyWd7UrrTx3y9emFYwS, versão v5.23 (publicação nº 32).
  Fonte: `adega/app/minha-adega.html` (página única, HTML/JS sem framework). Abas: Adega, Provados, Pesquisa.
- **Capacidades declaradas** (repetir inteiras se passar `capabilities` ao publicar):
  `{"db":{},"user":{},"sample":{"images":true},"downloads":true,"assets":{},"comments":{},"mcp":{"servers":[{"server":"Claude Code Remote","tools":["fire_trigger"]}]}}`
- **Para publicar de outra sessão**: `Artifact action:"read"` com a URL, depois publicar com `url`. Não enviar `files`
  (os 130 arquivos `xw/` do catálogo ficam mantidos); nunca passar `files` com null para eles.
- **Banco** (ArtifactData): coleções `vinhos` (66 rótulos, 91 garrafas em 27/11), `consumos`, `pesquisas`.
  Cópia em `adega/dados/vinhos.json` (27/11) e `adega/dados/pesquisas.json` (24/11).
- **Pesquisa automática**: tarefa sob demanda `trig_01YRvMoRnB9F7ygo8BX57J46` ("Adega: pesquisa sob demanda"), sem relógio,
  disparada pelo app (no máximo a cada 10 min); sessão nova por disparo, prompt autossuficiente. Reserva: comentário
  "enviado ao Claude", que acorda a sessão que tiver a assinatura do artifact.
- **Apify**: token salvo no ambiente "Padrão Pillows" para `api.apify.com` (injetado pelo proxy; nunca enviar cabeçalho).
  Ator `abotapi~wine-searcher-scraper`. Plano grátis US$ 5/mês; US$ 1,62 usados entre 24 e 27/11. Falha às vezes com
  "Could not load any results page": repetir uma vez com proxy RESIDENTIAL.
- **Catálogo X-Wines**: 100 mil vinhos publicados com o app em `xw/`; script em `adega/xwines/build_index.py`.

## Regras de negócio que estão no app

- **Janela**: antes da janela = Guardar; dentro da janela, janela de 6+ anos e antes da faixa de ápice = "Já dá, ápice a
  partir de X" (conta como Guardar); dentro da faixa de ápice (3 anos) = No ápice; último ano = Beber logo; depois =
  Passou do ponto. Prontos com 7+ anos de janela mostram "sem pressa, até X". Cards: Garrafas, Pronto, Guardar,
  Beber logo, Passou do ponto.
- **Qualidade (Q)**: média dos críticos puxada para 89 por uma nota fictícia; 70% críticos + 30% comunidade.
  Comunidade = Vivino (4,0→88; 4,5→95), ou a nota do catálogo X-Wines quando não há Vivino. Sem críticos: comunidade
  puxada pela metade para 88. CellarTracker não entra. Faixas: 95 Excepcional, 92 Excelente, 89 Muito bom, 86 Bom.
- **Custo**: marcador `pendente`, um lote por sessão, subagente Haiku com 4 buscas por vinho e sem abrir páginas,
  ficha copiada de garrafa igual. Meta de 15 a 25 mil tokens por garrafa.

## Preferências do Rafael

- Sempre dizer quando houver solução melhor do que a que ele propõe, antes de executar.
- Nunca inventar nota ou preço. Dizer a fonte e a safra de cada número.
- Economia de tokens é prioridade, mas ele valoriza o subagente de pesquisa (manter).
- Vivino é a nota de comunidade; não usar CellarTracker.
- Cadastro pelo app (botão Galeria), não por foto no chat.
- App é só para ele: decidiu NÃO hospedar fora (Vercel/Supabase) nem compartilhar. Reavaliar só se a câmera pela
  galeria incomodar, se o claude.ai limitar a página ou se quiser abrir para mais alguém.
- Não instalar a skill `design-mobile-apps` (conector de serviço pago, Sleek).

## Fontes externas: o que funciona

- Wine-Searcher via Apify: críticos visíveis (Atkin, Descorchados, Spectator, Enthusiast, Decanter, Adega) e preço em
  dólar. Suckling, Parker e Vinous ficam ocultos: vêm da busca na web ou de capturas do Rafael.
- Vivino: páginas passaram a responder 403 em 26/11; usar o trecho da busca restrita a vivino.com.
- Global Wine Score: encerrado. API oficial da Wine-Searcher: US$ 335/mês, só agregado; descartada.
- Raspador de Vivino da Apify (mrbridge): bloqueado pelo classificador da sessão; não insistir.

## Pendências e ofertas em aberto

1. **Não verificado**: se o catálogo X-Wines carrega dentro do app real (o Rafael ficou de testar; se aparecer
   "Catálogo indisponível agora", mudar a forma de entrega).
2. Câmera interna: o app mostra o nome do erro na primeira falha; o Rafael nunca informou qual é.
3. Oferecido e não feito: preencher `xw` nas garrafas antigas; usar o catálogo na aba Pesquisa; revisão visual de
   três telas (lista, ficha, formulário); campo "Local" com filtro Adega/Fora.
4. Dados: Angélica Zapata Malbec Alta 2018 cadastrado em dois registros; 8 garrafas de 26/11 pesquisadas em modo
   reduzido (sem Suckling/Parker/Vinous): Gualtallary 2019, Banfi 2014, Fontanafredda Serralunga 2015 e Barolo 2013,
   Zenato Amarone 2015, Massimo Deicas 2018, Catena Argentino 2022, Borgogno Langhe Nebbiolo 2015.
5. Compras avaliadas (aba Pesquisa): VIK a R$ 699 no Oba (vale, confirmar safra; com a adega atual, deixar passar),
   Gran Enemigo Agrelo 2020 a R$ 570 (comprado), Fanti Brunello 2021 a R$ 420 (melhor compra), Cheval des Andes 2020,
   CVNE Imperial Reserva 2020; não valem: Gaja Promis, Gaja Sito Moresco, Haute-Serre Géron Dadine.
   Lacunas da adega: brancos (1 garrafa), italiano de topo em safra grande, guarda longa fora da Argentina.

## Adega climatizada: 60 lugares (seleção de 27/11, com 91 garrafas)

Ficam FORA (31). Grupo 1, abrir primeiro (11): Masi Moxxé 2019 x4 (geladeira comum), Braccale 2017, Les Barthes
Malbec 2022 x3, Escorihuela Pequeñas Producciones Malbec 2016, Borgogno Langhe Nebbiolo 2015, Sassoalloro 2018.
Grupo 2, dia a dia (20): Mimi Rosé 2024 x3, Colomé Malbec 2024 x2, Fin del Mundo Gran Reserva 2023 x2, Gran Mascota
2024 x2, Casas del Bosque Riesling 2025 e Rosé 2025, Barbanera Legàmi 2025 e Governo 2024, Fanti Sassomagno 2024,
Meiomi Cabernet, Guadalmare Chianti 2021, 1865 Carmenère 2021, Rutini Cabernet-Malbec 2022, Borgogno Barbera 2017,
Freixenet Asti.
Ficam DENTRO (60): tudo o que é Guardar (26), os no ápice de valor (22), os espumantes Veuve Clicquot, Taittinger e
Victoria Geisse (8) e quatro "beber logo" frágeis e caros (Banfi Brunello 2014 x2, Sassoalloro 2015, President's Blend
2020). Rodízio: cada vaga recebe uma garrafa do grupo 2 (Rutini, 1865, Gran Mascota primeiro). Se faltar espaço, os
quatro Victoria Geisse saem primeiro.

## Git

Branch `ccr-7254a00b-uqi0gg`. Não abrir pull request sem pedido.
