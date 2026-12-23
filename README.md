# RAG Document Chat

Upload documents, ask questions about them, and get answers with citations. The app uses Supabase for its database and Edge Functions, and Gemini for embeddings and answers.

## Workflow

```mermaid
flowchart LR
  subgraph Ingestion[Document ingestion]
    A[Select a document] --> B[ingest function]
    B --> C[Split into chunks]
    C --> D[Gemini creates embeddings]
    D --> E[(Supabase: documents and document_chunks)]
  end

  subgraph Question[Question and answer]
    F[Ask a question] --> G[chat function]
    G --> H[Gemini embeds the question]
    H --> I[Postgres hybrid_search finds relevant chunks]
    E --> I
    I --> J[Gemini writes an answer from the chunks]
    J --> K[Answer with citations]
  end
```

## What's in here

| Path | What it is |
|---|---|
| `src/` | The React app. Everything it sends to the backend is in `src/api.ts`. |
| `supabase/schema.sql` | Tables, grants, `match_chunks` and `hybrid_search`. |
| `supabase/functions/` | The `embed`, `ingest` and `chat` Edge Functions. |
| `try.js` | Calls each Edge Function from Node, without the app. |
| `demo-docs/` | Sample company handbooks to upload. |

## Run it

1. **Create a [free Supabase project](https://supabase.link/8lqB5J2).**
2. **Database:** paste `supabase/schema.sql` into the SQL Editor and run it.
3. **Gemini key:** create a free key in [Google AI Studio](https://aistudio.google.com/apikey). In the dashboard, open **Edge Functions → Secrets** and add it as `GEMINI_API_KEY`.
4. **Functions:** for each of `embed`, `ingest` and `chat`, go to **Edge Functions → Deploy a new function → Via Editor**, use that name, paste the matching `supabase/functions/<name>/index.ts` and click **Deploy function**. Then, on the function's **Settings** tab, turn off **Verify JWT with legacy secret** and click **Save changes**.
5. **App:** copy `.env.example` to `.env.local` and fill in your project URL and publishable key (both under **Connect** in the dashboard). Then:

```bash
npm install
npm run dev
```

Open http://localhost:5173, upload the files in `demo-docs/northwind/`, and ask *"Can I book a business class flight?"* or *"What does ERR_4021 mean?"*.

To call a function without the app, use `try.js`:

```bash
node --env-file=.env.local try.js embed "budget airfare"
node --env-file=.env.local try.js chat "Can I book a business class flight?"
```

Prefer the command line? The same functions deploy with the [Supabase CLI](https://supabase.com/docs/guides/functions/quickstart): `supabase functions deploy <name> --no-verify-jwt`.
