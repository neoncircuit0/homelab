## Security Notes

The following files must never be committed to version control:
- `auth.ini` - VPN WebUI credentials
- `.env` - Environment variables with secrets
- `*.key`, `*.pem` - Private keys
- `wireguard_key.txt` - WireGuard private keys

## Vaultwarden Security Notes

- Generate `ADMIN_TOKEN` with: `openssl rand -base64 48`
- Set `SIGNUPS_ALLOWED=false` in production unless you're running a public instance
- The admin panel is at `/admin` - protect it with a strong token
- Enable 2FA on all vaultwarden accounts
EOF
