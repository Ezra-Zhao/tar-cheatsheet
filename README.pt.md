# Folha de consulta do tar

[![GitHub](https://img.shields.io/badge/GitHub-Ezra--Zhao%2Ftar--cheatsheet-blue?logo=github)](https://github.com/Ezra-Zhao/tar-cheatsheet) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Ezra-Zhao/tar-cheatsheet/pulls)

Achou útil? Deixe uma ⭐ e fique à vontade para abrir issues e pull requests.

> 🌍 **Idiomas / Languages**: [中文](README.md) · [English](CHEATSHEET.md) · [Español](README.es.md) · **Português**

Uma página. Trinta entradas: criar e ler arquivos; as opções de compressão; extração com controle real (membros individuais, `-C`, `--strip-components`, os curingas do próprio tar); as regras de seleção (a ancoragem do `--exclude`, listas com `-T`/`-X`, o glob que o tar se recusa a fazer ao criar); anexar, atualizar e backups incrementais com seus limites duros; permissões e donos na extração; arquivos sparse e links; transmissão por pipes e ssh; e o contrato de códigos de saída que diz se algo funcionou de verdade. Nada de folclore: cada entrada foi **executada de verdade** contra uma árvore de testes — diretórios aninhados, links simbólicos e rígidos, um arquivo sparse de 64 MiB, arquivos de outro usuário, modos setuid e de escrita universal — com GNU tar 1.35, mais um arquivo de 1,2 GiB que continuava crescendo enquanto o tar o lia. Onde esta compilação surpreendeu (várias vezes), a folha diz isso.

Documentação oficial: https://www.gnu.org/software/tar/manual/

## Para quem é

- Quem usa `tar -czvf` / `tar -xzvf` todo dia, mas trava no "Not found in archive" ao extrair um único arquivo.
- Quem escreve scripts de backup: como funciona o arquivo snapshot incremental, por que na restauração é preciso repetir o `-g`, e se o código de saída 1 conta como falha.
- Quem move arquivos grandes: transmissão por pipes, ssh direto, divisão com split e remontagem, e como verificar de verdade.
- Quem já se queimou com permissões e donos: modos que mudam, donos que mudam, o bit setuid que some — o que é comportamento padrão e o que dá para mudar.

## Como usar

- **Imprima e cole na parede**: uma página, feita para imprimir.
- **Guarde no telefone** para restaurações em produção.
- **Use como índice**: as trinta entradas cobrem o conjunto de trabalho diário do tar — 6 de criação e inspeção, 7 de extração com controle, 5 de seleção, 4 de anexar/atualizar/incremental, 4 de permissões, donos e arquivos especiais, 4 de pipes, remoto e verificação.

## Teste em 30 segundos

```bash
tar --version                  # confirme primeiro a versão (ambiente verificado: GNU tar 1.35)
mkdir demo && echo hi > demo/a.txt
tar -czvf demo.tar.gz demo/    # criar
tar -tzvf demo.tar.gz          # liste os nomes primeiro: quase todo erro de extração nasce aí
```

## A combinação de ouro

```bash
tar -tf backup.tar.gz | grep 'o-arquivo-que-voce-procura'   # confira o nome exato do membro antes de extrair
```

## O que inclui

| Seção | Entradas | Conteúdo |
|---|---|---|
| 🧱 Criação e inspeção | 6 | Arquivo simples, gzip, bzip2/xz/zstd, -tf contra -tvf, busca com lista+grep, --diff |
| 📦 Extração com controle | 7 | Caminhos absolutos desativados, nome exato e a armadilha do ./, -C, --strip-components, curingas do tar, as três políticas de sobrescrita, -O para stdout |
| 🎯 Seleção | 5 | --exclude com e sem barra (duas ancoragens), listas -T/-X, --newer-mtime, o tar não faz glob ao criar |
| 🔁 Anexar, atualizar, incremental | 4 | -r e a regra do último que ganha, -u, --listed-incremental e sua armadilha na restauração, -A e --delete |
| 🔐 Permissões, donos e especiais | 4 | umask e -p, root restaura donos e --no-same-owner, --sparse, links simbólicos/rígidos e -h |
| 🌐 Pipes, remoto e verificação | 4 | -f - em fluxo e a forma ssh, split e remontagem com cat, a verificação honesta sem checksums, tabela de códigos de saída e falhas |
| **Total** | **30** | |

## Por que estas 30

1. **"Not found in archive" é o caso nº 1 do tar.** O arquivo está lá dentro, mas o nome guardado é `./hello.txt` ou `project/sub/notes.txt`, e pedi-lo pelo nome curto sai com código 2. Esta folha mediu o prefixo `./`, a correspondência exata e o resgate com `--wildcards`, um por um.
2. **Restaurar um incremental sem `-g` ressuscita os arquivos apagados.** A semântica do snapshot só se aplica se na extração você também passar `-g`; o experimento de controle demonstra: com `-g` a exclusão é respeitada, sem ele o arquivo volta. É o acidente de dados mais silencioso dos scripts de backup.
3. **Sair com 0 não prova que o arquivo esteja completo.** Um tar simples truncado dentro do preenchimento de blocos zero do final sai com 0 e só um aviso de "lone zero block"; o corte no meio de um membro é o que dá o 2. A folha transforma os códigos 0/1/2 em uma tabela de casos medidos.
4. **Um arquivo comprimido é somente leitura.** `-r`, `-u` e `--delete` respondem "Cannot update compressed archives" (código 2); os curingas do tar cruzam `/` ao corresponder, e `--exclude` com barra e sem barra são duas regras de ancoragem diferentes. Nada disso se aprende decorando opções: sai de executá-las.

## PRs são bem-vindos

Encontrou um erro ou um caso que vale a pena adicionar? Abra um issue ou um PR. Antes de enviar um comando, execute-o de verdade e anote sua versão de `tar --version`: esta folha só imprime o que foi executado.

## Mais folhas do mesmo autor

- [Folha de consulta do lsof](https://github.com/Ezra-Zhao/lsof-cheatsheet) — 50 afirmações verificadas
- [Folha de consulta do grep](https://github.com/Ezra-Zhao/grep-cheatsheet) — 57 afirmações verificadas
- [Folha de consulta do awk](https://github.com/Ezra-Zhao/awk-cheatsheet) — 65 afirmações verificadas
- [Folha de consulta do find + xargs](https://github.com/Ezra-Zhao/find-xargs-cheatsheet) — 65 afirmações verificadas
- [Folha de consulta do systemd](https://github.com/Ezra-Zhao/systemd-cheatsheet) — 76 afirmações verificadas
- [Folha de consulta do kubectl](https://github.com/Ezra-Zhao/kubectl-cheatsheet) — 75 afirmações verificadas
- [Folha de consulta do tmux](https://github.com/Ezra-Zhao/tmux-cheatsheet) — 73 afirmações verificadas
- [Folha de consulta de expressões regulares](https://github.com/Ezra-Zhao/regex-cheatsheet) — 100 afirmações verificadas
- [Folha de consulta do jq](https://github.com/Ezra-Zhao/jq-cheatsheet) — 48 afirmações verificadas
- [Folha de consulta do curl](https://github.com/Ezra-Zhao/curl-cheatsheet) — 46 afirmações verificadas
- [Folha de consulta do Docker](https://github.com/Ezra-Zhao/docker-cheatsheet) — 44 afirmações verificadas
- [Folha de consulta do ffmpeg](https://github.com/Ezra-Zhao/ffmpeg-cheatsheet) — 37 afirmações verificadas
- [Folha de consulta do Git](https://github.com/Ezra-Zhao/git-cheatsheet) — 30 afirmações verificadas
- [Folha de consulta do SQL](https://github.com/Ezra-Zhao/sql-cheatsheet) — 30 afirmações verificadas
- [Folha de consulta do SSH](https://github.com/Ezra-Zhao/ssh-cheatsheet) — 26 afirmações verificadas
- [Folha de consulta do Vim](https://github.com/Ezra-Zhao/vim-cheatsheet) — 22 afirmações verificadas

## Licença

MIT © 2026 Guangyi Zhao

---

📬 Discussão e avisos de novas folhas: Telegram [t.me/EzraZhao777](https://t.me/EzraZhao777) (novas folhas, correções e votações de temas)
