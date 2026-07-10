# LaundryBox

LaundryBox is a full-stack laundry control and payments app that connects physical machine hardware with modern online payments. It lets users buy credits, start machine cycles, and check their history through a simple web app, while admins can manage machines and keep an eye on usage.

This was one of the most rewarding projects I’ve ever worked on. I went into it with little to no hardware experience, and I still managed to figure out a setup that felt intuitive and actually worked for my needs.

## Stack

- Frontend + API: Next.js 14 with the App Router
- Database: PostgreSQL via Prisma ORM
- Payments: Stripe Checkout
- Auth: Custom session-based auth using httpOnly cookies
- Deployment: Railway

## Local Development

1. Install the dependencies.

```bash
npm install
```

2. Set up your environment variables.

```bash
cp .env.example .env
```

Fill in each value using the guide below.

3. Set up the database.

```bash
npm run db:push
```

4. Start the dev server.

```bash
npm run dev
```

Then open http://localhost:3000 in your browser.

## Environment Variables

| Variable | Where to get it |
|---|---|
| `DATABASE_URL` | Railway Postgres connection string |
| `NEXTAUTH_SECRET` | Run `openssl rand -base64 32` |
| `NEXTAUTH_URL` | Your deployed URL, or `http://localhost:3000` while developing locally |
| `STRIPE_SECRET_KEY` | Stripe Dashboard → Developers → API Keys |
| `STRIPE_WEBHOOK_SECRET` | Stripe Dashboard → Webhooks |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Stripe Dashboard → API Keys |
| `STRIPE_PRICE_3_CREDITS` | Create a product in Stripe and copy the Price ID |
| `STRIPE_PRICE_6_CREDITS` | Same |
| `STRIPE_PRICE_12_CREDITS` | Same |

## Stripe Setup

### Create Products

1. Open Stripe Dashboard → Products → Add Product.
2. Create 3 products:
   - Starter Pack — $7.50 one-time
   - Value Pack — $12.99 one-time
   - Bulk Pack — $21.99 one-time
3. Copy each Price ID into your `.env` file.

### Set Up Webhook

1. Open Stripe Dashboard → Developers → Webhooks → Add Endpoint.
2. Set the URL to `https://yourdomain.com/api/webhooks/stripe`.
3. Listen for these events:
   - `checkout.session.completed`
   - `checkout.session.expired`
4. Copy the Signing Secret into `STRIPE_WEBHOOK_SECRET`.

For local testing, you can use the Stripe CLI:

```bash
stripe listen --forward-to localhost:3000/api/webhooks/stripe
```

## Deploy to Railway

1. Push the code to GitHub.
2. In Railway, create a new project from GitHub.
3. Add a PostgreSQL plugin to the project.
4. Railway will automatically set `DATABASE_URL`.
5. Add the remaining environment variables in Railway → Variables.
6. Run the database push command:

```bash
railway run npm run db:push
```

7. Use the Railway public URL as your `NEXTAUTH_URL` and webhook target.

## Make Yourself Admin

After you register your account, use one of these options locally or in Railway's shell.

### Prisma Studio

```bash
npx prisma studio
```

Find your user, set `role` to `ADMIN`, and save the change.

### SQL

```sql
UPDATE "User" SET role = 'ADMIN' WHERE email = 'your@email.com';
```

## Adding a Machine

1. Flash the ESP32 Arduino sketch to your Freenove board.
2. Connect the ESP32 to WiFi by updating `AP_SSID` and `AP_PASS`, or switch to station mode.
3. Find the ESP32 IP address on your network.
4. Go to `/admin` and add the machine name, location, and IP.
5. Test everything with the Start Cycle button in the dashboard.

## ESP32 - Switch to Home WiFi Mode

For the app to reach the ESP32, both devices need to be on the same network. Update the sketch like this:

```cpp
WiFi.begin("YourHomeSSID", "YourPassword");
while (WiFi.status() != WL_CONNECTED) delay(500);
Serial.println(WiFi.localIP());
```

## Project Structure

```text
src/
	app/
		page.tsx                    # Landing page
		dashboard/page.tsx          # User dashboard
		buy-credits/page.tsx        # Credit packages
		history/page.tsx            # Purchase + cycle history
		admin/page.tsx              # Admin dashboard
		auth/
			login/page.tsx
			register/page.tsx
		api/
			auth/
				register/route.ts
				login/route.ts
				logout/route.ts
				me/route.ts
			stripe/checkout/route.ts  # Create Stripe session
			webhooks/stripe/route.ts  # Handle payment confirmation
			credits/
				use/route.ts            # Spend 1 credit and trigger ESP32
				history/route.ts        # User history
			machines/route.ts         # List machines and online status
			admin/
				stats/route.ts          # Admin stats
				machines/route.ts      # Add/delete machines
	lib/
		prisma.ts                   # DB client
		auth.ts                     # Session helpers
		stripe.ts                   # Stripe client + packages
		machine.ts                  # ESP32 pulse trigger
prisma/
	schema.prisma                 # DB schema
```

## Screenshots

- App UI:

	![App screenshot](images/app-ui.jpg)

- Photos:

	![IMG 4752](images/img-4752.jpg)

	![IMG 4762](images/img-4762.jpg)

	![IMG 4781](images/img-4781.jpg)

	![IMG 9646](images/img-9646.jpg)

