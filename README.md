# Unseal

Upload a bank statement PDF and see your spending, recurring charges and how many months your savings will last.

[Live site](https://wealth-folio-blush.vercel.app)

## What it does

- Opens password-protected statement PDFs. SBI statements are the tested format.
- Turns the statement into transactions you review before saving.
- Finds charges that repeat every month.
- Shows monthly burn, runway and spending by category.
- Stores money as whole paise, so totals do not drift.

## Where your data goes

1. The PDF and its password go to a server action (`src/app/actions/upload-statement.ts`). They are read in memory and not saved.
2. Emails, mobile numbers, IFSC codes and account numbers are replaced with placeholders (`src/lib/security/redactor.ts`).
3. The remaining text goes to a model on Groq, which returns the transactions. Names inside transaction descriptions are **not** removed.
4. The transactions you import are saved in Firestore. `firestore.rules` lets only their owner read them.

## Run it locally

Needs Node 20+ and pnpm.

```bash
pnpm install
pnpm dev
```

Put these in `.env.local`:

| Variable | Use |
|---|---|
| `NEXT_PUBLIC_FIREBASE_*` | Firebase web app config |
| `GROQ_API_KEY` | Statement parsing and smart search |
| `GROQ_MODEL` | Optional, defaults to `openai/gpt-oss-120b` |
| `GROQ_FAST_MODEL` | Optional, defaults to `openai/gpt-oss-20b` |

## Checks

```bash
pnpm test
pnpm lint
pnpm build
```

## Stack

Next.js 16, React 19, TypeScript, Firebase Auth and Firestore, Groq, Tailwind CSS, Recharts.
