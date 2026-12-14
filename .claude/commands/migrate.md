# migrate — Roda migrations e/ou seed na VPS

Execute migrations e seed no banco de dados da VPS.

## Pré-requisito

Use o alias SSH do ambiente autorizado e mantenha a verificação da chave do servidor. Os comandos leem o token na VPS sem exibi-lo. Rode seed e reset somente em ambiente descartável, nunca em produção.

## Rodar migrations (sem reset)

```bash
ssh chama-ja-vps \
  "TOKEN=\$(grep '^EDGE_DEVICE_TOKEN=' \$HOME/chama-ja/.env | cut -d= -f2-) && \
   curl -s -X POST 'http://localhost:7071/admin/migrate?reset=0' \
     -H \"Authorization: Bearer \$TOKEN\" | python3 -m json.tool"
```

## Rodar seed

```bash
ssh chama-ja-vps \
  "TOKEN=\$(grep '^EDGE_DEVICE_TOKEN=' \$HOME/chama-ja/.env | cut -d= -f2-) && \
   curl -s -X POST 'http://localhost:7071/admin/seed' \
     -H \"Authorization: Bearer \$TOKEN\" | python3 -m json.tool"
```

## Reset completo (CUIDADO: apaga todos os dados)

```bash
ssh chama-ja-vps \
  "TOKEN=\$(grep '^EDGE_DEVICE_TOKEN=' \$HOME/chama-ja/.env | cut -d= -f2-) && \
   curl -s -X POST 'http://localhost:7071/admin/migrate?reset=1' \
     -H \"Authorization: Bearer \$TOKEN\" | python3 -m json.tool"
```

## Banco de dados

- DB: `chamador` (MariaDB local na VPS)
- Credenciais: configure no ambiente da VPS; não registre valores no repositório.
- Migrations em: `backend/edge/migrations/001–017+`
