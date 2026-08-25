# Instalação

## Requisitos

- Python 3.8 ou superior
- Biblioteca [`rich`](https://pypi.org/project/rich/)
- `apt`, `apt-get`, `apt-cache` e `dpkg` disponíveis no sistema (qualquer distro baseada em Debian já tem isso por padrão)

Instale a dependência, caso ainda não tenha:

```bash
sudo apt install python3-rich
# ou, se preferir via pip
pip install --user rich
```

## Passo a passo

```bash
# 1. clone o repositório
git clone https://github.com/ReturnByte/USOL.git ~/scripts/USOL

# 2. deixe o script executável
chmod +x ~/scripts/USOL/usol.py

# 3. crie um atalho no PATH do seu usuário
ln -sf ~/scripts/USOL/usol.py ~/.local/bin/usol

# 4. teste
usol -h
```

> `~/.local/bin` precisa estar no seu `$PATH`. Na maioria das distros modernas isso já vem configurado por padrão (verifique com `echo $PATH`).

## Deixando o `usol` disponível também com `sudo`

Por padrão, o `sudo` **não** usa o seu `$PATH` normal — ele usa uma lista fixa de pastas (`secure_path`, definida em `/etc/sudoers`), que geralmente **não inclui** `~/.local/bin`. Por isso, comandos como `sudo usol update` podem falhar com `comando não encontrado`, mesmo que `usol` funcione sem `sudo`.

Para resolver, crie o atalho também em `/usr/bin` (que está dentro do `secure_path` padrão):

```bash
sudo ln -sf ~/scripts/USOL/usol.py /usr/bin/usol
```

Assim `usol` funciona tanto com quanto sem `sudo`. Veja mais detalhes em [Solução de Problemas](Solução-de-Problemas).

## Atualizando

Como é só um script Python, atualizar é simplesmente atualizar o repositório local:

```bash
cd ~/scripts/USOL
git pull
```

Os links simbólicos continuam apontando para o mesmo arquivo, então não é preciso refazer a instalação.