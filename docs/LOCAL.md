# Backend Service

## OData Service

<OData host> = http://localhost:50000

## Demo Mode

Demo mode runs the front end from the checked-in fixture and does not require the Quiz or Usage OData services. Live mode remains the default.

Run:

```sh
npm run start:demo
```

The app opens with `?mode=demo`. Demo data is loaded from `webapp/testdata/demoData.json`. Progress and publication changes exist only in memory and reset when the page is reloaded. To return to live mode, remove `?mode=demo` from the URL, or stop the demo server before running `npm start`.

See [DEMO_DATA.md](./DEMO_DATA.md) for the fixture format and validation rules.
