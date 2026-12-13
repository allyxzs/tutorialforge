# 🎓 TutorialForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/tutorialforge/actions/workflows/ci.yml/badge.svg)

**Editor de tutoriais interativos para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. Monte **passos guiados com destaque e máscara** sobre uma **tela de jogo simulada** (vida, ouro, gemas, mapa, inventário, poção, coletar e atacar — tudo clicável e funcionando), com **balão e seta** apontando para o alvo, **condições de avanço** (clique, próximo, espera, coleta e tecla), **ramificação simples** quando o jogador falha ou demora, e um **player com progresso e estatísticas** (tempo, erros e pulos).

👉 **Use agora:** https://allyxzs.github.io/tutorialforge/

![Demonstração: o tutorial de exemplo avançando — boas-vindas no centro, destaque na vida, coleta de gemas com a tela escurecida e o passo de atacar o monstro](assets/demo.gif)

## Capturas

![Player com a tela escurecida pela máscara, furo exato no botão Coletar gema, seta apontando e balão mostrando o progresso de coleta 1/3](assets/print-player.png)

![Editor de passos com formulário (alvo, posição do balão, condição, ramificação) ao lado da lista dos 9 passos do exemplo](assets/print-editor.png)

![Conclusão do tutorial com estatísticas: 11,0s de tempo, 3 erros e 0 pulos, com vida 100, ouro 15 e gemas 3 na HUD](assets/print-conclusao.png)

## Como usar

1. **Comece pelo exemplo** — a página abre com **“Primeiros passos em Aurel”**, um tutorial genérico de **9 passos** (exemplo para brincar sem medo, **não é cânone** de nenhum jogo) que usa **todos os tipos de condição** e uma ramificação de verdade.
2. **Aperte ▶ Iniciar tutorial** — a tela escurece, o **alvo fica no furo da máscara** com anel luminoso e seta, e o balão explica o passo. Clicar no lugar errado **balança o balão e conta erro**; o passo só avança quando a condição é cumprida. Dá para **pular passo** (se o passo permitir), **pular o tutorial**, **reiniciar** e **testar a partir do passo selecionado** na lista.
3. **Edite os passos** ✏️ — crie, edite, duplique, reordene (↑↓) e exclua passos: título, texto, **alvo na HUD** (ou nenhum, com balão no centro), **posição do balão** (automática, cima, baixo, esquerda, direita), **condição de avanço**, permissão de pular e **ramificação** (se o tempo limite estourar ou os erros atingirem o limite, o player vai para o passo escolhido — ex.: voltar à explicação).
4. **Guarde e compartilhe** 💾 — o conjunto fica salvo automaticamente no navegador; salve versões na **biblioteca**, **exporte/importe em JSON** validado ou copie o **snippet JS** com os dados do tutorial para colar no seu jogo.

## Condições de avanço

| Condição | Avança quando… | Campos |
|---|---|---|
| 👉 Clicar no alvo | o jogador clica no elemento destacado (exige um alvo) | alvo |
| ▸ Próximo / qualquer lugar | aperta o botão **Próximo** do balão ou clica em qualquer lugar da tela | — |
| ⏳ Esperar X segundos | o tempo do passo completa X s (a dica mostra quanto falta) | segundos |
| 💎 Coletar N de um recurso | o recurso aumenta N desde o início do passo (**gemas** pelo botão Coletar gema, +1 por clique; **ouro** pelo Atacar, +5 por clique) | recurso, quantidade |
| ⌨️ Pressionar tecla | a tecla certa é pressionada (tecla errada conta erro) | tecla (ex.: `e`, `Enter`, `Espaço`) |

**Ramificação simples:** cada passo pode ter um destino de ramificação com gatilho por **tempo limite** (segundos no passo) e/ou **limite de erros**. No exemplo, o passo “Ataque o monstro!” volta à explicação anterior se demorar 30s ou errar 3 vezes.

**Validação:** alvo inexistente na HUD, ramificação para passo inexistente ou sem gatilho, recurso sem fonte na HUD simulada (condição impossível), condição “clicar” sem alvo e **ciclo de ramificação sem saída** (o tempo limite estoura antes da espera terminar em todos os passos do ciclo) são recusados ao salvar e ao importar — sem trocar o conjunto atual. Voltar a uma explicação que dá para cumprir é válido e incentivado.

**Estatísticas:** ao concluir (ou pular o tutorial), o painel mostra **tempo total, erros e pulos**; a barra de progresso mostra o passo atual (X de Y) durante o jogo.

API pública para usar/depurar no console: `window.TutorialForge = { state(), stats(), start(i), restart(), skipStep(), skipTutorial(), next(), clickTarget(id), pressKey(k), advanceTime(s), freezeClock(bool), highlightRect(), targetRect(), getSet(), setSet(set), loadPreset(), exportJSON(), importJSON(texto), version: "1.0.0" }`. O relógio do player é controlável (`freezeClock` + `advanceTime`), então esperas e tempos limites são testáveis sem esperar de verdade.

## Formato JSON

```json
{ "app": "tutorialforge", "version": 1, "name": "Meu tutorial",
  "steps": [ { "id": "p1", "title": "Colete gemas", "text": "Clique em Coletar gema.",
               "target": "hud-coletar", "balloon": "cima",
               "condition": { "type": "coletar", "resource": "gemas", "amount": 3 },
               "allowSkip": true, "branchTo": null, "timeoutSeconds": 0,
               "branchAfterErrors": 0 } ] }
```

Alvos possíveis: `hud-vida`, `hud-ouro`, `hud-gemas`, `hud-mapa`, `hud-inventario`, `hud-pocao`, `hud-coletar`, `hud-atacar` ou `null` (balão no centro). O import é **validado**: JSON de outro app, arquivo que não é JSON, alvo ou ramificação inexistentes, recurso sem fonte e ciclo sem saída são recusados **sem trocar o conjunto atual**.

## Limites honestos

- **HUD simulada, sem integração com engine**: a tela de jogo é um mock desenhado por código (vida/ouro/gemas funcionam dentro da simulação) — o TutorialForge não se conecta a Godot, Unity, RPG Maker nem ao seu jogo; use o JSON/snippet como roteiro e implemente o destaque na sua engine.
- **Ramificação simples**: um único destino por passo, com gatilho por tempo limite e/ou erros — sem variáveis, sem condições compostas e sem árvore de diálogo.
- **Formato JSON próprio** do TutorialForge; o snippet JS entrega os dados crus dos passos.
- **Biblioteca e autosave só neste navegador** (localStorage) — exporte o JSON para guardar/compartilhar de verdade.
- O tutorial **“Primeiros passos em Aurel” é um exemplo genérico, não-cânone**, feito só para demonstrar os recursos.

---

Feito com 💜 pela família Forge — arquivo único `index.html`, zero dependências.
