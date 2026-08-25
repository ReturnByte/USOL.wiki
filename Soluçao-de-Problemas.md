# Solução de Problemas

## `sudo usol <comando>` diz "comando não encontrado"

Esse é o problema mais comum. O `sudo` **não usa o seu `$PATH` normal** — ele usa uma lista fixa de pastas chamada `secure_path`, definida em `/etc/sudoers`, algo como:

```
Defaults secure_path="/usr/sbin:/usr/bin:/sbin:/bin"
```

Se o atalho do `usol` estiver em `~/.local/bin` (instalação padrão para o usuário), ele **não está** nessa lista — por isso funciona sem `sudo`, mas falha com `sudo`.

**Correção:** crie o atalho também em `/usr/bin` (dentro do `secure_path`):

```bash
sudo ln -sf ~/scripts/USOL/usol.py /usr/bin/usol
```

Depois disso, tanto `usol doctor` quanto `sudo usol doctor` funcionam.

## `usol doctor` mostra "requer privilégios de root" na checagem de dependências

A checagem `apt-get check` precisa travar o `dpkg` para rodar de verdade, o que exige root. Rode:

```bash
sudo usol doctor
```

(depois de aplicar a correção do `secure_path` acima, se ainda não tiver feito).

## `ModuleNotFoundError: No module named 'rich'`

A biblioteca `rich` não está instalada para o Python que está executando o script. Instale com:

```bash
sudo apt install python3-rich
```

Se você usa um ambiente virtual (`venv`) ou instalou via `pip install --user`, confirme que está usando o mesmo interpretador Python ao rodar `usol` com `sudo` — o `sudo` normalmente executa como root, que pode não enxergar pacotes instalados só para o seu usuário. Instalar via `apt` (pacote do sistema) evita esse problema.

## "verificação de integridade falhou (crédito do criador foi alterado)"

O USOL protege o crédito de autoria (`Passos, OMAR`) com uma verificação de hash. Se essa mensagem aparecer, o valor da variável `_CREATOR_NAME` no início de `usol.py` foi alterado (por exemplo, ao editar o arquivo manualmente). Restaure o valor original para o script voltar a funcionar.

## Uma tabela ou painel aparece com bordas desalinhadas

Isso normalmente é um problema de fonte/terminal que não renderiza corretamente algum emoji específico. Se acontecer, abra uma [issue no repositório](https://github.com/ReturnByte/USOL/issues) informando qual comando e qual terminal/fonte você está usando.

## Um comando de instalação/remoção não faz nada mesmo devendo

Rode o mesmo comando com `--dry-run` para ver a simulação exata do que o USOL enxergou:

```bash
usol install <pacote> --dry-run
```

Se a tabela aparecer vazia mas você espera uma mudança, é provável que o `apt-get` já considere o sistema no estado desejado (por exemplo, pacote já instalado na versão mais recente, ou dependências retidas por outro motivo). Rode o equivalente puro do `apt-get -s <comando>` para comparar a saída bruta.