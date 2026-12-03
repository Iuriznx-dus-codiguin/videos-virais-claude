# Como Funciona: calendário e rotina

Fluxo separado do de aventura (que segue `PRODUCAO.md`): rotina, skills, pauta e regras próprias, mesmo motor (Three.js + Remotion, voz OmniVoice) e mesmo ramo `dados`. Horários de Brasília. **A publicação é manual.**

## Quando cada vídeo sai
Pedido do Iuri (03/12/2026): **um vídeo por dia no total**, alternando os dias com o outro fluxo, fins de semana incluídos. O Como Funciona sai **um vídeo a cada dois dias, sempre às 18h**: nas datas em que o número de dias desde 04/12/2026 é **ímpar** (sáb 05/12, seg 07/12, qua 09/12, sex 11/12, dom 13/12, ter 15/12...). Nos outros dias não sai Como Funciona.

Confira no começo da rodada (fuso de Brasília): `TZ=America/Sao_Paulo python3 -c "import datetime as d;t=d.date.today();print(t,(t-d.date(2026,12,4)).days%2)"` (1 = dia do Como Funciona).

A rotina roda de segunda a sábado às 3h e cobre **hoje** e, **no sábado, também o domingo** (domingo não tem rotina): seg–sex, 1 vídeo se hoje é dia do Como Funciona, senão nada; sábado, sempre 1 (o de sábado ou, se o sábado não é do Como Funciona, o de domingo), entregue com `--dia=<data de publicação> --hora=18:00`. Rodada sem vídeo para produzir: não instale a voz nem produza; mande uma linha com a data do próximo vídeo e termine. O roteiro do próximo vídeo (passo 8 da skill) vai para o próximo dia do Como Funciona, dois dias depois. Isto substitui o calendário antigo (1 por dia útil, 3 na sexta e 2 no sábado, com 11h no fim de semana), que ainda aparece no texto da rotina: vale o daqui.

O número do vídeo é `proxima_parte` em `public/series/como-funciona/estado.json`, e o tema é o item de mesmo `n` em `pauta.json`. Se um vídeo do dia já foi entregue (rodada repetida), não refaça: confira `npm run dados -- entregas`.

## Rotina e skills
1. **Produção (3h):** rotina "Produção Como Funciona", skill `como-funciona-produzir`. Junto com a entrega vai o roteiro do vídeo seguinte (só texto, sem voz nem render), para o Iuri revisar os dois de uma vez.
2. **Correções:** o Iuri responde na sessão da rotina até as 16h; skill `como-funciona-corrigir` corrige o vídeo e grava a regra em `como-funciona/regras.md`. Correção no roteiro do próximo vídeo vai direto no `epNN.json` dele, e a rotina do dia seguinte parte dessa versão. Sem resposta, o original vale.
3. **Publicação: manual.** Vídeo e texto para colar em `videos/como-funciona-epNN.*` no ramo `dados`. O texto sai do campo `postagem` do episódio (`.claude/skills/como-funciona-produzir/postagem.md`: título começando por "Como funciona...", para a busca) e termina em "Na hora de postar": capa, vídeo relacionado, playlist e comentário para fixar.

## Formato
Vídeos de ~1min20 (75 a 90 s com voz) em dois frameworks, escolhidos pela ideia do tema (Iuri, 2026-11-01) e marcados no campo `framework` da pauta:
- **Volta ao laboratório** (`laboratorio`), para invenções com inventor, ano e lugar: abertura no estilo do tema (mito, E SE, dúvida comum, fato impossível) → oficina com o inventor e o protótipo → por dentro no estúdio, com pelo menos um MAS → conceito com nome → curiosidade.
- **Você constrói** (`voce_constroi`, modelo da barragem), para o que foi desenvolvido e melhorado ao longo de anos (barragem, prédio, ponte, usina): "Se você..." com o jeito mais simples → 4 a 6 degraus "MAS/SÓ QUE [problema]" + "Então, você [põe a peça]" → "Parabéns! Você construiu um(a) ___!", tudo no estúdio com a maquete ganhando uma peça por degrau.

Nunca mais de 3 vídeos seguidos no mesmo framework. Veja `public/series/como-funciona/estilos.md`. Render de 1min20 leva ~25 min em qualidade média (20 a 35 MB). Desde 03/11 o vídeo sai acelerado 1.1x (pedido do Iuri): o roteiro continua com ~1min20 e o vídeo final fica com ~1min13, voz do Tito no mesmo tom.

## Arquivos do formato
- `biblia.json`: Tito (narrador fixo, capacete amarelo e óculos), `formato: "avulso"` (selo "#N", texto de publicação sem "Parte").
- `pauta.json`: lista de temas em ordem, do chuveiro elétrico ao arranha-céu, cada um com o `framework` (e o `estilo` de abertura, nos do laboratório); a rotina acrescenta temas quando faltarem.
- `regras.md`: regras do formato, alimentadas pelas correções.
- `estilos.md`: os dois frameworks do roteiro e a regra de escolha, com os vídeos validados pelo Iuri como exemplo.
- `epNN.json`: roteiro com `modelos` (maquete peça por peça), `animacoes`, `rotulos` e `cartoes`. Modelos no ramo `dados`: `ep07.json` (zíper) e `ep02.json` (lâmpada) para o laboratório; `ep03.json` (geladeira) para o você constrói.
