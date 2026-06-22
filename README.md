# Next.js 14 E-Commerce Platform

A full-stack e-commerce application with a customer-facing storefront and an admin dashboard. Built with the Next.js App Router, it covers product catalog browsing, cart and checkout, Stripe payments, and store management for categories, products, orders, and inventory attributes.

## Features

### Storefront

- Featured product collection on the home page
- Category-based product browsing with billboard hero sections
- Filter products by color and size within each category
- Product detail pages with image galleries
- Shopping cart persisted in the browser (`localStorage`)
- User authentication via Kinde (required at checkout)
- Stripe Checkout with shipping address collection (US and Indonesia)

### Admin Dashboard

- Protected admin area (email-based access control)
- Overview metrics: total revenue, sales count, and active listings
- Product management with search, pagination, featured/archived flags, and multi-image uploads
- CRUD for categories, colors, and sizes
- Order management with paid/unpaid filtering and pagination

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | [Next.js 14](https://nextjs.org/) (App Router) |
| Language | TypeScript |
| Database | PostgreSQL with [Prisma ORM](https://www.prisma.io/) |
| Authentication | [Kinde Auth](https://kinde.com/) |
| Payments | [Stripe](https://stripe.com/) Checkout + webhooks |
| File uploads | [UploadThing](https://uploadthing.com/) |
| UI | [Tailwind CSS](https://tailwindcss.com/), [shadcn/ui](https://ui.shadcn.com/), [Radix UI](https://www.radix-ui.com/) |
| Forms & validation | React Hook Form, Zod |
| State | Zustand (cart UI sync), React hooks |
| Notifications | Sonner |

## Project Structure

```
nextjs14-wei-ecommerce/
├── prisma/
│   └── schema.prisma          # Database models
├── public/                    # Static assets
├── src/
│   ├── app/
│   │   ├── (home)/            # Storefront routes
│   │   ├── api/               # Auth, Stripe webhooks, UploadThing
│   │   ├── auth-callback/     # Post-login user sync
│   │   └── dashboard/         # Admin routes
│   ├── components/
│   │   ├── dashboard/         # Admin UI components
│   │   ├── home/              # Storefront UI components
│   │   └── ui/                # shadcn/ui primitives
│   ├── db/                    # Prisma client
│   ├── hooks/                 # Shared React hooks
│   └── lib/                   # Stripe, UploadThing, utilities
└── package.json
```

## Prerequisites

- Node.js 18+
- PostgreSQL database
- Accounts and API keys for:
  - [Kinde](https://kinde.com/)
  - [Stripe](https://dashboard.stripe.com/)
  - [UploadThing](https://uploadthing.com/)

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/dimitriospiritzaous/nextjs-ecommerce-platform.git
cd nextjs14-wei-ecommerce
```

### 2. Install dependencies

```bash
npm install
```

Other package managers are supported (`yarn`, `pnpm`, `bun`).

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
# Database
DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE"

# Kinde Auth
KINDE_CLIENT_ID=""
KINDE_CLIENT_SECRET=""
KINDE_ISSUER_URL=""
KINDE_SITE_URL="http://localhost:3000"
KINDE_POST_LOGOUT_REDIRECT_URL="http://localhost:3000"
KINDE_POST_LOGIN_REDIRECT_URL="http://localhost:3000/auth-callback"

# Admin access — only this email can open /dashboard
ADMIN_EMAIL="admin@example.com"

# UploadThing
UPLOADTHING_SECRET=""
UPLOADTHING_APP_ID=""

# Stripe
STRIPE_SECRET_KEY=""
STRIPE_WEBHOOK_SECRET=""

# App URL (used for Stripe redirect URLs)
NEXT_PUBLIC_SERVER_URL="http://localhost:3000"
```

| Variable | Description |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `KINDE_*` | Kinde application credentials and redirect URLs |
| `ADMIN_EMAIL` | Email address granted access to the admin dashboard |
| `UPLOADTHING_*` | UploadThing credentials for product and category images |
| `STRIPE_SECRET_KEY` | Stripe secret API key |
| `STRIPE_WEBHOOK_SECRET` | Signing secret for the `/api/webhooks` endpoint |
| `NEXT_PUBLIC_SERVER_URL` | Public base URL of the application |

### 4. Set up the database

```bash
npx prisma generate
npx prisma db push
```

### 5. Configure Stripe webhooks (local development)

Forward Stripe events to your local server:

```bash
stripe listen --forward-to localhost:3000/api/webhooks
```

Copy the webhook signing secret into `STRIPE_WEBHOOK_SECRET`.

The webhook handler marks orders as paid when a `checkout.session.completed` event is received.

### 6. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Admin Access

1. Sign in with the email configured in `ADMIN_EMAIL`.
2. Navigate to `/dashboard` or use the **Dashboard** link in the user menu.

Non-admin users receive a 404 when visiting dashboard routes. Admin routes are protected in `src/app/dashboard/layout.tsx` by comparing the authenticated user's email to `ADMIN_EMAIL`.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Run the production server |
| `npm run lint` | Run ESLint |

## Data Model

Core entities managed by Prisma:

- **User** — synced from Kinde on login
- **Category** — navigation and category landing pages
- **Product** — linked to category, color, size, and images
- **Color / Size** — product attribute filters
- **Image** — product photos stored via UploadThing
- **Order / OrderItem** — created at checkout and updated via Stripe webhooks

## Deployment Notes

When deploying to production:

1. Set all environment variables on your hosting platform.
2. Update `KINDE_SITE_URL`, redirect URLs, and `NEXT_PUBLIC_SERVER_URL` to your production domain.
3. Register the production webhook URL (`https://your-domain.com/api/webhooks`) in the Stripe Dashboard.
4. Run `npx prisma db push` (or use migrations) against your production database.

## License

This project is private. See the repository owner for usage terms.
