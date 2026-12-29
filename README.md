# Tabstack TypeScript API Library

[![NPM version](<https://img.shields.io/npm/v/@tabstack/sdk.svg?label=npm%20(stable)>)](https://npmjs.org/package/@tabstack/sdk) ![npm bundle size](https://img.shields.io/bundlephobia/minzip/@tabstack/sdk)

Give your model the web without giving up your privacy. Never trained on. Private by default. Built by Mozilla.

This library provides convenient access to the Tabstack REST API from server-side TypeScript or JavaScript.

The full API of this library can be found in [api.md](api.md).

It is generated with [Stainless](https://www.stainless.com/).

## Installation

```sh
npm install @tabstack/sdk
```

## Usage

The full API of this library can be found in [api.md](api.md).

<!-- prettier-ignore -->
```js
import Tabstack from '@tabstack/sdk';

const client = new Tabstack({
  apiKey: process.env['TABSTACK_API_KEY'], // This is the default and can be omitted
});

const stream = await client.agent.research({
  query: 'What are the latest developments in quantum computing?',
});

for await (const event of stream) {
  if (event.event === 'complete') {
    console.log(event.data.report);
  } else if (event.event === 'error') {
    console.error(event.data.message);
  }
}
```

### Request & Response types

This library includes TypeScript definitions for all request params and response fields. You may import and use them like so:

<!-- prettier-ignore -->
```ts
import Tabstack from '@tabstack/sdk';

const client = new Tabstack({
  apiKey: process.env['TABSTACK_API_KEY'], // This is the default and can be omitted
});

const params: Tabstack.AgentAutomateParams = {
  task: 'Find the top 3 trending repositories and extract their names, descriptions, and star counts',
  url: 'https://github.com/trending',
};
const stream = await client.agent.automate(params);

for await (const event of stream) {
  const automateEvent: Tabstack.AutomateEvent = event;
  if (automateEvent.event === 'complete') {
    console.log(automateEvent.data.finalAnswer);
  }
}
```

`client.agent.automate()` and `client.agent.research()` always stream. They return a `Stream` of `AutomateEvent` or `ResearchEvent`, and the final result arrives in the `complete` event. Both unions include an `error` event.

Documentation for each method, request param, and response field are available in docstrings and will appear on hover in most modern editors.

## Handling errors

When the library is unable to connect to the API,
or if the API returns a non-success status code (i.e., 4xx or 5xx response),
a subclass of `APIError` will be thrown:

<!-- prettier-ignore -->
```ts
try {
  const stream = await client.agent.automate({
    task: 'Find the top 3 trending repositories and extract their names, descriptions, and star counts',
    url: 'https://github.com/trending',
  });

  for await (const event of stream) {
    if (event.event === 'complete') {
      if (event.data.success) {
        console.log(event.data.finalAnswer);
      } else {
        console.error(event.data.error?.message);
      }
    } else if (event.event === 'error') {
      console.error(event.data.error.message);
    }
  }
} catch (err) {
  // Only errors raised before the stream opens are APIErrors.
  if (err instanceof Tabstack.APIError) {
    console.log(err.status); // 400
    console.log(err.name); // BadRequestError
    console.log(err.headers); // {server: 'nginx', ...}
  } else {
    throw err;
  }
}
```

Errors the API reports after the stream opens arrive as events in the stream (an `error` event, or a `complete` event with `success: false`), not as a thrown `APIError`. A network failure while you iterate the stream throws from the `for await` loop.

Error codes are as follows:

| Status Code | Error Type                 |
| ----------- | -------------------------- |
| 400         | `BadRequestError`          |
| 401         | `AuthenticationError`      |
| 403         | `PermissionDeniedError`    |
| 404         | `NotFoundError`            |
| 422         | `UnprocessableEntityError` |
| 429         | `RateLimitError`           |
| >=500       | `InternalServerError`      |
| N/A         | `APIConnectionError`       |

### Retries

Certain errors will be automatically retried 2 times by default, with a short exponential backoff.
Connection errors (for example, due to a network connectivity problem), 408 Request Timeout, 409 Conflict,
429 Rate Limit, and >=500 Internal errors will all be retried by default.

You can use the `maxRetries` option to configure or disable this:

<!-- prettier-ignore -->
```js
// Configure the default for all requests:
const client = new Tabstack({
  maxRetries: 0, // default is 2
});

// Or, configure per-request:
const stream = await client.agent.automate({ task: 'Find the top 3 trending repositories and extract their names, descriptions, and star counts' }, {
  maxRetries: 5,
});
for await (const event of stream) {
  if (event.event === 'complete') console.log(event.data.finalAnswer);
}
```

### Timeouts

Requests time out after 1 minute by default. `client.agent.automate()` and `client.agent.research()` default to 10 minutes unless you set a `timeout` on the client or on the call. For those two methods, the timeout covers only the wait for the stream to open, not the run itself. You can configure this with a `timeout` option:

<!-- prettier-ignore -->
```ts
// Configure the default for all requests:
const client = new Tabstack({
  timeout: 20 * 1000, // 20 seconds (default is 1 minute)
});

// Override per-request:
const stream = await client.agent.automate({ task: 'Find the top 3 trending repositories and extract their names, descriptions, and star counts' }, {
  timeout: 30 * 1000, // wait up to 30 seconds for the stream to open
});
for await (const event of stream) {
  if (event.event === 'complete') console.log(event.data.finalAnswer);
}
```

If a request times out before the response (or the stream) opens, an `APIConnectionTimeoutError` is thrown.

Note that requests which time out will be [retried twice by default](#retries).

## Advanced Usage

### Accessing raw Response data (e.g., headers)

The "raw" `Response` returned by `fetch()` can be accessed through the `.asResponse()` method on the `APIPromise` type that all methods return.
This method returns as soon as the headers for a successful response are received and does not consume the response body, so you are free to write custom parsing or streaming logic.

You can also use the `.withResponse()` method to get the raw `Response` along with the parsed data.
Unlike `.asResponse()` this method consumes the body, returning once it is parsed. Streaming methods are the exception: for `client.agent.automate()` and `client.agent.research()`, the parsed data is the event `Stream`, which reads the body as you iterate it.

<!-- prettier-ignore -->
```ts
const client = new Tabstack();

const response = await client.agent
  .automate({
    task: 'Find the top 3 trending repositories and extract their names, descriptions, and star counts',
  })
  .asResponse();
console.log(response.headers.get('X-My-Header'));
console.log(response.statusText); // access the underlying Response object

const { data: stream, response: raw } = await client.agent
  .automate({
    task: 'Find the top 3 trending repositories and extract their names, descriptions, and star counts',
  })
  .withResponse();
console.log(raw.headers.get('X-My-Header'));
for await (const event of stream) {
  if (event.event === 'complete') console.log(event.data.finalAnswer);
}
```

### Logging

> [!IMPORTANT]
> All log messages are intended for debugging only. The format and content of log messages
> may change between releases.

#### Log levels

The log level can be configured in two ways:

1. Via the `TABSTACK_LOG` environment variable
2. Using the `logLevel` client option (overrides the environment variable if set)

```ts
import Tabstack from '@tabstack/sdk';

const client = new Tabstack({
  logLevel: 'debug', // Show all log messages
});
```

Available log levels, from most to least verbose:

- `'debug'` - Show debug messages, info, warnings, and errors
- `'info'` - Show info messages, warnings, and errors
- `'warn'` - Show warnings and errors (default)
- `'error'` - Show only errors
- `'off'` - Disable all logging

At the `'debug'` level, all HTTP requests and responses are logged, including headers and bodies.
Some authentication-related headers are redacted, but sensitive data in request and response bodies
may still be visible.

#### Custom logger

By default, this library logs to `globalThis.console`. You can also provide a custom logger.
Most logging libraries are supported, including [pino](https://www.npmjs.com/package/pino), [winston](https://www.npmjs.com/package/winston), [bunyan](https://www.npmjs.com/package/bunyan), [consola](https://www.npmjs.com/package/consola), [signale](https://www.npmjs.com/package/signale), and [@std/log](https://jsr.io/@std/log). If your logger doesn't work, please open an issue.

When providing a custom logger, the `logLevel` option still controls which messages are emitted, messages
below the configured level will not be sent to your logger.

```ts
import Tabstack from '@tabstack/sdk';
import pino from 'pino';

const logger = pino();

const client = new Tabstack({
  logger: logger.child({ name: 'Tabstack' }),
  logLevel: 'debug', // Send all messages to pino, allowing it to filter
});
```

### Making custom/undocumented requests

This library is typed for convenient access to the documented API. If you need to access undocumented
endpoints, params, or response properties, the library can still be used.

#### Undocumented endpoints

To make requests to undocumented endpoints, you can use `client.get`, `client.post`, and other HTTP verbs.
Options on the client, such as retries, will be respected when making these requests.

```ts
await client.post('/some/path', {
  body: { some_prop: 'foo' },
  query: { some_query_arg: 'bar' },
});
```

#### Undocumented request params

To make requests using undocumented parameters, you may use `// @ts-expect-error` on the undocumented
parameter. This library doesn't validate at runtime that the request matches the type, so any extra values you
send will be sent as-is.

```ts
client.agent.automate({
  // ...
  // @ts-expect-error baz is not yet public
  baz: 'undocumented option',
});
```

For requests with the `GET` verb, any extra params will be in the query, all other requests will send the
extra param in the body.

If you want to explicitly send an extra argument, you can do so with the `query`, `body`, and `headers` request
options.

#### Undocumented response properties

To access undocumented response properties, you may access the response object with `// @ts-expect-error` on
the response object, or cast the response object to the requisite type. Like the request params, we do not
validate or strip extra properties from the response from the API.

### Customizing the fetch client

By default, this library expects a global `fetch` function is defined.

If you want to use a different `fetch` function, you can either polyfill the global:

```ts
import fetch from 'my-fetch';

globalThis.fetch = fetch;
```

Or pass it to the client:

```ts
import Tabstack from '@tabstack/sdk';
import fetch from 'my-fetch';

const client = new Tabstack({ fetch });
```

### Fetch options

If you want to set custom `fetch` options without overriding the `fetch` function, you can provide a `fetchOptions` object when instantiating the client or making a request. (Request-specific options override client options.)

```ts
import Tabstack from '@tabstack/sdk';

const client = new Tabstack({
  fetchOptions: {
    // `RequestInit` options
  },
});
```

#### Configuring proxies

To modify proxy behavior, you can provide custom `fetchOptions` that add runtime-specific proxy
options to requests:

<img src="https://raw.githubusercontent.com/stainless-api/sdk-assets/refs/heads/main/node.svg" align="top" width="18" height="21"> **Node** <sup>[[docs](https://github.com/nodejs/undici/blob/main/docs/docs/api/ProxyAgent.md#example---proxyagent-with-fetch)]</sup>

```ts
import Tabstack from '@tabstack/sdk';
import * as undici from 'undici';

const proxyAgent = new undici.ProxyAgent('http://localhost:8888');
const client = new Tabstack({
  fetchOptions: {
    dispatcher: proxyAgent,
  },
});
```

<img src="https://raw.githubusercontent.com/stainless-api/sdk-assets/refs/heads/main/bun.svg" align="top" width="18" height="21"> **Bun** <sup>[[docs](https://bun.sh/guides/http/proxy)]</sup>

```ts
import Tabstack from '@tabstack/sdk';

const client = new Tabstack({
  fetchOptions: {
    proxy: 'http://localhost:8888',
  },
});
```

<img src="https://raw.githubusercontent.com/stainless-api/sdk-assets/refs/heads/main/deno.svg" align="top" width="18" height="21"> **Deno** <sup>[[docs](https://docs.deno.com/api/deno/~/Deno.createHttpClient)]</sup>

```ts
import Tabstack from 'npm:@tabstack/sdk';

const httpClient = Deno.createHttpClient({ proxy: { url: 'http://localhost:8888' } });
const client = new Tabstack({
  fetchOptions: {
    client: httpClient,
  },
});
```

## Frequently Asked Questions

## Semantic versioning

This package generally follows [SemVer](https://semver.org/spec/v2.0.0.html) conventions, though certain backwards-incompatible changes may be released as minor versions:

1. Changes that only affect static types, without breaking runtime behavior.
2. Changes to library internals which are technically public but not intended or documented for external use. _(Please open a GitHub issue to let us know if you are relying on such internals.)_
3. Changes that we do not expect to impact the vast majority of users in practice.

We take backwards-compatibility seriously and work hard to ensure you can rely on a smooth upgrade experience.

## Feedback

Report a problem or request a feature in [tabstack-feedback](https://github.com/Mozilla-Ocho/tabstack-feedback/issues/new/choose). Include the SDK version and, when relevant, the `x-trace-id` response header: on a thrown `APIError`, read `err.headers?.get('x-trace-id')` (connection errors and timeouts have no response, so no trace ID) (see [Handling errors](#handling-errors)); on a successful or streaming response, see [Accessing raw Response data](#accessing-raw-response-data-eg-headers). Never paste API keys or personal data into an issue.

## Requirements

TypeScript >= 4.9 is supported.

The following runtimes are supported:

- Web browsers (Up-to-date Chrome, Firefox, Safari, Edge, and more)
- Node.js 20 LTS or later ([non-EOL](https://endoflife.date/nodejs)) versions.
- Deno v1.28.0 or higher.
- Bun 1.0 or later.
- Cloudflare Workers.
- Vercel Edge Runtime.
- Jest 28 or greater with the `"node"` environment (`"jsdom"` is not supported at this time).
- Nitro v2.6 or greater.

Note that React Native is not supported at this time.

If you are interested in other runtime environments, please open or upvote an issue on GitHub.

## Contributing

See [the contributing documentation](./CONTRIBUTING.md).
