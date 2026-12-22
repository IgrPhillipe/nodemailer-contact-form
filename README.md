# Nodemailer Contact Form

Contact form with an Express API and Gmail delivery.

## Features

- Validation of required fields, email and phone
- Submissions sent to the configured Gmail account
- Selected reason as the email subject

## Stack

- **Frontend:** React 17, Axios
- **Backend:** Node.js, Express, Nodemailer

## Setup

Requires Node.js 16, Yarn and a Gmail account.

```bash
git clone git@github.com:IgrPhillipe/nodemailer-contact-form.git
cd nodemailer-contact-form
yarn --cwd server install
yarn --cwd client install
cp server/.env.example server/.env
(cd server && node index.js)
yarn --cwd client start # second terminal
```

App: `http://localhost:3000`. API: `http://localhost:3001`, a port fixed in the client.

Variables in `server/.env`: `EMAIL`, a Gmail address, and `PASSWORD`, an app password for it.

## Status

Unmaintained. Built in 2021.
