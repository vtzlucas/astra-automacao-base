# 5. Repositórios: onde está o código

Conferido em 21/12/2026 pela API do GitHub e pelos repositórios locais do Mac. Todos os repositórios do Lucas são **privados** (exceto `piazitoautomation`, público e antigo).

## O que o João consegue abrir hoje
- Repositórios do Lucas (`vtzlucas/*`): **nenhum**. Consultei os colaboradores de `astra-trabalho`, `astra-base`, `astralabs-empresa`, `lya-astra-privado` e `astra-assistente`: só o próprio Lucas (admin).
- Repositórios do João (`jaokzz/*`): o Lucas é colaborador com escrita em `astra-app`, `astra-website`, `astra-processo-video` e `petview-saas`.
- Por isso esta pasta tem **repositório próprio**, `vtzlucas/astra-automacao-base` (privado), com o João (`jaokzz`) convidado com escrita em 21/12/2026. Os outros repositórios `vtzlucas/*` continuam sem ele (`7-INDEFINIDO.md`, item 1).

## Repositórios do Lucas que importam para a automação
| Repositório | Ramo | Pasta no Mac | Para quê |
|---|---|---|---|
| `vtzlucas/astra-base` | `main` | `~/Desktop/My Projects/Astra Base` | Fábrica da Astra: regras, memória, skills, pacotes (site, vídeo, automação). **Esta pasta mora aqui** |
| `vtzlucas/astra-automacao-base` | `main` | clone sob demanda | **Cópia desta pasta para o João** (README + 8 guias). Mudou aqui? Repita na `astra-base` (`pacotes/automacao/automacao-base/`) |
| `vtzlucas/astra-trabalho` | `deposito` (docs e trabalho), `bia-sim` (código da Bia), `h2-f2b` (reprovado, só registro), `video-projetos` (padrão do GitHub) | `~/AstraTrabalho` (ramo `deposito`) e `~/.astra/worktrees/bia-sim` (ramo `bia-sim`) | Trabalho em andamento: Bia, posts diários, ensaios, vídeo, clientes. Texto no git; mídia em release |
| `vtzlucas/astra-assistente` | `main` | `~/Desktop/My Projects/astra-assistente` | A Lya: código, persona, ponte de ligação, scripts de operação |
| `vtzlucas/lya-astra-privado` | – | – | Foto da Lya de 08/12. Não é a fonte da verdade |
| `vtzlucas/assistente-ia-whatsapp` | – | – | Foto de 08/12 (fork do kit do João). Não é a fonte da verdade |
| `vtzlucas/astralabs-empresa` | – | – | Documentos de gestão da empresa (diagnóstico, posicionamento, números) |
| `vtzlucas/astralabs-avaliacoes` | – | – | Placas QR/NFC de avaliação Google (página, painel e Worker da Cloudflare) |
| `vtzlucas/sistema-astra`, `sistema-lcs-astra-labs`, `mastermind-mm`, `mm-historico`, `mm-arquivo-pesado` e outros `mm-*`, `danilo-*`, `memoria-*`, `arquivo-*` | – | – | **Arquivo** de sistemas antigos (MM, LCS, Danilo). Não valem como regra hoje |
| `vtzlucas/micheli-site-v8`, `micheli-schmitt-site` | – | – | Site da Micheli Schmitt Arquiteta |

## Repositórios do João
| Repositório | Para quê | Estado |
|---|---|---|
| `jaokzz/astra-app` | **Astra OS** (ex-Lytic System): CRM, agenda e atendente de IA no WhatsApp. Tem `INSTALACAO.md` (do zero ao atendente em ~1h30), `supabase/`, `agente-ia/`, `vercel.json` | Último commit em 05/11 |
| `jaokzz/astra-website` | Site da Astra Labs (Next.js, Vercel) | Atualizado em 20/12 |
| `jaokzz/astra-processo-video` | Processo de vídeo com Claude Code: skills, moldes, mockup 3D do celular | Atualizado em 14/12 |
| `jaokzz/petview-saas` | PetView (carteira de vacinação do pet) | Parado desde 02/09 |

## Dentro do `astra-trabalho` (ramo `deposito`)
`_faxina/` (rotina de limpeza do disco), `banner-astra-150x100/`, `bia-fotos-v24/`, `bia-fotos-v25/`, `clientes/`, `ensaios/`, `higgsfield/`, `odonto-raio-x/`, `piazito-banner-aviso/`, `piazito-recreacoes/`, `posts-diarios/`, `sistema-clinica/` (a Bia), `video/`, `zernio/`.

## Dentro de `sistema-clinica/` (a Bia)
| Pasta | O que tem |
|---|---|
| `README.md` | Tabela «quero… abra…» |
| `docs/` | `ESTADO.md` (como está hoje), `ESTRATEGIA.md`, `DECISOES.md` (regras vigentes), `CRITICAS.md`, `PENDENCIAS.md`, `operar/` (SERVIDOR, NUCLEO, TESTAR, PRODUCAO, LICENCA-N8N-PERGUNTA), `mapa/index.html` (o desenho) |
| `nucleo/` | Código do núcleo (Node/TypeScript, Postgres via kysely) e seus testes |
| `fluxos/` | Os 16 fluxos do n8n como arquivos, e `publicar.mjs` |
| `painel/` | Tela da equipe da clínica |
| `operar/` | Scripts de operação (`publicar-nucleo.sh`, `ligar-caddy.sh`, cartões, feriados) |
| `preparo/` | Dados de preparo (modelo `clinicas.json`) |
| `ensaio-real/`, `ensaio-voz/`, `analise/` | Ensaios, conferências e análises |
| `compose.yml`, `compose.vps.yml`, `compose.producao.yml`, `producao.env.exemplo` | Como subir (nunca com valores reais) |
| `licenca-n8n/` | Texto da pergunta sobre a licença do n8n |
| `_arquivo/` | Material morto: não leia sem motivo |

## Dentro da `Astra Base`
`CLAUDE.md` e `ALINHAMENTO.md` (acordos com o Lucas), `base/` (decisões, pendências, medição, ferramentas como `cofre.cjs`), `memoria/` (fatos com fonte e data), `pacotes/automacao/` (método, skills e kit de n8n), `pacotes/site/`, `pacotes/video/`, `clientes/`.

## Estado do envio ao GitHub (21/12/2026, depois do envio desta pasta)
Os 3 ramos que tinham commit só no Mac foram enviados e conferidos pela API do GitHub:
| Repositório | Ramo | Situação |
|---|---|---|
| `astra-base` | `main` | em dia (inclui esta pasta e a passagem da Bia v25) |
| `astra-trabalho` | `deposito` | em dia (acordo para atender várias clínicas) |
| `astra-trabalho` | `bia-sim` | em dia (`V24-NOITE: passos marcados e ronda das 11:20`) |
| `astra-assistente` | `main` | já estava em dia |

Sobra sem commit, de propósito, na cópia `bia-sim`: saída de ensaio (`ensaio-real/saida/massa/v24`, `v24b`, `v25a`); e, em `~/AstraTrabalho`, os logs da `_faxina`. Não são código.
