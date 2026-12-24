# SpellWare Logger

This is a custom logging utility which pipes errors, log messages and metrics to SpellWare's alerting system.

## Live Version

This package is currently published. [View the `npm` page](https://www.npmjs.com/package/@spellware/logger).

## Installation

To install this package, run the following command:

```bash
npm i @spellware/logger
```

## Usage

```ts
import { Logger } from "@spellware/logger";

const logger = new Logger("my-application", "your-api-token");

await logger.log("info", "The application has started.");

try {
  throw new Error("Something went wrong.");
} catch (error) {
  await logger.error("startup", error as Error);
}

await logger.metric("users-joined", 1, { source: "invite" });
```

The constructor accepts an optional third argument, which is the URL of your own alerting instance. By default, the logger sends data to `https://alerts.spellware.dev`.

## Migrating from `@nhcarrigan/logger`

This package was previously published as `@nhcarrigan/logger`. To migrate, replace that package with `@spellware/logger` in your `package.json` and in your imports. The default alerting URL is now `https://alerts.spellware.dev`, which replaces `https://alerts.nhcarrigan.com`. The old address redirects to the new one.

## Feedback and Bugs

If you have feedback or a bug report, please [open an issue](https://github.com/spellware/logger/issues). To report a security vulnerability, follow our [security policy](SECURITY.md) instead.

## Contributing

If you would like to contribute to the project, you may open a pull request containing your proposed changes and we will review it as soon as we are able! Please review our [contributing guidelines](CONTRIBUTING.md) first. Every commit must be signed, and contributions are assigned to SpellWare under the licence.

## Code of Conduct

Before interacting with our community, please read our [Code of Conduct](CODE_OF_CONDUCT.md).

## License

This software is licensed under the [SpellWare Licence](https://docs.spellware.dev/legal/license/). It is proprietary and source-visible, not open source. You may install and use the unmodified package in any project, including a commercial one. You may not modify it except to prepare a contribution, or re-host it.

Copyright held by SpellWare.

## Contact

We may be contacted through our [Chat Server](https://chat.spellware.dev) or via email at `contact@spellware.dev`.
