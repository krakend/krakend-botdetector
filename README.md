# krakend-botdetector

Detects and rejects bots by matching the `User-Agent` of each request against allow lists, deny lists and patterns.

- **Powers:** [Bot detector](https://www.krakend.io/docs/throttling/botdetector/) in KrakenD Community Edition and Enterprise
- **Config namespace:** `security/bot-detector`
- **Go module:** `github.com/krakend/krakend-botdetector/v3`

> [!NOTE]
> **Using KrakenD?** You don't need this repository. The component is already built into the KrakenD binary: configure it as the [documentation](https://www.krakend.io/docs/throttling/botdetector/) explains.

## For Go developers

This is a component for the [Lura Project](https://luraproject.org/), the open source framework KrakenD is built on. To use it in your own Lura-based gateway:

```bash
go get github.com/krakend/krakend-botdetector/v3
```

## Contributing

Bug reports and pull requests are welcome in this repository. For questions about using KrakenD, see the [documentation](https://www.krakend.io/docs/) or open an issue in [KrakenD CE](https://github.com/krakend/krakend-ce/issues).

## License

Apache 2.0. See [LICENSE](LICENSE).
