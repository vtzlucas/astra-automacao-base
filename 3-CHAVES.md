# 3. Chaves: nomes, lugar e uso (nenhum valor)

Conferido em 21/12/2026. **Aqui só há nomes.** O valor de cada chave nunca vai para o GitHub, para o chat nem para relatório.

## Onde as chaves ficam (3 lugares)
| Lugar | O que guarda | Quem alcança |
|---|---|---|
| **Chaveiro do Mac do Lucas** (serviço `astra-cofre`, conta = nome da chave) | As chaves que o Mac usa para operar | Só o Mac do Lucas. **Não existe cópia em outro lugar** |
| **Arquivos `.env` no servidor** | As chaves que os programas do servidor leem | Quem entra no servidor por SSH como `root` |
| **Credenciais dentro do n8n** (guardadas cifradas no banco do n8n) | As chaves que os fluxos usam | Quem abre o editor do n8n com o login do dono |

## Como usar uma chave sem vê-la
No Mac, a partir da pasta `Astra Base`:
```
node base/ferramentas/cofre.cjs <nome> --env <VARIAVEL> -- <comando>
```
O cofre entrega a chave só como variável de ambiente do comando, sem imprimir. Sem a chave, o comando para com `COFRE_FALTA <nome>`.

Listar os nomes (sem valor): `security dump-keychain | grep -B8 -A8 'astra-cofre' | grep '"acct"'`.

Gravar uma chave nova (pede o valor no terminal, não aparece na tela): `security add-generic-password -U -s astra-cofre -a <nome> -w`.

## Chaveiro do Mac: as 15 chaves de hoje
Coluna «certeza»: **uso conferido** = li o código ou o guia que usa; **pelo nome** = deduzido do nome e das credenciais do n8n.

| Nome no cofre | Para que serve | Variável usada | Certeza |
|---|---|---|---|
| `uazapi-assistente` | Token da instância `lia-lucas` da Uazapi (WhatsApp da Lya e da Bia) | `UAZAPI_TOKEN` | uso conferido |
| `elevenlabs` | Voz e agente da ligação da Lya | `XI_API_KEY` | uso conferido |
| `anthropic-api-key-bia` | Chave de API da Anthropic para o modelo Haiku 5.5 da Bia | – | pelo nome |
| `openai-api-key-bia` | Modelo reserva (gpt-4.1-mini) da Bia. Obrigatória ao publicar fluxos: sem ela a publicação tira o reserva do fluxo 06 | `OPENAI_RESERVA` | uso conferido |
| `google-sa-clinica` | Conta de serviço do Google das agendas da Bia (`odonto-agenda@clinicas-odontologicas-502517.iam.gserviceaccount.com`) | `GOOGLE_SA` | uso conferido |
| `n8n-clinica-api-key` | API do n8n da clínica (produção) | – | pelo nome |
| `n8n-clinica-dono` | Login do dono do n8n da clínica | – | pelo nome |
| `n8n-public-api-key` | API do n8n da pilha pIAzito/Odonto Demo. **Deu 401 no Mac em 08/12; não reconferida hoje** | – | pelo nome e `base/PENDENCIAS.md` |
| `n8n-util-webhook-token` | Token do webhook «Util» do n8n | – | pelo nome (existe a credencial «Util Webhook Token (Clinica-Demo)») |
| `hostinger-api-token` | API da Hostinger (painel da VPS) | – | pelo nome |
| `github-pat` | Token pessoal do GitHub (`vtzlucas`) | – | pelo nome |
| `zernio-api-key` | Postar no Instagram @vtz.lucas | – | uso conferido |
| `higgsfield-api-key` | Gerar imagem e vídeo (valor `id:segredo`) | – | uso conferido |
| `higgsfield-api-secret` | Guarda o mesmo valor da anterior | – | uso conferido |
| `ntfy-topic-sensei` | Tópico (secreto) do aviso no celular do Lucas | – | pelo nome |

**Não está no cofre do Mac:** a chave SSH do servidor é um arquivo (`~/.ssh/hostinger_vps`). Ela fica no Mac do Lucas; no servidor há 3 chaves autorizadas para `root` (comentários `piazito-vps` ×2 e `claude-mac-hostinger`). Para o João entrar, a chave pública dele precisa ser acrescentada (ato do Lucas).

## Servidor: nomes das variáveis (sem valores)
**`/opt/clinica/producao.env`** (Bia): `PG_USUARIO`, `PG_NUCLEO_USUARIO`, `PG_PORTA`, `BIND_IP`, `NUCLEO_PORTA`, `N8N_PORTA`, `ENDERECO_PUBLICO`, `PROXY_CONFIAVEL`, `FLUXO_URL`, `NUCLEO_URL_INTERNA`, `TURNO_TEMPO_LIMITE_S`, `JUNCAO_JANELA_MS`, `JUNCAO_TETO_MS`, `FLUXO_ACEITE_MS`, `LIMITE_IP_POR_MIN`, `SAIDA_IDADE_MAX_MIN`, `RESPOSTA_IDADE_MAX_MIN`, `ESPERA_ANTES_DO_ENVIO_MS`, `AVISO_URL`, `AVISO_OPERADOR`, `N8N_URL_EDITOR`.
As senhas do Postgres e o segredo do registro de tentativas são arquivos de segredo gerados por `node nucleo/operar/gerar-segredos.mjs` (pasta `.local/segredos/`) e montados pelo compose, fora do git; os tokens de canal de cada clínica entram como `CANAL_TOKEN_<SLUG>`. Onde exatamente ficam no servidor: `docs/operar/NUCLEO.md` da obra. O modelo do `producao.env` é `producao.env.exemplo`.

**`/home/claude/astra-assistente/.env`** (Lya): token da agenda do Google, `PONTE_SEGREDO` (assina o aviso local da ponte de ligação), token do Claude e a senha do backup restic. **Sem cópia no Mac**: se o servidor se perder, o Mac reconstrói código e persona, não esses segredos (`astra-assistente/ops/mac/LEIA.md`). Trocar uma chave ali: `ops/servidor/mesclar-env.py "<motivo>"` no servidor (guarda cópia em `/root/_arquivo`).

## Credenciais dentro do n8n da clínica (nomes)
| Credencial | Tipo |
|---|---|
| Anthropic · modelo (bancada) | anthropicApi |
| Astra · Google (agenda) | googleApi |
| Astra · OpenAI reserva | openAiApi |
| Astra · fluxo (entrada JWT) | jwtAuth |
| Astra · núcleo (ações) | httpHeaderAuth |
| Evolution Webhook Token (Paciente WhatsApp Demo) | httpHeaderAuth |
| Util Webhook Token (Clinica-Demo) | httpHeaderAuth |
| compartilhada / nexos.ai (Hostinger AI Router) | openAiApi |
| evolution / apikey GLOBAL — provisionamento de canal | httpHeaderAuth |
| n8n API — Auditor de Workflows | n8nApi |
| odonto / Google Calendar — Service Account (odonto-agenda) | googleApi |
| odonto-demo / Evolution — instância Demo-Odontologia | httpHeaderAuth |
| odonto-demo / Google Calendar — Clínicas Odontológicas | googleCalendarOAuth2Api |
| odonto-demo / Groq — STT (**sem chave: o próprio nome diz «COLAR A CHAVE»**) | httpHeaderAuth |
| odonto-demo / Redis — VPS DB 3 (buffer odonto) | redis |
| odonto-demo / WhatsApp Cloud API (Meta, permanente) | whatsAppApi |
| pIAzito / GitHub — Vault Lucas | githubApi |
| pIAzito / Google API Key (Places+PageSpeed) | httpQueryAuth |
| pIAzito / Google Gemini API | httpQueryAuth |
| pIAzito / Serper.dev API (X-API-KEY) | httpHeaderAuth |
| sem uso / Anthropic API (x-api-key) | httpHeaderAuth |

Várias dessas são herança da Odonto Demo e do pIAzito (mesmo banco do n8n). Antes de apagar qualquer uma, confira se algum fluxo ativo a usa.

## Se uma chave vazar
1. Troque na origem (painel do serviço) e grave a nova no cofre com o mesmo nome.
2. Se também está no servidor: `mesclar-env.py` (Lya) ou o `.env` de `/opt/clinica`; reinicie o serviço.
3. Se está no n8n: edite a credencial no editor.
4. Registre a data em `base/DECISOES.md`.
