# Calendário e rotinas das histórias

Este é o fluxo de **histórias** (séries em partes, ex.: voo-818). O Como Funciona tem o próprio calendário (`COMO-FUNCIONA.md`) e as próprias skills: os dois fluxos só compartilham o motor e as ferramentas, nunca regras, roteiros ou estado.

Todos os horários são de Brasília. Uma rotina de produção por série, para cada sessão ler só o que é dela. **A publicação é manual**: o Iuri baixa o vídeo e posta no YouTube Shorts e no Instagram Reels.

## Quando cada parte é publicada
Pedido do Iuri (03/12/2026): **um vídeo por dia no total**, alternando os dias com o outro fluxo, fins de semana incluídos. As histórias saem **uma parte a cada dois dias, sempre às 18h**: nas datas em que o número de dias desde 04/12/2026 é **par** (sex 04/12, dom 06/12, ter 08/12, qui 10/12, sáb 12/12, seg 14/12...). Nos outros dias não sai história.

Confira no começo da rodada (fuso de Brasília): `TZ=America/Sao_Paulo python3 -c "import datetime as d;t=d.date.today();print(t,(t-d.date(2026,12,4)).days%2)"` (0 = dia das histórias).

A rotina roda de segunda a sábado às 3h e cobre **hoje** e, **no sábado, também o domingo** (domingo não tem rotina). Ela produz a parte de cada uma dessas datas que for das histórias, olhando `estado.json` (`proxima_parte`):
- **Segunda a sexta:** 1 parte se hoje é dia das histórias (para hoje, 18h); senão, nada.
- **Sábado:** sempre 1 parte: a de sábado (18h) ou, se o sábado não é das histórias, a de domingo (18h).
- **Rodada sem parte para produzir:** não instale a voz nem produza; mande uma linha com a data da próxima parte e termine.

O roteiro da próxima parte (passo 8 da skill) vai para o próximo dia das histórias, dois dias depois. Isto substitui o calendário antigo (1 parte por dia útil, 3 na sexta e 2 no sábado, com 11h no fim de semana), que ainda aparece no texto da rotina: vale o daqui.

Se uma parte do calendário já existe pronta (rodada repetida), não refaça: confira `npm run dados -- entregas`.

## Rotinas
1. **Produção (3h, por série; seg–sáb, produz só nos dias das histórias acima).** Prompt: "Use a skill roteirizar-episodio para a série X e produza as partes de hoje conforme motor/producao/PRODUCAO.md." O ambiente é o "Shorts" (rede liberada para huggingface.co, hf.co, download.pytorch.org e download-r2.pytorch.org).
2. **Correções (sem rotina).** Cada entrega traz o vídeo do dia e o roteiro da próxima parte (já escrito e validado, sem voz). O Iuri responde na própria sessão de produção até as 16h, corrigindo um ou outro. A sessão usa a skill `aplicar-correcoes`. Sem resposta, o original vale.
3. **Publicação: manual.** O vídeo e o texto para colar (título, descrição, legenda) ficam no ramo `dados`, pasta `videos/`, e no `out/` da sessão. O texto sai do campo `postagem` do episódio (`.claude/skills/roteirizar-episodio/postagem.md`) e termina em "Na hora de postar": capa, vídeo relacionado, playlist da série em ordem e comentário para fixar.

## Fim da minissérie: o filme 16:9
Pedido do Iuri (07/11, só para as histórias; o Como Funciona não tem filme): quando a última parte da minissérie (última linha da tabela "As N partes" do `roteiro-geral.md`) é entregue, a mesma rotina junta todas as partes num filme 16:9, sem as chamadas "COMENTA PARTE N", com a skill `filme-da-minisserie` (`npm run filme`). Mesmo roteiro, vozes e produção; câmera reenquadrada para o quadro deitado; um capítulo por parte, título da série no começo e "FIM" no fim. Leva ~16 a 20 min por parte e é retomável: as partes prontas ficam em `/mnt/project-files/<serie>/filme/partes/` e o filme em `/mnt/project-files/<serie>/filme/` (grande demais para o ramo `dados`). Correção numa parte depois do filme refaz só aquela parte e junta de novo.

## Estado
- Jeito de contar cada parte (as 8 batidas, a linguagem e o checklist): `.claude/skills/roteirizar-episodio/estrutura.md`, com os vídeos que viralizaram em `modelos.md`. Fica na skill (ramo `main`), porque o `baixar` substitui as pastas de `public/series/`.
- Regras gerais das histórias: `public/series/_historias/regras.md`; de cada série: `public/series/<serie>/regras.md`.
- Salve sempre nomeando as pastas: `npm run dados -- salvar <serie> _historias`.
- O ramo `dados` guarda as vozes (.pt) e o áudio das falas dos 3 episódios mais recentes, para uma correção regenerar só o que mudou.
- `public/series/<serie>/estado.json` guarda a próxima parte e o resumo da última.
- Tudo que muda fica no ramo `dados` (veja `ferramentas/dados.ts`). O ramo `main` só tem código.
- Cada sessão nova precisa rodar `bash voz/instalar.sh` (a máquina não guarda nada entre sessões; ~4 min).
- Tempos medidos (25/10, parte 1): instalar voz 4 min, criar 2 vozes 5 min (só na primeira vez), 30 falas 14,5 min. Render em qualidade média (padrão desde 01/11): ~21 min para 76 s, arquivo de ~30 MB (antes, em alta, ~55 min e ~60 MB).
- Desde 03/11 o render sai acelerado 1.1x (pedido do Iuri): mesmo roteiro, mesmas vozes (sem mudar o tom) e mesma produção, só ~10% mais curto (80 s de roteiro → ~73 s de vídeo). As metas de duração do roteiro não mudam. `--velocidade=1` volta ao normal.
- Produção visual (transições, câmeras, letreiros, partículas): `.claude/skills/roteirizar-episodio/producao.md`.
