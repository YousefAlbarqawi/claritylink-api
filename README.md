# ClarityLink API

Backend for ClarityLink, a mobile marketplace that connects clients who have a software idea with developers and requirements engineers who can build it. A client describes the project, answers a short set of questions, and an LLM turns that into a first draft of the requirements. An engineer turns it into a proper SRS document, developers bid on the work, and the client accepts a bid and talks to them in a chat room. The mobile app is in [claritylink-mobile](https://github.com/YousefAlbarqawi/claritylink-mobile).

Built in 2024.

## Stack

- Node.js and Express
- MySQL through the `mysql` driver with a pool of 5
- `express-session` with a file store for login sessions
- bcrypt for passwords
- OpenAI SDK (`gpt-3.5-turbo`) for the requirements draft
- pdfkit and the filesystem for SRS files

## Three kinds of user

Clients, developers and requirements engineers each have their own table and their own register route (`/new/user/client`, `/new/user/developer`, `/new/user/engineer`). Login checks the password with bcrypt and stores the user row in the session, including which project they are currently working on. Most routes read the user and project from `req.session` instead of the request body.

## The project flow

1. `POST /create/project` creates the project and its context rows.
2. `POST /setQuestionsInProjectQuery` saves the client's answers to four fixed questions and marks the query as done.
3. `POST /getApiResponse` sends those answers to the OpenAI chat API and saves the reply as the project's `Initial_context`.
4. `POST /uploadSrsFile` takes the engineer's final SRS as base64, writes it to disk and saves the path as `Final_context`.
5. Developers and engineers call `POST /create/bid` with a solution, timeline and price. The client sees them through `GET /getBids` and accepts one with `POST /accept/bid`.
6. `POST /storeMessage` and `POST /getMessages` back the chat between the client and whoever won the bid.

## Running locally

```bash
npm install
# create a MySQL database called claritylink
# set your OpenAI key in models/aiChat.js
npm run dev
```

## What i would change today

- `uploadSrsFile` builds the path straight from `fileName` in the request, so a name like `../../something` writes outside the folder. It should generate its own file name and check the type.
- Read the OpenAI key, database settings and session secret from environment variables.
- Add a real WebSocket server for chat. Messages go over plain HTTP right now, and `ws` is installed but not wired up.
- Merge the three user tables into one table with a role column. Most of the auth code is the same thing written three times.
