# logs — Ver logs da VPS em tempo real

Exibe logs do backend, nginx ou serviço Kokoro TTS. Use o alias SSH configurado para o ambiente autorizado e mantenha a verificação da chave do servidor ativada.

## Backend (chama-ja.service)

```bash
ssh -t chama-ja-vps "sudo journalctl -u chama-ja.service -f --no-pager -n 50"
```

## Nginx (access + error)

```bash
ssh -t chama-ja-vps "sudo tail -f /var/log/nginx/access.log /var/log/nginx/error.log"
```

## Status geral dos serviços

```bash
ssh -t chama-ja-vps "sudo systemctl is-active chama-ja.service nginx && \
   sudo systemctl status chama-ja.service --no-pager -l"
```

## Kokoro TTS (VPS Hostinger)

```bash
ssh -t chama-ja-vps "docker logs kokoro-tts --tail 50 -f"
```
