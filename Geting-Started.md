# Before you start

Install the node module with `npm i lemons.js`

## Basic server

```
const { lemon } = require('lemons.js');

const server = new lemon({
    port: 3000,
    host: 'localhost',
    debug: true
});
```

By default lemons.js does not have any default routs