ï»¿# skill-videoprodutor ê¢â¬â o Produtor

> **Norte:** entro com **um link / fonte de dados** ê¢â â sai o **plano + a execuêÂ§êÂ£o** de um **vêÂ­deo profissional** (propaganda ou explicativo). Uma coisa sêÂ³, ponta a ponta.

**videoprodutor** ("o Produtor") êÂ© o **orquestrador** do ecossistema de vêÂ­deo do usuêÂ¡rio, empacotado como skill
instalêÂ¡vel. Ele nêÂ£o reinventa render nem geraêÂ§êÂ£o ê¢â¬â **coordena as peêÂ§as que jêÂ¡ existem** (planejamento, direêÂ§êÂ£o,
prompt, imagem, voz, render) numa linha de montagem êÂºnica. SaêÂ­da em **16:9 e 9:16**, dark premium ARCKHÉ AI,
**tudo local** (sem chave de API). Imagem (flux2-klein) êÂ© o padrêÂ£o; **SVG êÂ© fallback automêÂ¡tico** quando nêÂ£o hêÂ¡
servidor de imagem.

**VersêÂ£o da Skill:** `v0.2.0` êÂ· esquema `vX.yy.xxx` (yy = recurso, xxx = bug) êÂ· histêÂ³rico em [`skill/videoprodutor/CHANGELOG.md`](skill/videoprodutor/CHANGELOG.md).

## Por que existe

O usuêÂ¡rio jêÂ¡ tem ~11 skills e 6 motores de vêÂ­deo espalhados. **~70% da fêÂ¡brica jêÂ¡ existe**, mas falta a peêÂ§a que
**conecta o link êÂ  execuêÂ§êÂ£o automêÂ¡tica**. Esta skill êÂ© essa peêÂ§a.

DecisêÂ£o estratêÂ©gica: **nêÂ£o refazer do zero, nêÂ£o manter silos** ê¢â¬â montar a fêÂ¡brica reusando o que jêÂ¡ funciona,
com Remotion como motor de render unificado (camada cARCKHÉ do pixflow + componentes do remotion-templates para
texto cinêÂ©tico e ilustraêÂ§êÂ£o de têÂ³pico).

## A linha de montagem

```
LINK / FONTE
  ê¢â â entender (tema, dados, êÂ¢ngulo)
  ê¢â â PLANO        (video-plan-editor ê¢â â plano-edicao.json: roteiro, beats, têÂ³picos, CTA)
  ê¢â â DIREêâ¡êÆO+IMG  (mdd/promptprof brief fiel ê¢â â flux2-klein imagem  OU  SVG auto)
  ê¢â â VOZ+TIMING   (ARCKHÉvox/Kokoro narraêÂ§êÂ£o + duraêÂ§êÂµes + timestamps)
  ê¢â â RENDER       (3 camadas: parallax/cARCKHÉ + texto cinêÂ©tico + ilustraêÂ§êÂ£o de têÂ³pico)
  ê¢â â VêÂDEO PROFISSIONAL  (preset: propaganda | explicativo êÂ· 16:9 + 9:16)
```

## Instalar

```bash
npx skills add linnoff88-dev/skill-videoprodutor
```

Ou manualmente: copie/symlink `skill/videoprodutor` para `~/.claude/skills/videoprodutor`.

## O que ela faz

As **3 camadas** que tornam um vêÂ­deo "profissional" (nêÂ£o slideshow):

1. **CARCKHÉ** ê¢â¬â fundo com profundidade (imagem + vêÂ©u + parallax/ken-burns).
2. **Texto cinêÂ©tico** ê¢â¬â nêÂºmero/têÂ­tulo/êÂªnfase animados (GSAP).
3. **IlustraêÂ§êÂ£o do têÂ³pico** ê¢â¬â êÂ­cone/diagrama/contador que mostra o que se narra (SVG animado no fallback).

Linha de montagem: `link ê¢â â plano (vpe) ê¢â â roteiro ê¢â â voz (Kokoro) ê¢â â arte (flux2-klein OU SVG auto) ê¢â â compor (3 camadas) ê¢â â validar ê¢â â render 16:9 + 9:16`.

## IntegraêÂ§êÂ£o: `remotion-templates` (peêÂ§a oficial das camadas 2 e 3)

Os [**remotion-templates**](https://github.com/linnoff88-dev/remotion-templates) ê¢â¬â 81 componentes Remotion (React, sêÂ³ hooks do Remotion, sem CSS keyframes nem libs externas) ê¢â¬â sêÂ£o a biblioteca que o Produtor usa para **texto cinêÂ©tico** e **ilustraêÂ§êÂ£o de têÂ³pico**. O mapa êÂ© quase 1:1 com as 3 camadas:

| Camada | Categorias do remotion-templates |
|---|---|
| **1 êÂ· CARCKHÉ** | CARCKHÉtic (ken-burns, parallax-pan, vignette, film-burn) êÂ· Background êÂ· Transition |
| **2 êÂ· Texto cinêÂ©tico** | Text (animated-text, typewriter, glitch, slide, pulsing) êÂ· Intro/Outro (chapter-title, lower-third, end-card) |
| **3 êÂ· IlustraêÂ§êÂ£o do têÂ³pico** | Charts & Data (stat-counter, progress, comparison, donut) êÂ· Content Animation (animated-list, progress-steps, countdown) |

**O melhor lar do `remotion-templates` êÂ© o videoprodutor** (que jêÂ¡ o adota como peêÂ§a oficial) e o
[**video-plan-editor**](https://github.com/linnoff88-dev/skill-video-plan-editor) (render nativo Remotion no
roadmap); o [**pixflow**](https://github.com/linnoff88-dev/pixflow) êÂ© o par complementar perfeito ê¢â¬â faz o fundo
cARCKHÉ, enquanto o remotion-templates faz o texto/dados por cima (mesmo motor Remotion no pipeline). As
skills `remotion`/`remotion-best-practices` o aproveitam como referêÂªncia.

## ConteêÂºdo

- `skill/videoprodutor/SKILL.md` ê¢â¬â gatilho + fluxo + regras de ouro.
- `skill/videoprodutor/references/` ê¢â¬â pipeline, mapa-libs-motion (qual lib por tarefa), safe-zones (9:16), fallback-svg.
- `skill/videoprodutor/scripts/` ê¢â¬â molde testado: `composition-template.mjs` (3 camadas, auto imagemê¢â âSVG, safe zones), `gen-imgs.mjs` (flux2-klein), `svg-icons.mjs` (êÂ­cones SVG animados), `fetch-fonts.mjs`.

## DependêÂªncias (resumo)

Node 22+, FFmpeg, HyperFrames (`npx hyperframes`), internet no render (GSAP via CDN), Kokoro TTS + GPU (voz).
Opcional (com fallback SVG): servidor de imagem ARCKHÉimg/flux2-klein em `:8000`.

PeêÂ§as reusêÂ¡veis vivem em projetos prêÂ³prios: `~/projetos/pixflow` (render cARCKHÉ), `~/projetos/skill-video-plan-editor`,
`~/projetos/mdd`, `~/projetos/promptprof`, `~/projetos/fontefilm`, `~/projetos/remotion-templates`,
`~/projetos/ARCKHÉimg` (flux2-klein), `~/projetos/ARCKHÉvox` (voz).

## Origem

ExtraêÂ­da e consolidada do projeto de arquitetura `videoprodutor` (docs `00..08` + caso de referêÂªncia funcional
`videos/hormozi-12-dicas`, 3 camadas validadas). Esta skill êÂ© a destilaêÂ§êÂ£o executêÂ¡vel daquela anêÂ¡lise.

---

Projeto  - ARCKHÉe