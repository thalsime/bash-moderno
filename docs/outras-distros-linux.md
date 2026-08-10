# Instalação em outras distribuições Linux

Este guia cobre Debian/Ubuntu, Fedora e Arch Linux. Para **Arch (EndeavourOS)** ele
foi validado na prática em 2026-08-10, e a seção específica logo abaixo registra o
que só apareceu no uso real; Debian/Ubuntu e Fedora continuam sendo referência
curada, não testada pelo autor. O outro sistema validado é o openSUSE
Tumbleweed/Slowroll, documentado separadamente.

## Arch / EndeavourOS (validado)

É a instalação mais barata das plataformas cobertas aqui: fora o ble.sh, tudo está
nos repositórios oficiais.

```bash
sudo pacman -S --needed starship fzf bat fd eza zoxide atuin bash-completion \
                        zsh zsh-autosuggestions zsh-syntax-highlighting zsh-completions
```

Três pontos que só aparecem no uso real:

**1. A cadeia de login é o inverso da do openSUSE.** No Arch o `/etc/profile` carrega
apenas o `/etc/bash.bashrc`, **nunca** o `~/.bashrc`. Portanto o `~/.bash_profile`
**precisa** encadear o `~/.bashrc`, e isso não duplica o `ble-attach` - ao contrário
do openSUSE, onde encadear duplicaria. Ver `docs/startup-e-pyenv.md`.

**2. O `PROMPT_COMMAND` chega como array, e um dos elementos vem vazio.** Ver a seção
seguinte: a causa é o systemd, não o Arch em si.

**3. Existe `aur/blesh`, mas na 0.3.4.** A configuração deste repositório foi
exercitada na linha 0.4.0-devel, então o guia segue recomendando o `make install` a
partir do código-fonte. Se você preferir o pacote, faça o `.bashrc` procurar nos dois
lugares:

```bash
for _blesh in ~/.local/share/blesh/ble.sh /usr/share/blesh/ble.sh; do
    if [[ -r $_blesh ]]; then
        source -- "$_blesh" --attach=none
        break
    fi
done
unset _blesh
```

No oh-my-zsh, o plugin do gerenciador de pacotes é o `archlinux` (equivalente ao
`suse` do openSUSE); ele traz `pacin`, `pacupg`, `pacrem` e os correspondentes do
AUR helper.

## PROMPT_COMMAND como array: é o systemd, não a distribuição

A partir do bash 5.1 o `PROMPT_COMMAND` pode ser um **array**, e dois produtores
comuns o usam assim:

- o `/etc/bash.bashrc` do Arch, que acrescenta o `printf` do título da janela;
- o `/etc/profile.d/80-systemd-osc-context.sh`, presente desde o **systemd 257**, que
  acrescenta o `__systemd_osc_context_precmdline`.

O segundo tem uma particularidade decisiva: antes de registrar o próprio hook, ele
insere de propósito um elemento **vazio** no índice 0, com este comentário no código:
"Legacy bashrc will assign PROMPT_COMMAND=, which is equivalent to assigning index 0
in the array. Leave an empty spot to handle this gracefully."

Já o `pyenv virtualenv-init` e o `zoxide init` manipulam a variável como texto. Num
array, eles acertariam apenas o índice 0 - silenciosamente. E se você normalizar o
array para string juntando os elementos com `;`, o elemento vazio produz um `;`
inicial; o `pyenv virtualenv-init` prefixa `_pyenv_virtualenv_hook;` e o resultado
fica `_pyenv_virtualenv_hook;;__systemd_osc_context_precmdline;...`, com o mesmo `;;`
que o PR #1 deste repositório documentou.

A correção que cobre os dois casos - o `;` no fim e o `;;` no meio - é normalizar
descartando elementos vazios:

```bash
_prompt_command_sanitize() {
    local _el _out=""
    if [[ "$(declare -p PROMPT_COMMAND 2>/dev/null)" == "declare -a"* ]]; then
        for _el in "${PROMPT_COMMAND[@]}"; do
            [[ -z ${_el//[[:space:];]/} ]] && continue
            _out="${_out:+$_out;}$_el"
        done
        unset PROMPT_COMMAND
        PROMPT_COMMAND=$_out
    else
        PROMPT_COMMAND="${PROMPT_COMMAND-}"
    fi
    while [[ $PROMPT_COMMAND == *';;'* ]]; do
        PROMPT_COMMAND="${PROMPT_COMMAND//;;/;}"
    done
    PROMPT_COMMAND="${PROMPT_COMMAND#;}"
    PROMPT_COMMAND="${PROMPT_COMMAND%;}"
}
```

Chame-a três vezes: logo após a detecção do array, após o `pyenv virtualenv-init` e
após o `zoxide init`.

Dois detalhes para não perder tempo: o problema **só aparece em login shell**, porque
o script do systemd vive em `/etc/profile.d`, que o shell interativo puro não lê; e,
na medição feita no Arch com **ble.sh 0.4.0-devel4, o `ble-attach` sobreviveu ao
`;;`** (`_ble_attached=1` e binds registrados com e sem a correção). Ou seja: a
sanitização é uma prevenção barata contra uma classe de erro real, não o conserto de
uma falha que se observe necessariamente nessa combinação de versões.

## Tabela de pacotes por distribuição

| Ferramenta | Debian/Ubuntu (apt) | Fedora (dnf) | Arch (pacman/AUR) |
|---|---|---|---|
| ble.sh | sem pacote - ver abaixo | sem pacote - ver abaixo | `aur/blesh` ou manual |
| Starship | sem pacote oficial - script | `starship` | `starship` |
| fzf | `fzf` | `fzf` | `fzf` |
| atuin | sem pacote estável - script | `atuin` (Fedora 38+) | `atuin` |
| zoxide | `zoxide` (Ubuntu 22.04+) | `zoxide` | `zoxide` |
| bat | `bat` | `bat` | `bat` |
| fd | `fd-find` (binário: `fdfind`) | `fd-find` | `fd` |
| eza | sem pacote antigo - ver abaixo | `eza` (Fedora 39+) | `eza` |

## ble.sh (todas as distribuições)

O ble.sh **nunca** tem pacote nas distribuições principais. Instale sempre a partir do
código-fonte:

```bash
git clone --recursive --depth 1 https://github.com/akinomyoga/ble.sh.git
make -C ble.sh install PREFIX=~/.local
```

O `make install` coloca os arquivos em `~/.local/share/blesh/`. A linha de ativação no
`.bashrc` é:

```bash
[[ $- == *i* ]] && source ~/.local/share/blesh/ble.sh --attach=none
# ... resto da configuração ...
ble-attach
```

## Starship (quando não há pacote)

No Debian/Ubuntu e em versões antigas sem pacote, use o script oficial:

```bash
curl -sS https://starship.rs/install.sh | sh
```

O binário vai para `/usr/local/bin/starship` por padrão.

## fd no Debian/Ubuntu

O pacote chama-se `fd-find` e o binário instalado é `fdfind`. Adicione um alias no
`.bashrc` para usar `fd` normalmente:

```bash
# Debian/Ubuntu: fd-find instala como fdfind
if command -v fdfind >/dev/null 2>&1 && ! command -v fd >/dev/null 2>&1; then
    alias fd=fdfind
fi
```

Alternativamente, crie um link simbólico:

```bash
ln -s "$(command -v fdfind)" ~/.local/bin/fd
```

## eza no Debian/Ubuntu antigo

Em versões anteriores ao Ubuntu 23.10/Debian 13, o `eza` não está no apt. Opções:

1. Instalar via Cargo (requer `cargo`):
   ```bash
   cargo install eza
   ```

2. Baixar o binário pré-compilado do GitHub Releases:
   ```bash
   EZA_VERSION=$(curl -s https://api.github.com/repos/eza-community/eza/releases/latest \
     | grep '"tag_name"' | head -1 | cut -d'"' -f4)
   curl -Lo /tmp/eza.tar.gz \
     "https://github.com/eza-community/eza/releases/download/${EZA_VERSION}/eza_x86_64-unknown-linux-musl.tar.gz"
   tar -xzf /tmp/eza.tar.gz -C ~/.local/bin/
   ```

## atuin e zoxide sem pacote

Quando não houver pacote na distribuição ou a versão for muito antiga:

```bash
# atuin
curl --proto '=https' --tlsv1.2 -LsSf https://setup.atuin.sh | sh

# zoxide
curl -sSfL https://raw.githubusercontent.com/ajeetdsouza/zoxide/main/install.sh | sh
```

Ambos instalam em `~/.cargo/bin/` ou `~/.local/bin/` dependendo da versão.

## Localização dos scripts do fzf por distribuição

O ble.sh integra com o fzf via a variável `_ble_contrib_fzf_base`, que deve apontar
para o diretório que contém os arquivos `key-bindings.bash` e `completion.bash`.

| Distribuição | Caminho dos scripts do fzf |
|---|---|
| Debian/Ubuntu | `/usr/share/doc/fzf/examples/` |
| Fedora | `/usr/share/fzf/shell/` |
| Arch | `/usr/share/fzf/` (confirmado: `key-bindings.bash`, `completion.bash` e as versões `.zsh`) |

Configure no `.bashrc` **antes** de carregar o ble.sh ou dentro do bloco de
configuração do ble.sh:

```bash
# Detecta o diretório dos scripts do fzf automaticamente
for _fzf_dir in \
    /usr/share/doc/fzf/examples \
    /usr/share/fzf/shell \
    /usr/share/fzf; do
    if [[ -f "$_fzf_dir/key-bindings.bash" ]]; then
        _ble_contrib_fzf_base="$_fzf_dir"
        break
    fi
done
unset _fzf_dir
```

## Guardas no .bashrc de exemplo

O `.bashrc` de exemplo deste repositório usa guardas `command -v` em torno de cada
configuração:

```bash
if command -v eza >/dev/null 2>&1; then
    alias ls='eza --icons=auto'
fi
```

Isso significa que peças não instaladas são simplesmente ignoradas sem causar erros.
Instale apenas o que quiser e o restante da configuração continua funcionando.
