# recon-tool

> Ferramenta de reconhecimento em Python, construída do zero como projeto de estudo de segurança ofensiva (red team).

**Status:** 🚧 Em desenvolvimento — projeto de aprendizado, evolui por versões (v0.1 → v1.0).

---

## ⚠️ Aviso legal e uso ético

Esta ferramenta foi feita para **fins educacionais** e para uso em ambientes **próprios ou autorizados**.

- Use **somente** em sistemas que você possui ou para os quais tem **autorização explícita, por escrito**.
- Escanear, enumerar ou testar sistemas de terceiros **sem permissão é ilegal**. No Brasil, pode se enquadrar na Lei 12.737/2012 (invasão de dispositivo informático).
- Ambientes seguros para praticar: sua própria máquina virtual, laboratórios propositalmente vulneráveis (DVWA, OWASP Juice Shop) e plataformas como TryHackMe e HackTheBox.

O autor não se responsabiliza por qualquer uso indevido desta ferramenta.

---

## Sobre o projeto

Reconhecimento ("recon") é a primeira fase de um teste de intrusão: antes de qualquer coisa, você mapeia o alvo — portas abertas, serviços e versões em execução, diretórios e subdomínios expostos.

Ferramentas consagradas (nmap, gobuster, etc.) já fazem isso. A proposta aqui é **construir a minha própria**, do zero, para entender o que acontece por baixo dessas ferramentas, em vez de só usá-las como caixa-preta.

É um projeto de estudo que cresce em paralelo com um plano de aprendizado de red team: cada versão adiciona um módulo ligado ao tema que estou estudando no momento.

## Objetivos de aprendizado

- Entender o funcionamento de sockets, portas e protocolos na prática.
- Escrever código Python organizado, reutilizável e com interface de linha de comando.
- Comparar os resultados da ferramenta própria com os de ferramentas de referência (ex.: `nmap -sV`).
- Documentar a evolução do projeto de forma profissional.

## Funcionalidades

Legenda: `[x]` pronto · `[ ]` planejado

- [ ] **v0.1** — Scanner de portas TCP (lista de portas fixa)
- [ ] **v0.2** — Banner grabbing: identifica serviço e versão em cada porta aberta
- [ ] **v0.3** — Interface de linha de comando (`argparse`) + varredura multithread
- [ ] **v0.4** — Identificação de hashes por formato e teste contra wordlist
- [ ] **v0.5** — Módulo web: brute-force de diretórios + checagem de cabeçalhos de segurança HTTP
- [ ] **v0.6** — Enumeração de subdomínios via DNS (wordlist)
- [ ] **v0.7** — Modo completo (portas → serviços → web) com relatório em Markdown
- [ ] **v1.0** — Documentação, exemplos, testes no homelab e publicação

## Requisitos

- Python 3.10 ou superior
- Dependências listadas em `requirements.txt`

## Instalação

```bash
git clone https://github.com/<seu-usuario>/recon-tool.git
cd recon-tool
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Uso

> A interface abaixo reflete o **design planejado**. Os módulos vão sendo habilitados conforme as versões avançam.

```bash
# Escanear um intervalo de portas em um alvo autorizado
python recon.py --target 192.168.56.10 --ports 1-1024 --timeout 1
```

| Opção | Descrição |
|---|---|
| `--target` | IP ou domínio do alvo (apenas autorizado) |
| `--ports` | Intervalo de portas, ex.: `1-1024` |
| `--timeout` | Tempo limite por conexão, em segundos |

## Estrutura do repositório

```
recon-tool/
├── recon.py            # ponto de entrada (CLI)
├── modules/            # um módulo por funcionalidade
│   ├── portscan.py
│   ├── banner.py
│   └── ...
├── wordlists/          # listas usadas nos módulos de brute-force
├── setup.sh            # script de preparação do ambiente
├── requirements.txt
└── README.md
```

## Roadmap

| Versão | Entrega |
|---|---|
| v0.1 | Scanner de portas TCP básico |
| v0.2 | Banner grabbing (serviço/versão) |
| v0.3 | CLI com `argparse` + threads |
| v0.4 | Identificação e teste de hashes |
| v0.5 | Módulo web (diretórios + cabeçalhos HTTP) |
| v0.6 | Enumeração de subdomínios |
| v0.7 | Modo completo + relatório em Markdown |
| v1.0 | Documentação, exemplos e publicação |

## Diário de aprendizado

Anotações curtas do que aprendi em cada etapa (preencher conforme o projeto evolui).

- _v0.1 — ..._

## Licença

Distribuído sob a licença MIT. Veja o arquivo [`LICENSE`](LICENSE) para mais detalhes.
