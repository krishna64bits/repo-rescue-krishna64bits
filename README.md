# Campus Notice Board

A Node.js API that lists campus club announcements in one place.

## Set up

Install Git and Node.js 18 or later with npm. Then run:

```sh
git clone https://github.com/krishna64bits/repo-rescue-krishna64bits.git
cd repo-rescue-krishna64bits
npm install --no-package-lock
```

The app uses only built-in Node.js modules. No credentials are required.

## Run

Start the server with `npm start`. Open these URLs in your browser:

- [Health check](http://localhost:3000/health) returns `{"status":"ok"}`.
- [Club notices](http://localhost:3000/notices) returns a JSON list of notices.

The server reads `PORT` from the shell and defaults to 3000.
See [.env.example](.env.example) for the configuration keys.
Node does not load `.env` automatically. Keep local values private.

## Test

Stop the server with Ctrl+C and run `npm test` from the repository root.
The test checks that at least one notice exists.

## Project documents

Read the [problem statement](docs/PROBLEM_STATEMENT.md) and
[product requirements](docs/PRD.md).
