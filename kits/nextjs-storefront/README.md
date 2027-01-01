# Shopper Next.js Starter Kit

A headless storefront for stores that run on Shopper 3.0. It is a Next.js application of its own, next to your Laravel app, and it reads and writes everything through the Store API.

## Features

### Storefront

- **Home page** with categories, new arrivals and editorial sections
- **Product catalog** with price, brand and color filters, sorting and numbered pages
- **Product detail** with an image gallery, variant selection, sale price and related products
- **Collection, category and new arrivals pages**
- **Content pages**: about, contact, FAQ, care, warranty and sustainability, plus the legal pages written in the admin

### Cart & Checkout

- **Shopping cart** with quantities and promotion codes, totals computed by the backend
- **Three-step checkout** (address, delivery, payment), with or without an account
- **Delivery options** quoted by the carriers of the customer's zone
- **Stripe payment** with the Payment Element
- **Manual payment** methods, such as cash on delivery
- **Order confirmation** page

### Customer Account

- **Registration, sign-in and password reset**
- **Order history** and order detail
- **Address book** (add, edit, delete)

### Multi-Currency & Zones

- **Zone selector** that switches prices and currency to the selected country

### Headless by Design

- **Server-side API calls**: customer tokens never reach the browser, and no CORS setup is needed
- **TypeScript** in strict mode, on the official Shopper SDK and types
- **Cached catalog** with Next.js Cache Components, and an endpoint your backend calls to refresh it
- **SEO**: metadata, structured data and a sitemap generated from the catalog

## Requirements

- Node.js 20.9 or higher
- A Shopper 3.0 backend with the `shopper/api` package installed

## Installation

This kit is sold on [trelund.com](https://trelund.com/templates/storefront). After the payment, your GitHub account is invited to the private repository of the kit. `shopper:kit:install` does not install it: the storefront is a separate Node.js project, so you clone it beside your Laravel application.

```bash
cp .env.example .env.local
npm install
npm run dev
```

Set `SHOPPER_API_URL` to the URL of your Shopper backend, then open http://localhost:3000.
