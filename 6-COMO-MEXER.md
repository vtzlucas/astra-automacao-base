# 6. Como mexer: receitas

Conferido em 21/12/2026. Os comandos vêm dos guias das obras (`docs/operar/SERVIDOR.md`, `ops/mac/LEIA.md`, `pacotes/automacao/LEIA.md`); se algo divergir, **vale o guia da obra**. Nenhum comando daqui imprime chave.

**Antes de qualquer coisa que muda o servidor:** só com ordem do Lucas. Nada vai a cliente real sem o «sim» dele depois do preview.

## A. Entrar no servidor e ver se está bem
```
ssh -i ~/.ssh/hostinger_vps root@179.197.225.64
docker ps --format '{{.Names}} | {{.Status}}'
curl -s 127.0.0.1:8710/saude        # núcleo da Bia: deve devolver {"ok":true,…}
```
Contêineres da Bia: `clinica-nucleo-1`, `clinica-n8n-1`, `clinica-postgres-1`. Os outros (`astra-posts-*`, `piazito-*`, Evolution, Lya) são de outros projetos: não mexa neles a partir da Bia.

## B. Bia: publicar uma versão nova do núcleo
Na obra (`~/.astra/worktrees/bia-sim/sistema-clinica`):
1. Marque o commit: `git tag -a bia-v<N>`.
2. `bash operar/publicar-nucleo.sh preparar v<N>`: manda o código da marca e constrói; **não troca nada no ar**.
3. `bash operar/publicar-nucleo.sh trocar v<N>`: espera 5 min sem conversa, copia o banco em `/opt/clinica-backups/antes-v<N>-…`, troca, confere saúde e contagens. Se falhar, volta sozinho.
4. Mudou o esquema do banco? A subida só migra o molde. Rode também `docker compose ... exec -T nucleo node src/operar/mudar-esquema.ts`.

## C. Bia: publicar os fluxos do n8n
```
node "<Astra Base>/base/ferramentas/cofre.cjs" google-sa-clinica --env GOOGLE_SA -- \
 node "<Astra Base>/base/ferramentas/cofre.cjs" openai-api-key-bia --env OPENAI_RESERVA -- \
 node fluxos/publicar.mjs --alvo producao
```
As duas chaves são obrigatórias. Fecha com 16 fluxos, 13 ativos (17, 19 e 20 desligados) e 0 diferença com o git. **Não salve pelo editor do n8n:** cria rascunho e trava a próxima publicação.

## D. Bia: voltar atrás
- v24 → v23: `bash operar/publicar-nucleo.sh voltar v23` **e** o fluxo 06 da marca `bia-v23` (o campo `passo_do_turno` só existe na v24). A volta do 06 não foi ensaiada.
- v23 → v22, v22 → v21: só o programa mudou; `docker tag clinica-nucleo:v22 clinica-nucleo:latest` e `docker compose … up -d --no-deps nucleo`.
- Mais antigo: ver «Voltar atrás» em `docs/operar/SERVIDOR.md` (o banco precisa de `pg_restore` das cópias em `/opt/clinica-backups`).
- Última cópia completa: `/opt/clinica-backups/antes-noite-20261217-0538/`.

## E. Bia: olhar uma conversa (só leitura)
```
docker exec -i clinica-postgres-1 sh -c "psql -U \$POSTGRES_USER -d clinica_aurora"
```
`mensagem` guarda o que o paciente escreveu, `saida` o que a Bia mandou, `turno_evento` o bastidor. O n8n guarda só 48 h de execuções.

## F. Bia: criar clínica, convidar usuário, feriado, cartões
- Criar clínica: escrever os dados num JSON (modelo `preparo/clinicas.json`) e `docker compose exec nucleo node src/operar/criar-clinica.ts --dados /dados/clinicas.json --slug <slug>`. Clínica nova também precisa das linhas `CANAL_URL_<SLUG>` e `CANAL_TOKEN_<SLUG>` no `compose.yml` e no `.env`.
- Convidar usuário do painel: `docker compose exec nucleo node src/operar/convidar-usuario.ts --clinica <slug> --email <e-mail> --papel recepcao`. O comando mostra 1 vez um código de uso único (vale 48 h); a Astra nunca conhece a senha.
- Feriado: `… exec -T nucleo node src/operar/feriados.ts --slug <clínica> --abrir 2026-12-25` ou `--fechar 2026-12-24 --motivo "Véspera de Natal"`.
- Cartões do WhatsApp (localização, lembretes, logo): `… node src/operar/cartoes.ts --slug <clínica> < operar/cartoes-<clínica>.json`; `--desligar` volta a mandar só texto.

## G. Bia: rodar os testes
Na pasta `nucleo/`: `npx tsc --noEmit -p .` e `npm run teste:rapido` (~2 min, **exige o Docker aberto**). Guia completo: `docs/operar/TESTAR.md`.
**NUNCA rode `fluxos/teste/f4-google.test.mjs`:** ele apaga todos os eventos das agendas do Google que o servidor usa (aconteceu em 16/12).

## H. Lya: operar pelo Mac
Na raiz de `astra-assistente`: `bash ops/mac/lya.sh <comando>`.
| Comando | Faz |
|---|---|
| `status` | serviços e versão (servidor e Mac) |
| `ver` | opções ligadas, sem segredo |
| `logs [n]` | últimas linhas do serviço |
| `ligar` / `desligar` | a Lya inteira |
| `ligacao ligar` / `ligacao desligar` | só a ligação por voz |
| `reiniciar` | reinicia a Lya |
| `opcao NOME VALOR` | `LYA_LIGAR_TERCEIROS off\|teste\|on`, `LYA_SDR off\|on`, `LYA_DESVIO_BIA off\|dono\|números`, `ELEVEN_TETO_DIA n` |
| `trazer` | puxa do servidor o que mudou |
| `publicar` | leva os commits para o servidor; ele testa e volta sozinho se falhar |

`LYA_SIMULAR=1` antes do comando mostra o que faria, sem fazer. Mudar o jeito de falar: `trazer`, editar `persona/<tópico>.md` (**decisão do Lucas**), `bun test`, commit, `publicar`.
No Mac, 5 testes de `test/atualizar-ponte.test.ts` falham (o script usa comandos do Linux); é conhecido.

## I. Lya: mandar mensagem pelo WhatsApp dela
`node base/ferramentas/cofre.cjs uazapi-assistente --env UAZAPI_TOKEN -- <comando>`; servidor `https://mpteam.uazapi.com`, instância `lia-lucas`; grupo «Astra Labs» tem a Lya como admin. Confirme a entrega por `status: Delivered/Read`, não por `Sent`. Mensagem com texto escrito pelo Sensei precisa do OK do Lucas.

## J. Ligar o n8n de teste no Mac (para construir fluxo)
```
node pacotes/automacao/kit/n8n-local.mjs subir --dono <nome>
node pacotes/automacao/kit/n8n-local.mjs descer --dono <nome>
```
Porta 5690, só `127.0.0.1`. Saída `"mantido":true` ao descer = outro usuário ainda usa: não force. O `publicar.mjs` do kit **recusa** alvo que não seja o n8n de teste. Aceite do pacote: `node --test --test-concurrency=1 "pacotes/automacao/testes/*.test.mjs"`.

## K. Subir a Bia do zero (outro servidor)
Resumo de `docs/operar/NUCLEO.md`: requisitos Docker Compose e Node 26; `cp .env.example .env` e trocar `PG_SENHA` e `PG_NUCLEO_SENHA` (duas senhas diferentes); `node nucleo/operar/gerar-segredos.mjs`; `npm ci` e `npm run build -w painel`; `docker compose up -d --build`; conferir `curl -s 127.0.0.1:8710/saude`. Depois, criar a clínica (receita F).

## L. Postar no Instagram @vtz.lucas
`pacotes/video/publicar/zernio/trial-reel.cjs` (`contas`, `postar --video --legenda [--agendar ISO | --agora]`; sem flag, vira rascunho). Reel de teste pode sair sozinho; **post normal só com o «sim» do Lucas** pela Lya (regra A45).

## Regra do GitHub para quem mexer
1. Antes de editar: `git pull` no ramo certo (tabela de `5-REPOSITORIOS.md`).
2. Nada de chave, `.env` ou dado de paciente no commit. Em dúvida: `git diff --staged | grep -iE 'sk-|ghp_|BEGIN .*PRIVATE'` deve voltar vazio.
3. Código da Bia vai no ramo `bia-sim`; documento, no `deposito`.
4. Mudou algo no servidor? Anote o dia e o motivo em `docs/ESTADO.md` (Bia) ou `base/DECISOES.md`.
