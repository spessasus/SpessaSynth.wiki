# NPM size reduction
The npm package works slightly differently than the standard install.

## The problem
The library contains a vorbis encoder (for writing compressed soundfonts), which weighs **over 1.2MB**.

This is a problem, because it will be bundled by default when using bundlers such as webpack.

## The solution
The solution is to use "tree shaking".

For example, `webpack.config.js`;
```js
const path = require('path');

module.exports = {
    entry: './src/index.js',
    output: {
        filename: 'bundle.js',
        path: path.resolve(__dirname, 'dist'),
    },

    module: {
        rules: [
            {
                // this enables tree shaking
                sideEffects: false
            }
        ]
    },

    mode: 'production',
};
```

This prevents OggVorbisEncoder from being included when not necessary.