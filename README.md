# test-html-repo

Repo minimale di test con una pagina HTML statica.

## Avvio locale

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Poi apri http://127.0.0.1:8080

## Esposizione con cloudflared

In un altro terminale:

```bash
cloudflared tunnel --url http://127.0.0.1:8080
```

cloudflared stampa un URL `https://<random>.trycloudflare.com` da condividere.

## Note

- Il bind su `127.0.0.1` evita di esporre il server sulla rete locale: l'unico accesso esterno è quello passante dal tunnel.
- Nessun dato sensibile: è solo una pagina di test.
