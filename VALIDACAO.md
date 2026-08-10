# Matriz de validação

Este projeto é mantido como referência pessoal e pública. Nem tudo foi testado
em todas as plataformas. A tabela abaixo diz o que foi de fato exercitado.

| Sistema | ble.sh | Starship | fzf | atuin | zoxide | eza/bat/fd | Status geral |
|---|---|---|---|---|---|---|---|
| openSUSE Tumbleweed / Slowroll | sim | sim | sim | sim | sim | sim | Validado |
| Debian / Ubuntu | - | - | - | - | - | - | Documentado, não testado |
| Fedora | - | - | - | - | - | - | Documentado, não testado |
| Arch (EndeavourOS) | sim | sim | sim | sim | sim | sim | Validado |
| macOS (Apple Silicon / Intel) | - | - | - | - | - | - | Documentado, não testado |
| Windows (WSL2) | - | - | - | - | - | - | Documentado (segue guia da distro) |
| Windows (MSYS2 / Git Bash) | - | - | - | - | - | - | Documentado, suporte parcial |

## O que foi exercitado no openSUSE (sob terminal real / pty)

- ble.sh anexa em shell interativo e em login shell (ble-attach uma única vez,
  apesar da cadeia /etc/profile -> .bashrc + .bash_profile -> .profile).
- Starship integrado via blehook PRECMD do ble.sh (detecta BLE_VERSION sozinho).
- fzf com os binds do contrib do ble.sh: C-t (arquivos) e M-c (cd).
- atuin com o C-r e a seta-cima (reassumidos sobre o fzf via idle-task); histórico
  do bash importado com `atuin import auto`.
- zoxide ativo (comando `j`/`ji`).
- bat como `cat` interativo e como MANPAGER; fd disponível.
- Aliases portados do oh-my-zsh carregados; funções auxiliares (git_main_branch,
  git_develop_branch, git_current_branch) definidas.
- pyenv ativo no PATH em login e interativo; eza ativo.

## O que foi exercitado no Arch / EndeavourOS (2026-08-10, sob pty)

- ble.sh 0.4.0-devel4 anexa em login shell (`_ble_attached=1`), com o
  `~/.bash_profile` encadeando o `~/.bashrc` - obrigatório aqui, porque o
  `/etc/profile` do Arch carrega apenas o `/etc/bash.bashrc`.
- Starship 1.26 integrado via `blehook PRECMD` no bash e `prompt_starship_precmd`
  no zsh, a partir do mesmo `~/.config/starship.toml`.
- fzf com `C-t` e `M-c` pelo contrib do ble.sh; atuin 18.19 reassumindo o `C-r`.
- zoxide (`j`), bat como `cat` e MANPAGER, fd e eza ativos.
- Aliases portados do oh-my-zsh, incluindo o bloco `pacman`/`yay` com os nomes do
  plugin `archlinux`.
- Normalização do `PROMPT_COMMAND` array (ver `docs/outras-distros-linux.md`): com
  ble.sh 0.4.0-devel4 o attach sobreviveu ao `;;`, então a sanitização entrou como
  prevenção, não como conserto de falha observada.
- Paridade no zsh 5.9.2 + oh-my-zsh: `zsh-autosuggestions` e
  `zsh-syntax-highlighting` (este por último), `^T`/`^[c` do fzf e `^R` do atuin.

## Checagens que dão falso negativo

Registradas porque custaram tempo na validação do Arch:

| Não use | Use |
|---|---|
| `ble/base/is-attached` | não existe; o sinal é `_ble_attached=1` |
| `ble-bind -m emacs --print` | `ble-bind -P` |
| "o `PROMPT_COMMAND` sumiu, logo anexou" | ele reaparece dentro de um comando rodado sob ble.sh |
| `whence -w starship_precmd` (zsh) | a função chama-se `prompt_starship_precmd` |
| `bash -i --rcfile arq` | `bash --rcfile arq -i` (na outra ordem o bash recusa a opção) |

## Verificação que depende de olho humano

- autosuggestions (sugestão em cinza) e realce de sintaxe: conferir ao abrir um
  terminal novo (não dá para automatizar de forma confiável).
