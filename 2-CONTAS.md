# 2. Contas: de quem é cada uma

Conferido em 21/12/2026. «Titular» = quem paga e pode apagar a conta. **Indefinido** quer dizer que nenhum arquivo da Astra Base registra e ninguém confirmou: confirme com o Lucas e preencha aqui.
Nenhum e-mail de login nem senha fica neste arquivo: pergunte ao Lucas ou veja o gerenciador dele.

| Serviço | Para quê | Titular | Fonte da informação |
|---|---|---|---|
| **GitHub `vtzlucas`** | Todos os repositórios da Astra Base, Bia e Lya | Lucas (usuário antes chamado `piazitoautomation`, renomeado em 30/11; o app `gh` do Mac ainda mostra o nome antigo) | `memoria/astra/empresa/github-astra-base.md`; API do GitHub em 21/12 |
| **GitHub `jaokzz`** | Repositórios do João (`astra-app`, `astra-website`, `astra-processo-video`, `petview-saas`) | João. O Lucas é colaborador com permissão de escrita | API do GitHub em 21/12 |
| **Hostinger (VPS KVM 2)** | Servidor `srv1810465` onde tudo roda | **Lucas** («eu ja tenho uma conta paga na hostinger ativa», 03/12) | `base/DECISOES.md`, linha de 03/12 |
| **Hostinger (e-mail do domínio)** | E-mail @astralabs.agency | Indefinido (só se sabe que o e-mail fica na Hostinger, conferido pelo DNS em 06/12) | `memoria/astra/empresa/dominio-astralabs-agency.md` |
| **Uazapi** (`mpteam.uazapi.com`) | WhatsApp da Lya (instância `lia-lucas`) e WhatsApp da Bia | **Indefinido.** O Lucas tem o painel e o token da instância; quem assina a Uazapi não está registrado («Astra ou só do João: indefinido», 03/12) | `memoria/astra/ferramentas/whatsapp-api-indefinida.md` |
| **Chip da Lya** (final 0717) | Número de WhatsApp da Lya | Lucas | `memoria/astra/ferramentas/assistente-whatsapp-lya.md` |
| **Google Cloud, projeto `clinicas-odontologicas-502517`** | Conta de serviço `odonto-agenda@…` que lê e grava as agendas da Bia | **Indefinido** (de qual conta Google é o projeto) | nome vindo da própria chave, conferido 21/12 |
| **Google Agenda e app «Lya Agenda»** | Agenda do Lucas para a Lya; OAuth com domínio `astralabs.agency` | Lucas (agenda dele); titular do projeto do app: indefinido | `memoria` e `base/DECISOES.md` de 06/12 |
| **Anthropic (chave de API)** | Modelo Haiku 5.5 da Bia (cofre `anthropic-api-key-bia`) | **Indefinido** (de qual conta/organização sai a cobrança) | nome da chave; credencial do n8n «Anthropic · modelo (bancada)» |
| **OpenAI (chave de API)** | Modelo reserva gpt-4.1-mini da Bia (cofre `openai-api-key-bia`) | **Indefinido** | credencial do n8n «Astra · OpenAI reserva» |
| **Claude (assinatura)** | Claude Code do Lucas no Mac; a Lya usa um token do Claude guardado no `.env` do servidor | Lucas tem a assinatura; **de qual conta é o token da Lya: indefinido** | `astra-assistente/ops/mac/LEIA.md` |
| **ElevenLabs** | Voz e agente da ligação da Lya (cofre `elevenlabs`) | Indefinido | `astra-assistente/ops/FERRAMENTAS.md` |
| **Zernio** | Postar Reels e fotos no Instagram @vtz.lucas (cofre `zernio-api-key`) | Indefinido (o Instagram `vtz.lucas` é do Lucas) | memória `zernio-postagem-reels-teste` |
| **Higgsfield** | Gerar imagens e vídeos (cofre `higgsfield-api-key`) | Indefinido; o CLI usa uma conta `piazito.automation` sem crédito, a API tem saldo separado | memória `higgsfield-api-como-usar` |
| **Vercel** | Site astralabs.agency e sites de clientes | **Indefinido** (conta/equipe; o código do site é do João) | `dominio-astralabs-agency.md` |
| **Cloudflare** | DNS do domínio astralabs.agency | **Indefinido** | `dominio-astralabs-agency.md` |
| **Domínio `astralabs.agency`** | Site, e-mail e link de avaliação (`avaliacao.astralabs.agency`) | Indefinido (onde foi registrado) | `dominio-astralabs-agency.md` |
| **ntfy** | Aviso no celular do Lucas quando uma rotina termina ou falha | Lucas (tópico secreto no cofre `ntfy-topic-sensei`) | cofre |
| **Supabase** | Banco do Astra OS do João | João (conforme o README do `astra-app`) | `jaokzz/astra-app` |

## Quem decide o quê
- **Dinheiro, assinatura, número de WhatsApp, login, «sim» ao cliente:** só o Lucas.
- **Persona e fala da Lya:** decisão do Lucas.
- **Site e `astra-app`:** João mantém o código.
- Nada vai a cliente real sem o «sim» do Lucas depois de ver o preview (regra A26 de `ALINHAMENTO.md`).
