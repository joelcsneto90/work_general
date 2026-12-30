# work_general

Instruções, skills, agents e configurações do Claude Code, do Codex **e do GitHub Copilot**
(CLI e VS Code) que valem para **todos** os meus projetos — comportamento do agente, boas
práticas e como trabalhar comigo. Nada específico de linguagem ou stack: isso fica no
`CLAUDE.md`/`AGENTS.md`/`.github/copilot-instructions.md` de cada projeto.

Cada peça é independente: instalo tudo ou só o que interessa.

## Estrutura

| Pasta | Conteúdo |
| --- | --- |
| `instructions/` | Módulos de instruções (copiados e importados via `@` no Claude, concatenados no Codex/Copilot) |
| `skills/` | Skills globais (`handoff`, `roadmap`, `execute-roadmap`, `web-fetch-spa`) |
| `agents/` | Subagents globais (vazio por enquanto) |
| `statusline/` | Status line do Claude (`statusline.js`, só Node built-in), preset do Codex (`codex-status-line.json`) e do footer do Copilot CLI (`copilot-footer.json`) |
| `scripts/install.ps1` | Instalador seletivo |
| `scripts/vscode-profile.ps1` | Perfis do VS Code por stack (extensões, settings, atalhos, associação de workspace) |
| `workspaces/` | Exemplo de `.code-workspace` para cada perfil do VS Code |

### Módulos de instruções

| Módulo | O que cobre |
| --- | --- |
| `communication` | Voz enxuta inspirada no caveman (sem cerimônia, resposta primeiro, explica sem palestra), idioma, franqueza |
| `coding-discipline` | Karpathy geral + extras: pensar antes, ler antes de escrever, simplicidade, mudanças cirúrgicas, causa raiz, metas verificáveis, poucos round-trips de I/O e poucas passadas; extras de debug/verificação do superpowers |
| `files-and-output` | Diretório temp `~/Documents/AIs/temp/<projeto>`, pastas de handoff/roadmap, configs e secrets |
| `tooling` | Excluir `bin/obj/node_modules` em buscas no shell, SPA via Playwright, nome de branch `feature/jn_*`, ambiente Windows |
| `sessions` | Handoff só quando pedido, roadmap e sua execução, memória |
| `dictionary` | Dicionário global das minhas expressões (`macfe`, `ccp`, …); complementado pelo `<repo>/dictionary.md` de cada projeto |

### Skills

| Skill | Uso |
| --- | --- |
| `handoff` | Handoff de sessão em `~/Documents/AIs/handoffs`, só quando pedido |
| `roadmap` | Plano de implementação em `~/Documents/AIs/roadmaps` (só planeja), com loop de crítica do plano e `Revisit if` por decisão |
| `execute-roadmap` | Executa um roadmap task a task: pré-scan de dependências, inline ou subagent por task, revisão independente (spec, qualidade, abordagem), verificação do "Done when", comportamento como fonte da verdade em migrações, rulings e lições no arquivo, propostas de instrução no fim. Versão enxuta do `subagent-driven-development` do [obra/superpowers](https://github.com/obra/superpowers) |
| `web-fetch-spa` | Renderiza páginas SPA/JS com Playwright |

## Instalação

```powershell
./scripts/install.ps1 -List                     # o que está disponível
./scripts/install.ps1 -All                      # tudo no Claude Code (~/.claude)
./scripts/install.ps1 -All -Codex               # tudo no Codex (~/.codex)
./scripts/install.ps1 -All -Copilot             # tudo no Copilot CLI + VS Code (~/.copilot)
./scripts/install.ps1 -Instructions communication,coding-discipline -Skills handoff,roadmap
./scripts/install.ps1 -Statusline
```

Sem `-Codex`/`-Copilot` o alvo é o Claude Code; um alvo por execução (para os três, rode três
vezes). `-Dir` troca a pasta de destino.

Tudo é **copiado**: o diretório global passa a pertencer à máquina e nada lá aponta para este
repo (nem junction, nem `@import`, nem caminho). Assim dá para ajustar algo só numa máquina sem
afetar os outros clones, e uma mudança aqui só chega numa máquina quando o install roda nela de
novo — o que sobrescreve as cópias locais, com backup.

### Claude Code

Sempre com backup em `~/.claude/backups/work_general-<timestamp>/`:

- **Instruções** → cópia para `~/.claude/instructions/<módulo>.md` + bloco
  `<!-- work_general:begin/end -->` no `~/.claude/CLAUDE.md` com
  `@~/.claude/instructions/<módulo>.md` (caminho absoluto). O resto do arquivo não é tocado.
  Rodar de novo substitui o bloco.
- **Skills** → cópia para `~/.claude/skills/<nome>` (junctions antigas são trocadas pela cópia).
- **Agents** → cópia para `~/.claude/agents/`.
- **Statusline** → cópia para `~/.claude/statusline.js` + merge no `~/.claude/settings.json`,
  apontando para essa cópia.

### Codex (`-Codex`)

Backup em `~/.codex/backups/work_general-<timestamp>/`:

- **Instruções** → o Codex não tem `@import`, então o conteúdo dos módulos é **concatenado** no
  bloco marcado do `~/.codex/AGENTS.md`.
- **Skills** → mesmas cópias, em `~/.codex/skills/`. A mesma pasta serve aos dois:
  `agents/openai.yaml` é metadado do Codex (invocação `$handoff`, implícita ou não) e o Claude
  ignora.
- **Agents** → ignorados (o Codex usa outro formato, TOML).
- **Statusline** → o Codex não aceita script, só itens prontos. O `[tui] status_line` do
  `config.toml` é preenchido com a lista de `statusline/codex-status-line.json`; o resto do
  arquivo não é tocado.

### GitHub Copilot (`-Copilot`)

O `~/.copilot` é lido pelo Copilot CLI e pelo Copilot Chat do VS Code. Backup em
`~/.copilot/backups/work_general-<timestamp>/`:

- **Instruções** → conteúdo dos módulos **concatenado** no bloco marcado do
  `~/.copilot/copilot-instructions.md` (o `@` do Copilot só aceita arquivos dentro do repo ou da
  pasta de instruções, não caminho absoluto).
- **Skills** → mesmas cópias, em `~/.copilot/skills/`. O VS Code também lê
  `~/.claude/skills`, então lá as skills já aparecem só com a instalação do Claude.
- **Agents** → ignorados (o Copilot usa outro formato, `*.agent.md`).
- **Statusline** → o script do Claude depende de dados só do Claude (conta, limites, modo), então
  não serve aqui. Os flags `footer.show*` de `statusline/copilot-footer.json` (effort, contexto,
  quota, branch, diretório, linhas alteradas) entram no `~/.copilot/settings.json`; as outras
  chaves não são tocadas. Só afeta o CLI.

### Usar só em um projeto

No `CLAUDE.md` do projeto, importe só os módulos que fazem sentido:

```markdown
@~/.claude/instructions/coding-discipline.md
```

Se o módulo já estiver importado no `~/.claude/CLAUDE.md` global, não precisa repetir no projeto.

## Perfis do VS Code

Extensões são por **perfil**: um workspace só consegue *recomendar* extensões
(`extensions.recommendations`), e habilitar/desabilitar por workspace é só pela UI, sem arquivo
versionável. Por isso cada stack tem um perfil, e o workspace é associado a ele.

| Perfil | Extensões (além de Claude Code, GitHub Copilot Chat, VS Keybindings, ferramentas Azure, Bicep, HTML CSS Support e Prettier, em todos) |
| --- | --- |
| `default` | — |
| `dotnet` | .NET Install Tool, C#, C# Dev Kit |
| `angular` | ESLint, Angular Language Service |
| `react` | ESLint |

TypeScript, JavaScript, HTML e CSS já vêm no VS Code.

Cada perfil recebe uma **cópia independente** dos settings, atalhos e extensões comuns,
incluindo as já instaladas no Default, mais as extensões da stack. O script não remove extensões
nem altera outras chaves do `settings.json`. O pacote Azure Tools, Foundry Toolkit e Microsoft Foundry
não são copiados do Default: as outras ferramentas do pacote são instaladas individualmente.
Claude Code (`anthropic.claude-code`) e GitHub Copilot Chat (`github.copilot-chat`) ficam na lista
comum. O Copilot Chat pode aparecer como **Built-in** em **Extensions**; o script não muda uma
extensão que o usuário desabilitou para habilitada.
Os settings base (`workbench.sideBar.location: right`, tema `Visual Studio Dark`,
`claudeCode.preferredLocation: sidebar`, Source Control em árvore com pastas compactadas
como o Git Changes do Visual Studio, e não anexar o arquivo aberto no editor ao chat do
Copilot nem do Claude Code) são gravados no `settings.json` de cada perfil selecionado. Rode o script
novamente para propagar mudanças; não há herança desses recursos em tempo de execução.
Os atalhos comuns vão no `keybindings.json` de cada perfil: `F2` renomeia o símbolo,
`F12` vai à definição e `Ctrl+M` recolhe o bloco quando o editor está em foco. Atalhos
personalizados já existentes no arquivo mantêm prioridade.
O Codex não tem setting para isso: o arquivo aberto só sai do contexto pelo toggle no composer.

```powershell
./scripts/vscode-profile.ps1 -Name default,dotnet,angular,react             # cria o que falta e sincroniza
./scripts/vscode-profile.ps1 -Name angular -Open D:\path\Projeto.code-workspace   # + associa o workspace
```

Roda no Windows e no Linux (PowerShell 7 `pwsh` e o comando `code` no PATH; no Linux usa
`~/.config/Code/User`). Se um perfil selecionado compartilhava settings, extensões ou atalhos, feche
o VS Code antes de rodar: o script faz backup do `storage.json` e desativa esse compartilhamento.
Perfil novo abre uma janela na criação, pois o CLI só instala extensões em perfis que já existem.
Layout específico das views (ex.: arrastar o Claude Code para a barra da direita) é estado de UI e não
é copiado. A configuração fica em `$DefaultExtensions`, `$DefaultSettings`, `$DefaultKeybindings`
e `$Profiles` no script.

### Exemplos de workspace

`workspaces/<perfil>.code-workspace` é o ponto de partida de um projeto novo: copie para a pasta do
projeto, renomeie, ajuste `folders` e associe ao perfil com `-Open`.

O de `dotnet` usa `dotnet.preferCSharpExtension: true`: os projetos carregam só pela extensão C#, sem o
C# Dev Kit, que não suporta tipos de projeto legados. Com mais de uma `.sln` no workspace, abra a
desejada com `.NET: Open Solution`; sem isso, a navegação entre arquivos não funciona.

## Adicionando coisas

- **Instrução** → novo `instructions/<tema>.md` começando com `## <Título>`. Só regras que valem
  para qualquer projeto.
- **Skill** → `skills/<nome>/SKILL.md` (frontmatter `name` + `description`).
- **Agent** → `agents/<nome>.md`.

O que for específico de projeto ou stack fica no repo do projeto.
