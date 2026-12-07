# Anvaya CRM — Backend API

REST API for the Anvaya CRM application. Built with Node.js, Express, MongoDB, and Mongoose; organized into route, controller, and model layers.

## Related Project

- **Live frontend:** https://anvaya-crm.vercel.app
- **Live API:** https://anvaya-crm-phase-2.vercel.app
- **Frontend repository:** https://github.com/majumder850/anvaya-crm

## Features

- Create, list, update, and delete sales leads.
- Create and list sales agents.
- Add and retrieve comments associated with a lead.
- Retrieve pipeline counts and leads closed during the previous week.
- MongoDB persistence through Mongoose.
- Vercel deployment configuration.

## Technology

- Node.js (20 or later)
- Express 5
- MongoDB
- Mongoose
- CORS
- dotenv

## API Routes

Base URL: `https://anvaya-crm-phase-2.vercel.app/api`

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/leads` | List leads |
| POST | `/leads` | Create a lead |
| PUT | `/leads/:id` | Update a lead |
| DELETE | `/leads/:id` | Delete a lead |
| GET | `/agents` | List sales agents |
| POST | `/agents` | Create a sales agent |
| GET | `/comments/:id/comments` | List comments for a lead |
| POST | `/comments/:id/comments` | Add a comment to a lead |
| GET | `/report/pipeline` | Get pipeline counts |
| GET | `/report/last-week` | Get recently closed leads |

## Run Locally

1. Install Node.js 20 or later.
2. Clone the repository and install dependencies:

```bash
git clone https://github.com/majumder850/anvaya-crm-phase-2.git
cd anvaya-crm-phase-2
npm install
```

3. Create a local `.env` file:

```env
MONGODB=your_mongodb_connection_string
```

4. Start the application:

```bash
npm start
```

The API uses the `MONGODB` environment variable to connect to MongoDB. Keep the real connection string private and configure it through your deployment platform's environment-variable settings.

## Deployment

The repository includes a Vercel configuration. Set `MONGODB` in the Vercel project environment variables before deployment.

## Author

**Debojyoti Majumder** · [GitHub](https://github.com/majumder850)
