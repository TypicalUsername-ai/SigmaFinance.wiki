# SigmaFinance wiki

## Technology stack

> **Note:** a `?` symbol before an entry means that usage of tool is being debated on


### Backend

[Docker](https://www.docker.com/)

[Nginx](https://www.nginx.com/)
- static file serving
- reverse proxy

[Supabase (Backend as a Service)](https://supabase.com/)
- Database (PgSQL)
- Authorization and Authentication (with oauth2)
- Edge functions / Storage / Realtime db (optional)
___

### Frontend

Language: JavaScript / Typescript
Build tool: [Vite](https://vitejs.dev/)
Dependency manager: [Yarn](https://yarnpkg.com/)

[react.js (frontend UI)](https://react.dev/)

[Recharts (chart library)](https://recharts.org/en-US/)

? [React router](https://reactrouter.com/en/main)

[Supabase JS SDK](https://www.npmjs.com/package/@supabase/supabase-js)

[Axios (http client)](https://axios-http.com/docs/intro)
___

### Data

[Polygon API](https://polygon.io/)
___

### CI/CD

[GitHub actions (build / test)](https://github.com/features/actions)

[Issues / progress tracking](https://github.com/TypicalUsername-ai/SigmaFinance/issues)

[Jest (testing + code coverage)](https://jestjs.io/)

? [Prettier (code formatting)](https://prettier.io/)

? [Storybook (components & testing)](https://storybook.js.org/)
___