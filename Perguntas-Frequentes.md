# Perguntas Frequentes

**O USOL substitui o APT?**
Não. O USOL é uma camada por cima do `apt-get`/`apt-cache`/`dpkg` — todo o trabalho pesado continua sendo feito pelas ferramentas originais do sistema. O USOL só reorganiza a saída e adiciona confirmação visual e comandos extras.

**Funciona no Ubuntu/Mint/Pop!_OS?**
Sim, qualquer distribuição baseada em Debian que use APT funciona. Veja a lista completa em [Home](Home#compatibilidade).

**Preciso desinstalar o `apt` ou o Nala para usar o USOL?**
Não, o USOL convive normalmente com o `apt` e com qualquer outro frontend. Você pode alternar entre eles quando quiser.

**O `--dry-run` realmente não altera nada no sistema?**
Correto. Ele roda o `apt-get` em modo de simulação (`-s`), que é somente leitura — nenhum pacote é instalado, removido ou atualizado nesse modo.

**Por que alguns comandos pedem senha (`sudo`) e outros não?**
Comandos que só consultam informação (`show`, `search`, `list`, `info`, `stats`, `size`, `history`, `fetch`, e qualquer comando com `--dry-run`) não precisam de root. Comandos que realmente alteram o sistema (`update`, `install`, `remove`, `purge`, `upgrade`, `clean`, sem `--dry-run`) pedem `sudo`, do mesmo jeito que o `apt` pediria.

**Posso usar o USOL em scripts/automação?**
Sim. Use sempre `-y` para não travar esperando confirmação, e trate o código de saída (0 = sucesso) como faria com o `apt-get`.

**Como reporto um bug ou sugiro uma funcionalidade?**
Abra uma [issue no repositório](https://github.com/ReturnByte/USOL/issues).

**Quem criou o USOL?**
Passos, OMAR. O crédito de autoria é protegido por uma verificação de integridade no próprio código.