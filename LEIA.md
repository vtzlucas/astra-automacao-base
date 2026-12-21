# Automação base: onde está cada coisa

Pasta de entrada para quem vai mexer nas automações da Astra Labs (Bia, Lya, posts diários, n8n, servidor). Escrita em 21/12/2026 a pedido do Lucas, para o João (ou qualquer pessoa) abrir e saber onde mexer, como mexer e de quem é cada conta.

## Regra de ouro
- **Nenhuma senha, chave ou token entra neste repositório.** Aqui só entra o NOME de cada chave, onde ela fica guardada e de quem é a conta.
- Chave nova: grave no cofre (ver `3-CHAVES.md`), nunca no chat, nunca em arquivo versionado.
- Mudou algo (servidor, conta, chave, repositório)? Edite o arquivo certo desta pasta no mesmo dia. Cada arquivo tem a data da última conferência no topo.

## Por onde começar
| Quero… | Abra |
|---|---|
| saber quais sistemas existem e o que cada um faz | `1-MAPA.md` |
| saber de quem é cada conta (Lucas, João ou indefinido) | `2-CONTAS.md` |
| saber qual chave existe, onde fica e como usar | `3-CHAVES.md` |
| saber o que roda no servidor, em que endereço e em que pasta | `4-HOSPEDAGEM.md` |
| achar o código: repositório, ramo e pasta no Mac | `5-REPOSITORIOS.md` |
| fazer uma tarefa (publicar, voltar atrás, olhar conversa, ligar a Lya…) | `6-COMO-MEXER.md` |
| ver o que ainda não se sabe e os riscos abertos | `7-INDEFINIDO.md` |

## Em 5 linhas
1. Tudo que roda de verdade está em **um servidor** (VPS Hostinger, conta do Lucas), em contêineres Docker, atrás de um proxy (Caddy).
2. O código mora no GitHub do Lucas (`vtzlucas`), que **ainda não dá acesso ao João** (ver `7-INDEFINIDO.md`, item 1).
3. As chaves moram no **Chaveiro do Mac do Lucas** (serviço `astra-cofre`) e, em parte, nos arquivos `.env` do servidor.
4. A Bia (atendente de clínica) está na versão v24 no ar, só para números de teste; não atende paciente de verdade.
5. A Lya (assistente de WhatsApp do Lucas) roda no mesmo servidor e é operada pelo Mac com `ops/mac/lya.sh`.

## O que NÃO está aqui (de propósito)
- O código e o histórico detalhado da Bia: ficam em `~/AstraTrabalho/sistema-clinica` (repositório `vtzlucas/astra-trabalho`, ramo `deposito`). Esta pasta só aponta para lá.
- O código da Lya: repositório `vtzlucas/astra-assistente`.
- Qualquer dado de paciente ou de cliente final.

## Como esta pasta foi feita
Levantada em 21/12/2026 por leitura: servidor (só leitura, por SSH), API do GitHub, nomes do Chaveiro, documentos das obras e as decisões da Astra Base (`base/DECISOES.md`). O que não foi possível confirmar está marcado «indefinido» e listado em `7-INDEFINIDO.md`. Nada foi mudado no servidor.
