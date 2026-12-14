# deploy — Sincroniza e deploya na VPS

Sincronize os arquivos modificados localmente para a VPS da Innersoft e reinicie os serviços necessários.

## Acesso à VPS

Configure `chama-ja-vps` no seu `~/.ssh/config` com o host, usuário e chave do ambiente autorizado. Confirme a chave do servidor por um canal confiável antes do primeiro acesso e mantenha a verificação do SSH ativada. Ajuste `~/chama-ja/` se o projeto estiver em outro diretório. Não grave senhas ou chaves no repositório.

## Passos

1. **Identifique** quais arquivos foram modificados (`git diff --stat` ou `git status`)
2. **Rsync** cada arquivo modificado:
   ```bash
   rsync -avz caminho/arquivo-local chama-ja-vps:~/chama-ja/caminho/arquivo-destino
   ```
3. **Se `backend/edge/app.py` foi alterado**, reinicie o backend:
   ```bash
   ssh -t chama-ja-vps 'sudo systemctl restart chama-ja.service && systemctl is-active chama-ja.service'
   ```
4. **Se arquivos nginx foram alterados** (`deploy/nginx/`), faça o deploy da config e recarregue:
   ```bash
   ssh -t chama-ja-vps 'sudo cp "$HOME/chama-ja/deploy/nginx/server.conf" /etc/nginx/sites-available/chama-ja && sudo nginx -t && sudo systemctl reload nginx'
   ```
5. **Verifique** os endpoints principais após o deploy.

## Mapeamento de paths

| Local | VPS |
|-------|-----|
| `backend/edge/app.py` | `~/chama-ja/backend/edge/app.py` |
| `frontend/tv/` | `~/chama-ja/frontend/tv/` |
| `frontend/operator/` | `~/chama-ja/frontend/operator/` |
| `frontend/admin-tenant/` | `~/chama-ja/frontend/admin-tenant/` |
| `frontend/totem/` | `~/chama-ja/frontend/totem/` |
| `frontend/dashboard/` | `~/chama-ja/frontend/dashboard/` |
| `frontend/site/` | `~/chama-ja/frontend/site/` |
| `deploy/nginx/server.conf` | `/etc/nginx/sites-available/chama-ja` (via cp) |
| `deploy/nginx/clients/` | `~/chama-ja/deploy/nginx/clients/` |
