# PromptToInvoice

AI-powered invoice generator. Paste a few lines of text (client, items, prices) and Google Gemini turns it into a ready invoice you can edit, preview and manage.

## Features

- AI invoice generation from plain text (Google Gemini)
- Email and password login (JWT)
- Invoice management: create, view, edit, delete
- Business profile with logo, stamp and signature that appear on invoices
- USD and EUR support
- Dashboard with invoice totals
- Responsive layout, including a mobile menu

## Tech stack

**Frontend:** Next.js 16, React 19, Tailwind CSS
**Backend:** Node.js, Express, MongoDB (Mongoose), JWT, Multer (uploads)
**AI:** Google Gemini API

## Project structure

```
PromptToInvoice/
├── backend/
│   ├── config/         # MongoDB connection
│   ├── controllers/    # Route logic
│   ├── middleware/     # JWT auth check
│   ├── models/         # Mongoose schemas
│   ├── routes/         # API routes
│   └── server.js
├── frontend/
│   ├── app/            # Next.js pages
│   ├── components/     # UI components
│   └── context/        # Auth context
└── package.json        # Root scripts
```

## Getting started

Requirements: Node.js 20.9 or newer, a MongoDB database (for example a free MongoDB Atlas cluster) and a Google Gemini API key.

1. Install everything:

```bash
npm run install:all
```

2. Create `backend/.env` (use `backend/.env.example` as a template):

```env
JWT_SECRET=use_a_long_random_string_here
MONGODB_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_gemini_api_key
# Optional: comma separated list of Gemini models to try, in order
# GEMINI_MODELS=model-one,model-two
```

`JWT_SECRET` is required. The server refuses to start without it.

3. Run frontend and backend together:

```bash
npm run dev
```

- Frontend: http://localhost:5173
- Backend: http://localhost:4000

Then sign up and create your first invoice.

## API overview

All routes except `register` and `login` need an `Authorization: Bearer <token>` header.

| Method | Route | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Log in |
| GET | `/api/auth/me` | Current user |
| GET, POST | `/api/invoices` | List or create invoices |
| GET, PUT, DELETE | `/api/invoices/:id` | Read, update or delete an invoice |
| GET | `/api/businessProfile/me` | Get business profile |
| POST, PUT | `/api/businessProfile` | Create or update profile (logo, stamp, signature uploads) |
| POST | `/api/ai/generate` | Generate an invoice from text (login required) |

## Security notes

- Never commit `.env` files. They are already in `.gitignore`.
- Uploaded files are stored in `backend/uploads` on the local disk. For production hosting, use cloud storage such as Cloudinary, because most hosts delete local files on restart.
- The CORS origin and API URLs are set for local development and must be changed before deploying.

## Recent fixes

- AI generation now saves the invoice and shows errors instead of failing silently
- Mobile menu opens only from the menu button and closes with X or a tap outside
- Logo, stamp and signature uploads no longer fail with "Unexpected field"
- Prices with cents (for example 19.99) can be typed correctly
- The AI endpoint now requires login
- The server no longer starts with a built-in fallback JWT secret

## License

MIT