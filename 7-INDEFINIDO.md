# 7. Indefinido e riscos abertos

Conferido em 21/12/2026. Itens de decisão do Lucas ficam fora do que foi construído até ele responder (regra de `CLAUDE.md`: «indefinido» não entra na primeira versão).

## Para o Lucas decidir
1. **O João não consegue puxar nada.** Os repositórios `vtzlucas/*` não têm o João como colaborador. Opções: (a) convidar `jaokzz` como colaborador, só leitura, em `astra-base` e `astra-trabalho`; (b) copiar esta pasta para um repositório que ele já alcança (por exemplo `jaokzz/astra-processo-video`). Recomendação: (a), porque a pasta aponta para o código real. Cuidado: `astra-base` guarda memória e pastas de clientes; deixe o Lucas escolher o que o João enxerga. É ato do Lucas (muda quem acessa os repositórios).
2. **Acesso do João ao servidor.** Há 3 chaves SSH autorizadas para `root` (`piazito-vps` ×2, `claude-mac-hostinger`); não se sabe se uma é do João. Para ele entrar, o Lucas acrescenta a chave pública dele ou cria um usuário próprio.
3. **Titulares que ninguém registrou** (preencher em `2-CONTAS.md`): Uazapi, projeto Google da conta de serviço, Anthropic (chave da Bia), OpenAI, ElevenLabs, Zernio, Higgsfield, Vercel, Cloudflare, registro do domínio, e-mail da Hostinger, conta do token do Claude da Lya.
4. **De onde vem a cobrança do modelo da Bia** (Anthropic e OpenAI): não está registrado em arquivo.
5. **Endereço da Bia.** Hoje é `sslip.io` (IP no nome). Passar para um subdomínio de `astralabs.agency` depende de decisão do Lucas e de acesso ao DNS (Cloudflare).
6. **Licença do n8n** para a Bia atender cliente: a pergunta está escrita em `sistema-clinica/docs/operar/LICENCA-N8N-PERGUNTA.md`; precisa incluir a ligação com sistemas dos clientes antes de enviar. Envio só com o «sim» do Lucas.
7. **Várias clínicas na mesma base** (acordo de 20/12): só o acordo está escrito, nada construído; a ordem das tarefas depende dele (`docs/DECISOES.md`, seção «Várias clínicas»).
8. **Publicar a v25** na clínica de teste (5 fotos novas, 2 consertos) e **testar a v24 no WhatsApp** (`!bia`, depois `!novo`). Ninguém conversou com a v24 ainda.

## Riscos
| Risco | Impacto | O que fazer | Quem |
|---|---|---|---|
| **SSH aceita senha e root** (`passwordauthentication yes`, `permitrootlogin yes`; conferido por `sshd -T` em 21/12). O arquivo `60-cloudimg-settings.conf` pede `no`, mas o `50-cloud-init.conf` (que o sshd lê primeiro) pede `yes` e vence. Porta 22 aberta ao mundo | Quem acertar a senha de `root` entra no servidor inteiro (Bia, Lya, posts). Não encontrei bloqueio automático de tentativas (`fail2ban`) | Desligar senha (`PasswordAuthentication no` no `50-cloud-init.conf`), conferir com `sshd -T`, testar entrada pela chave **antes** de fechar a sessão. Não mudei: é configuração de segurança do servidor | Lucas (ordem) / Sensei |
| **Chaves só no Mac** (cofre do Chaveiro e chave SSH) | Perdeu o Mac, perdeu o acesso ao servidor e às chaves da Lya | Guardar cópia cifrada das chaves e da chave SSH fora do Mac; registrar onde | Lucas |
| **`.env` da Lya e senha do backup restic só no servidor** | Se o servidor se perder, o backup da Lya não abre | Cópia fora do servidor | Lucas |
| **Sem backup diário do banco da Bia** (só antes de trocar de versão) | Perda de até dias de conversa de teste; hoje só há teste | Rotina diária de `pg_dump` quando entrar paciente real | Sensei |
| **Uazapi não é API oficial da Meta** | A instância pode cair (já aconteceu em 05/12: «401: logged out from another device») | Decidir pela API oficial antes de clínica real (pergunta Q2 de `docs/operar/PRODUCAO.md`) | Lucas |
| **O Caddy é do pIAzito e serve tudo** | Reinício ou erro nele derruba os endereços da Bia e da Lya | Documentar e, se for o caso, separar | Sensei |
| **`n8n-public-api-key` deu 401 no Mac em 08/12** | Quem usar esta chave contra o n8n do pIAzito não entra | Regravar a chave no cofre do Mac (`base/PENDENCIAS.md`) | Lucas, com o Sensei |
| **Prompt da Odonto Demo manda negar ser IA** (export de 23/10) | Fere a política de uso da Anthropic | Conferir se o fluxo segue ativo e corrigir (`base/PENDENCIAS.md`) | Sensei |
| **Credencial do n8n «odonto-demo / Groq — STT» sem chave** | Fluxo que a use falha em áudio | Colar a chave ou apagar a credencial, depois de conferir se algum fluxo ativo a usa | Sensei |
| **Teste que apaga a agenda do Google do servidor** (`fluxos/teste/f4-google.test.mjs`) | Apaga consultas reais da agenda | Não rodar; só com agendas próprias de teste | Todos |
| **A Bia ainda não pode atender cliente de verdade** (`docs/operar/PRODUCAO.md`: 13 de 64 itens prontos, todos provados só em bancada) | Pôr paciente real antes da hora | Seguir a estratégia por fases (`docs/ESTRATEGIA.md`); dentista validar o texto de urgência | Lucas e Sensei |
| **Mais dados no `.env` do servidor da Lya do que no Mac** | Quem opera pelo Mac não vê tudo | Ler `ops/mac/LEIA.md` (seção «Limites») | Todos |

## Conferências que não consegui fazer
- Não abri Vercel, Cloudflare, Uazapi, Google Cloud nem Hostinger por painel: o titular de cada um depende do Lucas dizer.
- Não testei as chaves do cofre contra os serviços (só li os nomes), então **«existe» não significa «válida»**; a única que se sabe inválida é a `n8n-public-api-key` (08/12).
- Os nomes de domínio do n8n, da Evolution e do painel do pIAzito vêm de variáveis do Caddy e não foram lidos.
- O conteúdo de `/opt/backups`, `/opt/opensquad-1`, `/opt/lya-ponte-spike` e `/opt/clinica-preparo-v20` não foi aberto.
