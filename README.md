<div align="center">
  <h1>OstroJS Framework</h1>
  
</div>
<br />

<div align="center">
  <h3>OstroJS Logger</h3>
  <p>Logger Module for OstroJS</p>
</div>

<br />

<div align="center">

![][javascript-image] [![license-image]][license-url] [![nodejs-image]][npm-url]

</div>

<div align="center">
  <h3>
    <a href="https://ostrojs.com">
      Website
    </a>
   
  </h3>
</div>

 
[javascript-image]: https://img.shields.io/badge/JS-javascript-green
[javascript-url]:  "javascript"

[nodejs-image]: https://img.shields.io/badge/node-%3E%3D%2012.0.0-green
[npm-url]: https://npmjs.org/package/@ostro/logger "npm"

[license-image]: https://img.shields.io/github/license/ostrojs/logger
[license-url]: LICENSE.md "license"

## Channels and drivers

`LogManager` resolves the configured default channel with `channel()` or `driver()`. A channel can be a single file, console, daily rotating file, syslog, or a custom driver.

```ts
const logger = app.make('logger').channel('application');
logger.info('User signed in', { userId: user.id });
logger.warning('Rate limit approaching', { key: rateLimitKey });
logger.error(new Error('Payment failed'), { orderId });
```

Use `stack()` to send the same record to several configured channels.

```ts
const audit = app.make('logger').stack(['application', 'daily']);
audit.notice('Report exported', { reportId });
```

The formatter adds a timestamp and level. Error values use their stack, and object messages are JSON formatted. The `daily` channel uses `winston-daily-rotate-file`, so configure retention in the channel options.

