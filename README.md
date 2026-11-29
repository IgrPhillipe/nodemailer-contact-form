# Nodemailer Contact Form

Contact form demo that sends each submission by email through Gmail using Nodemailer. A React form posts to an Express API, which emails the message to the configured address.

## Features
- Contact form with name, email, phone, reason and message fields (UI in Portuguese)
- Client-side validation for required fields, email format and phone pattern
- `POST /contact` endpoint that formats the submission and emails it via Gmail
- Sender and recipient are both the account set in `EMAIL`, with the selected reason as the subject

## Tech Stack
- **Frontend:** React 17, Create React App, Axios
- **Backend:** Node.js, Express, Nodemailer, dotenv

## Getting Started

### Prerequisites
- Node.js, Yarn
- A Gmail account the server can sign in to

### Installation
```bash
git clone git@github.com:IgrPhillipe/nodemailer-contact-form.git
cd nodemailer-contact-form/server
yarn install
cp .env.example .env
cd ../client
yarn install
```

Fill in `server/.env`: the server loads it with dotenv when started from the `server` folder.
- `EMAIL`: Gmail address used to send and receive the messages
- `PASSWORD`: password or app password for that account
- `PORT`: optional, defaults to `3001`; keep `3001`, since the client posts to `http://localhost:3001/contact`

### Running
```bash
# Terminal 1: API on port 3001
cd server
node index.js

# Terminal 2: client on http://localhost:3000
cd client
yarn start
```
Open `http://localhost:3000`, submit the form and check the inbox of the `EMAIL` account.

## Project Structure
```text
client/                React contact form (Create React App)
server/index.js        Express app setup
server/routes/         POST /contact route
server/controllers/    builds the email body from the form data
server/services/       Nodemailer Gmail transport
```

## Context
Study project from June 2021, built to demonstrate how to send email with Nodemailer. No longer maintained.
