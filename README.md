# 🔆 Remel CRM

**A simple way for small businesses to manage customers, quotes, jobs, contracts and payments in one place.**

Remel CRM helps businesses that sell, install and look after equipment
stop losing track of customers and money. It is built on
[Twenty](https://twenty.com), the open-source CRM, and I set it up, host
it and support it for you.

> **Every name, phone number, email and amount in this repo is demo data.**
> Nothing here belongs to a real person or business.

## 🌟 Highlights

- See your day on one screen: open requests, today's visits, overdue
  invoices, upcoming renewals and warranties about to end
- Build quotes from your own price list and follow each one from Sent to
  Approved or Declined
- Plan technician visits and follow every job until it is done
- Log customer requests from phone calls, WhatsApp and email, each with an
  urgency level
- Record every installed item with its serial number and warranty date
- Run maintenance contracts with renewal dates and auto-renew
- Send deposit and balance invoices. M-Pesa Paybill payments are recorded
  on the invoice automatically, and bank transfers are tracked too
- Set up and hosted for you, so there is nothing to install

## ℹ️ Overview

Many small businesses keep customers in one place, quotes in another and
payments in a notebook. Remel CRM brings it all together, so you can
answer the questions that come up every day. Who owes us money? Which
warranty ends this month? Which technician is visiting the Kisumu site on
Friday?

I built Remel CRM so that small businesses in Kenya can manage their
customers digitally without buying a heavy system they will never fully
use. The demo here shows a fictional solar company called Watts Energy.
The same structure fits any business that installs or services equipment,
such as water pumps, cold rooms, security systems or generators.

Prices appear in Kenyan shillings (KES) and can be changed to suit your
market.

### Who it's for

- **Small businesses** that run on spreadsheets and WhatsApp chats
- **Independent professionals** who want to look organised and never lose
  a lead
- **Companies** with office staff and technicians working in the field

## 🖼️ Screenshots

### Home
Your day at a glance.

![Home dashboard](screenshots/01-home-dashboard.png)

### Customers and sales

![Companies](screenshots/02-companies.png)

![People](screenshots/03-people.png)

![Opportunities](screenshots/04-opportunities.png)

![Quotes](screenshots/11-quotes.png)

### Operations

![Service requests](screenshots/10-service-requests.png)

![Jobs](screenshots/13-jobs.png)

![Visits](screenshots/14-visits.png)

![Assets](screenshots/09-assets.png)

### Money

![Contracts](screenshots/15-contracts.png)

![Invoices](screenshots/16-invoices.png)

The [`screenshots`](screenshots/) folder holds the rest.

## 🧩 What's inside

| Area | What it holds |
|---|---|
| Customers | Companies, People, Notes |
| Sales | Opportunities, Quotes, Quote Lines, Catalogue Items |
| Work | Jobs, Visits, Service Requests, Tasks |
| After the sale | Assets, Contracts, Invoices |
| Team | Staff (office and technicians) |

## 🤝 Work with me

You do not need to be technical to use Remel CRM. I will:

1. Set up a clean, private CRM for your business
2. Load your real customers, price list and staff
3. Connect M-Pesa Paybill so payments reach your invoices
4. Host it and keep it running
5. Train your team and answer questions afterwards

To ask for a walkthrough, email
[chingiliricky@gmail.com](mailto:chingiliricky@gmail.com) and tell me what
your business does. You can also find me on
[LinkedIn](https://www.linkedin.com/in/chingili-ricky-70a361230/).

## ⬇️ Installation

**Most clients do not need this section.** When I host Remel CRM for you,
you receive a web address and a login. Read on if you want to run it
yourself.

Remel CRM is an app that runs inside a Twenty workspace. The app source
code is private. If you want to self-host, write to me and I will share
it with you.

**Requirements**

- A server or computer with [Docker](https://docs.docker.com/get-docker/)
  and Docker Compose
- At least 2 GB of RAM
- Node.js `^24.5.0` or `^26.5.1` and Yarn 4 (to apply the app)
- Twenty `2.60`, the version Remel CRM is built on

### Step 1. Install Twenty

Run the official one-line installer:

```bash
bash <(curl -sL https://git.new/20)
```

To install a specific version, use a full release tag from Docker Hub:

```bash
VERSION=v2.60.0 bash <(curl -sL https://git.new/20)
```

When it finishes, open `http://localhost:3000` (or your server address)
and create your admin account.

### Step 2. Add the Remel CRM app

In the Remel CRM source folder:

```bash
yarn install
yarn twenty auth login --url https://your-twenty-address --name client --use
yarn twenty app apply --create --remote client
```

A browser window may open so you can sign in.

### Step 3. Check that it works

Open your workspace. You should see Remel CRM in the sidebar, with
Companies, Quotes, Jobs, Visits, Contracts and Invoices, and the home
overview at the top.

### Before you go live

- Set a strong password for the database and keep your `.env` file private
- Put the server behind HTTPS
- Set up regular backups and test a restore
- Use a clean workspace for each customer. Never copy demo data into a
  real business.

Twenty's [self-hosting guide](https://docs.twenty.com/developers/self-hosting/docker-compose)
covers all of this in detail.

### Troubleshooting

- **The page does not load.** Check that `SERVER_URL` in your `.env` file
  matches the address you type in the browser.
- **Something looks wrong after a change.** Restart with
  `docker compose down` then `docker compose up -d`.
- **You need to see what failed.** Run `docker compose logs`.

## 💭 Feedback and contributing

Found a bug or have an idea? [Open an issue](../../issues). I read every
one.

## ✍️ Author

I'm Chingili Ricky, an independent software developer in Kenya. I build
practical systems that help small businesses run with less stress and
more control.

- Email: [chingiliricky@gmail.com](mailto:chingiliricky@gmail.com)
- LinkedIn: [Chingili Ricky](https://www.linkedin.com/in/chingili-ricky-70a361230/)
- GitHub: [@chingilirick](https://github.com/chingilirick)

## 🙏 Credits

Remel CRM is built on [Twenty](https://twenty.com). Thank you to the
Twenty team and its contributors. Remel CRM is an independent project and
is not affiliated with Twenty. Twenty and its logo belong to their owners.

## 📄 Licence

Text and screenshots in this repo: © 2026 Chingili Ricky. All rights
reserved.

The Remel CRM app source code is private and shared with clients on
request. I follow the licences of Twenty and every dependency I use.
