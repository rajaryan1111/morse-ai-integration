# Morse AI Integration

A small Node.js integration experiment for initializing the Morse SDK, recording a named agent run and flushing the resulting telemetry.

**[Developer portfolio](https://raj-aryan-portfolio-nine.vercel.app/)** · No verified public web application.

## Run the connection test

Install Node.js and npm, then:

```sh
npm ci
node connection-test.mjs
```

Set any required Morse SDK credentials in your local environment using the provider's configuration instructions. Never commit actual API keys. See [.env.example](.env.example) for the repository's configuration template.

The script initializes `@morsehq-dev/sdk`, runs a named `connection-test` operation and calls `flush()`. It is a connection experiment, not a deployed AI application or a production monitoring service.
