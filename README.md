# Quiz Studio

Quiz Studio is a front-end application for browsing, creating, and playing knowledge-testing quizzes and tracking learning progress using the Quiz and Usage OData V2 services documented in [API.md](./docs/API.md).

**Developer practice project:** This repository is a hands-on case study for specification-driven vibe-coding an OpenUI5 front-end that consumes ABAP OData V2 services. The ABAP backend is external and must be set up separately.

## Features

- Start from the Welcome Page and browse published quizzes or quizzes created by the current user.
- Continue with available quizzes that are below 100% progress, opening Quiz Details to choose parts and a play mode.
- View Welcome Page summaries for Mastered, Completed, and Needs practice quizzes.
- Discover available quizzes through trending and recently published sections.
- View the top four players ranked by Mastered quizzes, then Completed quizzes.
- Create quizzes with AI or TRIVIA database.
- Select quiz parts before play when a quiz contains parts.
- Play in Instant Feedback mode or timed Exam mode.
- Review session results and learning progress.

The `Quiz` service provides quiz content and write actions, including question activity updates that record learning progress. The `Usage` service is read-only and provides learning progress and usage statistics. Quiz answers and exam results are evaluated in the application. Exam results are not submitted as separate result records. Exam learning progress is updated only after explicit submission or timer expiry. Leaving an unsubmitted exam abandons it without progress updates. Instant Feedback answers trigger progress updates after each answer.

In **live mode**, the current user is read from the Quiz service's `Current_User` entity set. In **demo mode**, the current user is defined in the local fixture. In both modes, the identity is used for quiz ownership and personal progress.

## Documentation

See [PRD.md](./docs/PRD.md) for product behavior, [UI_SPEC.md](./docs/UI_SPEC.md) for screen requirements, [DESIGN.md](./docs/DESIGN.md) for visual direction, [UI_TEXTS.md](./docs/UI_TEXTS.md) for explicitly defined user-facing text, [RULES.md](./docs/RULES.md) for development constraints, [API.md](./docs/API.md) for OData services and contracts, and [LOCAL.md](./docs/LOCAL.md) for local backend settings.

For a concise prompt to bootstrap this project in a new repository, see [NEW_REPOSITORY_PROMPT.md](./docs/NEW_REPOSITORY_PROMPT.md). It is a convenience only; the project specifications remain authoritative.

For presentation without running the app, see [SCREENSHOTS.md](./docs/SCREENSHOTS.md) they are standalone artifacts and do not define implementation requirements.

## Requirements

- Use a current Node.js LTS release with either [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/) for dependency management.
- Live mode requires the [Neptune Quiz backend](https://github.com/eborzykh/Neptune-Quiz-App-CDS) to be running and accessible. It provides the Quiz and Usage OData V2 services required by the live mode.
- An optional fixture-backed demo mode can run the front end without either OData service. Demo changes are temporary and reset when the page is reloaded. Quiz creation and cloning dialogs are preview-only.

## Preparation

Use `npm` (or `yarn`) to install the dependencies:

```sh
npm install
```

(To use yarn, just do `yarn` instead.)

The local OData host is documented in [LOCAL.md](./docs/LOCAL.md). Keep local or machine-specific backend host values there rather than in the shared product specifications. In live mode, the app obtains the authenticated user from `Current_User`; in demo mode, it uses the fixture-defined user.

## Run the App

Ensure both OData V2 services described in [API.md](./docs/API.md) are available through the OData host documented in [LOCAL.md](./docs/LOCAL.md), then run:

```sh
npm start
```

The app runs at [http://localhost:8086/index.html](http://localhost:8086/index.html). The development server proxies `/sap` service requests through the `baseUri` configured in [ui5.yaml](./ui5.yaml). If the host in [LOCAL.md](./docs/LOCAL.md) differs from that `baseUri`, update the local UI5 proxy configuration before starting the app. The coverage test configuration in [ui5-coverage.yaml](./ui5-coverage.yaml) has its own proxy setting and may need the same update.

`npm start` opens the app in live OData mode. To run against the local fixture without a backend, use:

```sh
npm run start:demo
```

(When using yarn, use `yarn start` or `yarn start:demo` respectively.)

## Debug the App

In the browser, you can directly debug the original TypeScript code, which is supplied via sourcemaps (need to be enabled in the browser's developer console if it does not work straight away). If the browser doesn't automatically jump to the TypeScript code when setting breakpoints, use e.g. `Ctrl`/`Cmd` + `P` in Chrome to open the `*.ts` file you want to debug.

## Build the App

### Unoptimized (but quick)

Execute the following command to build the application resources:

```sh
npm run build
```

The result is placed into the `dist` folder. To preview the generated package with UI5 tooling, run

```sh
npm run start:dist
```

`start:dist` previews `dist` and does not add the `/sap` proxy configured for the development server. For local testing with the backend, add a proxy or reverse proxy for `/sap`, or deploy the application where it can reach the OData services using the same origin or an approved CORS configuration. The backend host and authentication context must remain available at runtime.

`index.html` loads the UI5 framework from the relative URL `resources/...`, which is provided dynamically by UI5 tooling and is not included in this build. For deployment, use the OpenUI5 CDN bootstrap from `index-cdn.html` or an approved local OpenUI5 runtime.

(When using yarn, do `yarn build` and `yarn start:dist` instead.)

### Optimized self-contained OpenUI5 build

To bundle the application and its required OpenUI5 resources:

```sh
npm run build:opt
```

To start the generated package, again just run:

```sh
npm run start:dist
```

OpenUI5 is licensed under the Apache License 2.0. Before distributing this output, include the required OpenUI5 copyright, license, and attribution notices, together with notices for any other included third-party components.

The self-contained build changes the bootstrap to load `sap-ui-custom.js`, which contains the application and required OpenUI5 JavaScript resources. The optimized output is generated in `dist` and remains excluded from version control by `.gitignore`.

Backend routing and authentication remain deployment concerns. The application still requires the `/sap` OData routes and an authenticated `Current_User` context.

(When using yarn, do `yarn build:opt` and `yarn start:dist` instead.)

## Check the Code

Run the following checks before submitting changes:

```sh
npm run ts-typecheck
npm run lint
```

`ts-typecheck` uses the OpenUI5 TypeScript definitions to check types and syntax. `lint` checks the TypeScript application source.

To run the UI5 unit and integration tests:

```sh
npm test
```

The test command runs linting and starts the configured UI5 test server on port `8086`. Unit tests do not require the backend. Integration journeys explicitly use Demo Mode and do not require the Quiz or Usage OData services. Their progress changes are temporary and do not update the backend.

The integration journeys require demo quiz `0001` to be available, have questions, and have no parts. See [DEMO_DATA.md](./docs/DEMO_DATA.md) for the fixture format. Ensure port `8086` is available before running `npm test`. If a compatible test server is already running on that port, use `npm run test-runner` to run the suite against it instead.

(When using yarn, do `yarn ts-typecheck`, `yarn lint`, and `yarn test` instead.)

Useful additional commands:

```sh
npm run start-cdn
npm run start-coverage
npm run test-runner
npm run test-runner-coverage
```

`start-cdn` serves the CDN-bootstrap entry point, `start-coverage` starts the coverage-configured server, and the two `test-runner` commands run the UI5 test suite directly with or without coverage.

## License

Quiz Studio's original code and documentation are licensed under the [MIT License](./LICENSE).
OpenUI5 framework resources are licensed separately under the Apache License 2.0. 
