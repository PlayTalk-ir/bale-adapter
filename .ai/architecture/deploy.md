# Deploy

> Human-maintained. AI agents: read only.

## Automatic deploy

```bash
git push origin master
# → GitHub Actions: test, ssh VPS, git pull, systemctl restart bale-platform
```

Live deploy is systemd on the staging VPS; Docker is only a documented
alternative for other hosting, not the live path.

## Missing session on VPS

```bash
ssh -p 3939 root@5.42.223.209
cd /opt/bale-adapter
source venv/bin/activate
python scripts/login.py
systemctl restart bale-platform.service
```

## Copy session from local (same account)

```bash
scp -P 3939 .session/session.bale root@5.42.223.209:/opt/bale-adapter/.session/session.bale
ssh -p 3939 root@5.42.223.209 'chmod 600 /opt/bale-adapter/.session/session.bale && systemctl restart bale-platform'
```

## Env vars (production)

| Variable | Value |
|----------|-------|
| `BALE_SESSION_PATH` | `/opt/bale-adapter/.session/session.bale` |
| `BALE_KB_DIR` | `/opt/bale-adapter/kb` |
| `BALE_LOG_FILE` | `/opt/bale-adapter/logs/userbot.log` |
| `BALE_STORE_PATH` | `/opt/bale-adapter/data/support_inbox.sqlite` |
| `BALE_CONTACTS_PATH` | `/opt/bale-adapter/data/contacts.sqlite` |
| `BALE_API_ENABLED` | `true` |
| `PYTHONPATH` | `/opt/bale-adapter` |
| `BALE_OBSERVE_ONLY` | `true` |

Panel credentials (`BALE_PANEL_USER`, `BALE_PANEL_PASSWORD`, `BALE_PANEL_TOKEN`)
live in `.env.secrets`, generated on first deploy — never in `.env`.
