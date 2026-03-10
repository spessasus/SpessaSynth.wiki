# Helping develop SpessaSynth

I welcome new contributors that want to help develop SpessaSynth and the libraries!

## Developing the web app

### Prepare the environment

1. Clone the repository. (I recommend doing `--depth 1` as the full repository takes a long time to clone)
2. `npm install`
3. `npm run build`
4. `npm start`
5. The localhost server should open with the local edition. It is intended for the development since the console output will be verbose.
6. For synthesizer console output, run `window.manager.synth.setLogLevel(true, true, true)` in the developer tools console (once the program has initialized!)

### Start coding

To test your changes, run `npm run build:fast` and hard-reload the page via `Ctrl + Shift + R`. 
This bypasses eslint and typescript for shorter build time.

### Verify types

To test that all typescript and eslint checks, run `npm run build`.

### Verify both versions

Make sure that the demo page also runs correctly, by starting an HTTP server (for example with `npx http-server`) in the `dist/` directory
and navigating to `index.html`.

### Create the pull request

After everything works as planned, open the pull request.
