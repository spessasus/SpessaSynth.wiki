# Helping develop SpessaSynth

I welcome new contributors that want to help develop SpessaSynth and the libraries!

## Developing the web app
### Prepare the environment
1. Clone the repository.
2. `npm install`
3. `npm run build`
4. `npm start`
5. The localhost server should open with the local edition. It is intended for the development since the console output will be verbose.

### Start coding
To test your changes, run `npm run build` again and hard-reload the page via `Ctrl + Shift + R`.

### Verify both versions
Make sure that the demo page also runs correctly, by starting an HTTP server (for example with `npx http-server`)
and navigating to `index.html` in the root folder of the project.

### Create the pull request
After everything works as planned, open the pull request.

*Please avoid committing the minified files,
 they will cause conflicts if I make any changes to master during the development of your patch.*
