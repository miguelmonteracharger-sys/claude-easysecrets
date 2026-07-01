# Example session

A fresh Next.js project. `.env` already has `DATABASE_URL`. `.gitignore` already covers env files.

## User

> pastes: NEXT_PUBLIC_STRIPE_SECRET_KEY=&lt;REDACTED_STRIPE_LIVE_SECRET_KEY&gt; -- coloca isso no .env pra mim

## Claude (using easysecrets)

⚠️ A variável que você mandou é `NEXT_PUBLIC_STRIPE_SECRET_KEY`, mas o valor
`sk_live_...` é uma **secret key** da Stripe — acesso total à conta. Qualquer
prefixo `NEXT_PUBLIC_` no Next.js é injetado no JavaScript enviado ao
navegador, então qualquer visitante do site poderia lê-la pelo DevTools.

Posso salvar como `STRIPE_SECRET_KEY` (sem prefixo, só no servidor —
recomendado). Confirma?

## User

> sim, sem prefixo

## Claude

✅ `STRIPE_SECRET_KEY` salva em `.env` (sk_l...xxxx)
✅ `.env.example` atualizado
✅ `.gitignore` já cobre `.env`

---

Resulting `.env`:

```
DATABASE_URL=postgres://user:pass@localhost:5432/db

STRIPE_SECRET_KEY=&lt;REDACTED_STRIPE_LIVE_SECRET_KEY&gt;
```

Resulting `.env.example`:

```
DATABASE_URL=
STRIPE_SECRET_KEY=
```

No file was touched with a shell command — both writes went through the file
tool directly, and the value was never repeated in full after the user's own
message.
