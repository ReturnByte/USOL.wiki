# Comandos

```bash
usol                     # tela de ajuda com todos os comandos
usol -h / usol --help    # idem
usol <comando> -h        # ajuda detalhada de um comando específico
```

A maioria dos comandos que alteram o sistema aceita:

- `-y` / `--yes` — não pede confirmação antes de aplicar
- `--dry-run` — simula a operação e mostra a tabela do que aconteceria, sem alterar nada

---

## Gerenciamento de pacotes

### `usol update`
Atualiza a lista de pacotes disponíveis nos repositórios (equivalente a `apt update`). Exige `sudo`.

```bash
sudo usol update
```

### `usol upgrade [-y] [--dry-run]`
Atualiza os pacotes instalados, mostrando antes uma tabela com o que será atualizado.

```bash
usol upgrade --dry-run   # só simula
sudo usol upgrade -y     # aplica sem perguntar
```

### `usol full-upgrade [-y] [--dry-run]`
Atualização completa do sistema (equivalente a `apt full-upgrade`/`dist-upgrade`), incluindo casos em que é preciso instalar ou remover dependências para concluir a atualização.

### `usol install <pacote...> [-y] [--dry-run] [--purge]`
Instala um ou mais pacotes.

```bash
usol install htop cowsay --dry-run
sudo usol install htop cowsay -y
```

`--purge` faz com que pacotes removidos durante a transação (ex: por conflito) sejam purgados em vez de apenas removidos.

### `usol remove <pacote...> [-y] [--dry-run]`
Remove pacotes, mantendo os arquivos de configuração.

### `usol purge <pacote...> [-y] [--dry-run]`
Remove pacotes e também seus arquivos de configuração.

### `usol autoremove [-y] [--dry-run]`
Remove pacotes que foram instalados automaticamente como dependência e não são mais necessários.

### `usol autopurge [-y] [--dry-run]`
Mesma limpeza automática do `autoremove`, mas purgando as configurações dos pacotes órfãos também.

### `usol clean`
Limpa o cache local de pacotes `.deb` baixados (`/var/cache/apt/archives`), mostrando quanto espaço foi liberado. Exige `sudo`.

---

## Consulta

### `usol show <pacote...>`
Exibe os detalhes completos de um pacote (versão, dependências, descrição, tamanho, etc.), com os campos principais destacados em cores.

```bash
usol show curl
```

### `usol search <termo> [--limit N]`
Pesquisa pacotes pelo nome ou descrição. Pacotes já instalados aparecem marcados com `●`.

```bash
usol search "editor de texto" --limit 50
```

### `usol list [termo] [--installed] [--upgradable]`
Lista pacotes instalados (padrão) ou atualizáveis (`--upgradable`). Um termo opcional filtra pelo nome.

```bash
usol list                # todos os instalados
usol list nginx          # instalados que contêm "nginx" no nome
usol list --upgradable   # só os que têm atualização disponível
```

### `usol history [--limit N]`
Mostra o histórico de operações do APT (`/var/log/apt/history.log`) de forma legível — data, comando executado e tipo de ação (instalação, remoção, atualização).

---

## Extras USOL

Comandos que não existem no APT tradicional.

### `usol info`
Painel com informações do sistema: distribuição, kernel, arquitetura, uptime, quantidade de pacotes instalados, pacotes atualizáveis e tamanho do cache do APT.

### `usol doctor`
Diagnóstico rápido de saúde do sistema de pacotes:
- pacotes com instalação incompleta (`dpkg --audit`)
- inconsistência de dependências (`apt-get check`, requer `sudo`)
- pacotes retidos (`hold`)
- pacotes órfãos (candidatos a `autoremove`)

### `usol stats`
Estatísticas gerais dos pacotes instalados: total de pacotes, espaço total ocupado e um ranking visual (gráfico de barras) dos 10 maiores pacotes.

### `usol size [--top N]`
Lista os pacotes que mais ocupam espaço em disco, do maior para o menor (padrão: 20 primeiros).

```bash
usol size --top 10
```

### `usol fetch`
Lê os espelhos (mirrors) configurados no `sources.list` e `sources.list.d/`, mede a latência de cada um com `curl` e mostra um ranking colorido (verde = rápido, amarelo = médio, vermelho = lento/timeout).
