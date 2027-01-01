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
## Logging channels

Inject the logger and use the level helpers for structured messages. Each method accepts an optional context value.

```ts
Log.info('Server started', { port: 3000 });
Log.warning('Queue is almost full', { size: 95 });
Log.error('Request failed', { requestId: 'req-123' });
```

Select a configured channel when an application has more than one destination:

```ts
const single = Log.channel('single');
const daily = Log.channel('daily');

single.info('Written to the single-file channel');
daily.info('Written to the daily rotating channel');
```

A stack channel fans one message out to several configured channels:

```ts
const stack = Log.stack(['single', 'daily']);
stack.info('Written to both channels');
```

Use `Log.log(level, message, context)` for a dynamic level, or `Log.write(level, message, context)` when forwarding a record from another component. Custom channels follow the same `driver` configuration used by the application and can define their own log level and transport.
