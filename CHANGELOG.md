# Changelog

All notable changes to My Owl Planner Lite. / Todas as mudanças importantes do My Owl Planner Lite.

## [1.1.0] — 2026-11

### Added
- **No active task notice**: every 10, 20 or 30 minutes (or off) while nothing is running. Clicking it opens a new task with "Start now". If you're away (past the inactivity limit), it waits until you're back.
- **Auto-pause on inactivity**: after the inactivity limit (15/30/45/60 min, default 30) without mouse or keyboard, or with the screen locked or the computer asleep, the running task is paused from the moment you stopped. When you're back, the owl tells you and you choose: a break (keep paused or resume) or "I was working" (undo the pause). Only idle time is used; nothing looks at apps or sites.
- **Shorter inactivity** (5 min or more, below the limit): count as worked (default) or ask when you're back.
- **Finish dialog**: new "Inactivity" reason, pre-filled with the time you were away (editable), with a reminder.
- **"Already done"**: log a task after the fact (day, start and end). Rejects end before start, future times and overlaps with other tasks, then opens the finish dialog. Counted on the day it was done and kept out of "To get started".
- Dashboard: "Inactivity" among the time-lost reasons (only the time away counts).
- **What's new notice**: after an update, the owl shows what changed the first time the app opens, with a button to the guide on the website.

### Novidades
- **Aviso de nenhuma tarefa ativa**: a cada 10, 20 ou 30 minutos (ou desligado) enquanto nada está rodando. Clicar abre a nova tarefa com "Começar agora". Se você estiver fora (acima do limite de inatividade), o aviso espera você voltar.
- **Pausa automática por inatividade**: depois do limite (15/30/45/60 min, padrão 30) sem mouse e teclado, ou com a tela bloqueada ou o computador suspenso, a tarefa é pausada desde o momento em que você parou. Ao voltar, a coruja avisa e você escolhe: era pausa (deixar pausada ou retomar) ou "Eu estava trabalhando" (desfaz a pausa). Usa só o tempo ocioso; nada olha apps ou sites.
- **Inatividade menor** (5 min ou mais, abaixo do limite): contar como trabalhado (padrão) ou perguntar ao voltar.
- **Avaliação ao finalizar**: motivo novo "Inatividade", já preenchido com o tempo fora (editável), com um lembrete.
- **"Já fiz"**: cadastrar uma tarefa depois de feita (dia, início e fim). Recusa fim antes do início, horário no futuro e sobreposição com outras tarefas, e abre a avaliação. Conta no dia em que foi feita e fica fora do "Para começar".
- Dashboard: "Inatividade" entre os motivos de tempo perdido (conta só o tempo fora).
- **Aviso de novidades**: depois de uma atualização, a coruja mostra o que mudou na primeira vez que o app abre, com um botão para o guia no site.

## [1.0.0] — 2026-11

First public release. / Primeira versão pública.

### Highlights
- Task widget for Windows 10 and 11 with time estimates, categories, play/pause with a reason, and finish with what got in the way and mood before/after.
- Progress bar over every window (top, bottom or sides). By default it shows up every 1–5 minutes for ~3 seconds and lets clicks pass through when hidden; it can also stay always visible.
- Progress on the taskbar button; one click opens or collapses the panel.
- Owl notifications with optional hoot and rotating (or your own) messages.
- Dashboard: Day and Period views (week, month, year, custom) with focus by category, completed × not completed, estimate accuracy, mood, time lost and productive hours.
- Light (default) and dark themes; English, Portuguese and Spanish.
- Demo mode with ~2 years of simulated data.
- SQLite storage with daily backups and JSON export.
- Installer (NSIS) and portable `.exe`, both with in-app updates from GitHub Releases (always asks first).
- Report a bug or send a message from **Settings → About**, with the app and Windows versions filled in.

### Destaques
- Widget de tarefas para Windows 10 e 11 com tempo estimado, categorias, play/pausa com motivo e finalização com o que atrapalhou e o humor antes/depois.
- Barra de progresso por cima de todas as janelas (topo, base ou laterais). Por padrão aparece a cada 1–5 minutos por ~3 segundos e deixa os cliques passarem quando escondida; também pode ficar sempre visível.
- Progresso no botão da barra de tarefas; um clique abre ou recolhe o painel.
- Avisos da coruja com pio opcional e frases que variam (ou as suas).
- Dashboard: abas Dia e Período (semana, mês, ano, personalizado) com foco por categoria, concluídas × não concluídas, precisão das estimativas, humor, tempo perdido e horários produtivos.
- Tema claro (padrão) e escuro; português, inglês e espanhol.
- Modo demonstração com ~2 anos de dados simulados.
- Dados em SQLite com backup diário e exportação em JSON.
- Instalador (NSIS) e `.exe` portátil, os dois com atualização pelo próprio app a partir das Releases do GitHub (sempre pergunta antes).
- Reportar um bug ou mandar uma mensagem em **Configurações → Sobre**, com as versões do app e do Windows já preenchidas.
