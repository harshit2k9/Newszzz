# Newszzz — Web Gazette

A small news-search web application. The browser interface is served by an Express server, which proxies requests to the NewsAPI Everything endpoint so the provider API key stays on the server.

## Features

- Search news articles by keyword.
- Browse paginated results.
- Display article titles, descriptions, publication dates and available thumbnails.
- Open article sources in a separate tab.
- Validate search input and page numbers on the server.
- Apply a 10-second timeout to upstream NewsAPI requests and return a generic provider error to the browser.

## Stack

- Node.js
- Express 4
- Axios
- Bootstrap 5
- NewsAPI

## Run locally

Use Node.js and npm.

```bash
npm install
```

Set the API key in the environment before starting the server:

```bash
# macOS / Linux
export NEWS_API_KEY="your_newsapi_key"

# PowerShell
$env:NEWS_API_KEY="your_newsapi_key"

npm start
```

Open [http://localhost:8080](http://localhost:8080). The server uses the `PORT` environment variable when provided and otherwise defaults to port `8080`.

## API

```http
GET /api?q=technology&page=1
```

- `q`: required search query (up to 100 characters).
- `page`: optional positive page number (the server accepts values from 1 to 100).

The server requests 10 articles per page from NewsAPI. The browser uses the API response to render results.

## Configuration and security

- Keep `NEWS_API_KEY` in the server environment. Never add it to browser JavaScript or commit it to the repository.
- If a key was previously committed or exposed, revoke/rotate it in the NewsAPI dashboard before deployment.
- Do not expose this small proxy to untrusted traffic without appropriate provider-usage controls.

## Validation

`npm test` currently runs `node --check index.js`. This checks JavaScript syntax only; it is not a behavioral test suite.

## Known limitations and next steps

The current project is a compact prototype. It does not yet include request rate limiting, response caching, automated route/browser tests, structured monitoring or a provider-usage budget. The browser interface also has only basic loading and error presentation. Add and verify these controls before treating the service as production-ready.

## License

No license file is currently present. Add an explicit license before inviting reuse or contributions.
