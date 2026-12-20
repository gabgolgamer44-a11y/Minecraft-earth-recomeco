# Minecraft Earth Recomeço

**Revival comunitário do Minecraft Earth, pela Sezus Studio.**

O Minecraft Earth foi lançado em 2019 e teve os servidores desligados em 30 de junho de 2021. O **Minecraft Earth Recomeço** traz o jogo de volta a partir do último cliente oficial (0.33.0), com um servidor próprio que faz o papel dos servidores da Microsoft — login, Xbox Live, PlayFab e Genoa — para o jogo voltar a funcionar como se os servidores oficiais ainda estivessem no ar.

> Projeto feito por fãs, sem afiliação com a Mojang, a Microsoft ou o Xbox. Minecraft e Minecraft Earth são marcas da Mojang/Microsoft. Nenhum arquivo do jogo é distribuído aqui: o APK é montado a partir do cliente 0.33.0 que o jogador já tem.

## O que já existe

### Update 1 — Login Sezus Studio

O login falso do Xbox Live foi substituído pelo login da **Sezus Studio**, criado do zero:

- Conta com **nome de usuário + senha** — sem e-mail, sem dependência do Xbox
- Senhas guardadas só como hash PBKDF2, nunca em texto claro
- Sessão de 7 dias, gamertag = nome de usuário Sezus
- Servidor em Python puro, para rodar no celular com Termux: `sezus_server.py`
- Endpoints: `POST /sezus/register`, `POST /sezus/login`, `GET /sezus/profile`, `POST /sezus/logout`
- APK reconstruído: `MinecraftEarthRecomeco_localhost.apk` (nome do app “Minecraft Earth Recomeço”, telas de login Sezus Studio, servidor em `127.0.0.1:8085` / `127.0.0.1:8888`)

Limite honesto: o protocolo do Xbox não dá para remover do cliente (está no SDK da Microsoft e no `libgenoa.so`, sem código-fonte). A identidade foi trocada por baixo dele: o cliente continua falando “Xbox” por dentro, mas é a Sezus Studio que autentica. O login pela WebView no celular ainda não foi testado, e o conteúdo Genoa (mapa, Adventures, desafios) ainda está vazio.

### Temporada 18 — Renascimento do Recomeço

O jogo oficial parou na Temporada 17. A Temporada 18 é a primeira do Recomeço:

- Tema provisório: **Renascimento do Recomeço**
- 14 dias, 28 desafios (14 diários, 8 sazonais, 6 de tappables)
- Recompensas em rubis e XP, usando só mobs e itens que já existem no cliente 0.33.0

### Modo offline (estado atual)

Por enquanto, o jogo **não conecta no servidor**, para não mostrar o erro “não foi possível conectar com os servidores da Microsoft”.

- APK: `MinecraftEarthRecomeco_offline.apk` — instala por cima do APK da Update 1, sem desinstalar
- As checagens de rede dentro do APK sempre dizem que não há internet, então o jogo segue o caminho offline em vez de tentar o login
- Não precisa rodar nenhum servidor
- A mensagem de erro de servidor virou **“Modo offline”** (em inglês e pt-BR)

O modo offline é uma pausa, não o jogo completo: mapa, tappables, Adventures, desafios, inventário e loja não funcionam sem servidor.

Para voltar a ficar online: instale o APK da Update 1 por cima do offline e rode `python3 sezus_server.py` no Termux.

## Como usar

### Servidor no celular (Termux)

1. Instale o Termux pela F-Droid (não pela Play Store)
2. Rode o servidor:
   ```bash
   python3 sezus_server.py
   ```
3. Mantenha o Termux acordado com `termux-wake-lock` e fora da otimização de bateria
4. Instale o APK da Update 1 e entre com a sua conta Sezus Studio

### Criar uma conta Sezus Studio

```bash
curl -X POST http://127.0.0.1:8085/sezus/register \
  -H "Content-Type: application/json" \
  -d '{"username": "seu-nome", "password": "sua-senha"}'
```

Sem e-mail, não há recuperação de senha: se esquecer, crie outra conta (ou peça um reset ao administrador do servidor).

## Arquivos do projeto (a subir)

Os arquivos abaixo já existem e vão ser subidos para o repo em seguida:

```
servidor/
├── sezus_server.py        # Servidor Sezus Studio (login + PlayFab + Xbox + Genoa)
├── sezus_login.py         # Contas, hash de senha e sessões
└── test_sezus.py          # 24 testes do servidor
temporada-18/
├── temporada18.py         # Desafios da Temporada 18
└── sezus_server_temporada18.py
docs/
├── ATUALIZACAO_1.md       # Detalhes da Update 1
├── TEMPORADA_18.md        # Detalhes da Temporada 18
└── MODO_OFFLINE.md        # Detalhes do modo offline
```

Os APKs (64 MB cada) não vão para o repositório: serão publicados em **GitHub Releases**.

## Status

- [x] Cliente 0.33.0 apontado para o celular (`127.0.0.1`)
- [x] Login Sezus Studio (Update 1)
- [x] Temporada 18 (tema provisório)
- [x] Modo offline
- [ ] Login testado na WebView do celular
- [ ] Conteúdo Genoa de verdade (mapa, Adventures, desafios, inventário)
- [ ] Fonte do servidor original portada para o celular

## Sezus Studio

Projeto da **Sezus Studio**, feito por Gabriel.
