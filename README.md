# KoSIT Validator in Go

> [!WARNING]
> This project is only a test to evaluate the improvements of Go over Java for the KoSIT Validator.
> **Do not use it in production.** We do not guarantee that it is always up to date.
> For the official Validator, go to the [official KoSIT repository](https://github.com/itplr-kosit/validator).

[![Go 1.27+](https://img.shields.io/badge/Go-1.27%2B-00ADD8)](https://go.dev/)
[![Apache 2.0 license](https://img.shields.io/badge/license-Apache%202-blue)](https://www.apache.org/licenses/LICENSE-2.0)

## Introduction

This is a Go port of the [KoSIT Validator](https://github.com/itplr-kosit/validator), an engine that validates and processes XML files in various formats.
It builds as a single executable and needs neither Java nor native XML libraries at runtime.
It runs existing 1.x validation configurations and is checked against the official Java release 1.6.3.

For each document, the Validator does the following in order:

1. identify the actual XML format
1. validate the XML file (using schema and Schematron rules)
1. generate a custom report / extract custom data from the XML file
1. compute an acceptance status (according to the supplied schema and rules)

The Validator depends on self-defined [scenarios](docs/configurations.md) to configure the whole process.
It creates a [validation report in XML](docs/configurations.md#validators-report), whose content can be controlled by the scenario.

See [architecture](docs/architecture.md) for information about the whole validation process.

## Quick start

Build the executable from source with Go 1.27 or newer, then validate one of the bundled examples:

```sh
git clone https://github.com/Umami-Creative-GmbH/kosit-validator-go.git
cd kosit-validator-go
make build

sample=src/test/resources/examples/simple
mkdir -p target/reports
./validator -s "$sample/scenarios-with-relative-paths.xml" -o target/reports "$sample/input/simple.xml"
```

The report is written to `target/reports`. To deploy, copy the `validator` executable and your validation configuration to the target machine.
The framework schemas and the daemon UI are embedded in the executable.

## Validation configurations

The Validator is just an engine and does not know anything about XML documents and has no own validation rules.
Validation rules and details are defined in [validation scenarios](docs/configurations.md) which are used to fully configure the validation process.
All configurations are self-contained modules which are deployed and developed on their own.

### Example validation configurations

Here are some public validation configurations:

* Validation Configuration for [XRechnung](https://xeinkauf.de/xrechnung/):
  * Source code is available on [GitHub](https://github.com/itplr-kosit/validator-configuration-xrechnung)
  * [Releases](https://github.com/itplr-kosit/validator-configuration-xrechnung/releases) can also be downloaded
* Validation Configuration for [Peppol BIS Billing](https://docs.peppol.eu/poacc/billing/3.0/):
  * Source code is available on [GitHub](https://github.com/itplr-kosit/validator-configuration-bis)
  * [Releases](https://github.com/itplr-kosit/validator-configuration-bis/releases) can also be downloaded
* Validation Configuration for [XGewerbeanzeige](https://xgewerbeanzeige.de/)
  * Source code is available on [GitHub](https://github.com/itplr-kosit/validator-configuration-xgewerbeanzeige)
  * [Releases](https://github.com/itplr-kosit/validator-configuration-xgewerbeanzeige/releases) can also be downloaded

## Usage

The Validator can be used in three different ways:

* as a standalone application running from the command line
* as a library embedded in a Go application
* as a daemon providing an HTTP interface

The [Go guide](docs/go.md) covers all three in detail.

### Command line

```sh
./validator -s <scenario-config-file> [-r <repository-path>] [OPTIONS] [FILE]...
```

Add `-r` if the resources are not located in the directory of the scenario file.
The exit status is the number of rejected documents. On Linux and macOS it wraps at 256, so for larger batches check the printed summary or the reports instead.
Run `./validator --help` for all options.

### Go library

Load a configuration once and reuse it. A validator is safe for concurrent use.

```go
v, err := validator.Load(validator.Config{Scenarios: "path/to/scenarios.xml"})
if err != nil {
    log.Fatal(err)
}
result, err := v.CheckFile("invoice.xml")
if err != nil {
    log.Fatal(err)
}
fmt.Println(result.IsAcceptable(), result.Recommendation)
```

The module path is still the upstream path `github.com/itplr-kosit/validator`.
To import this port, add a `replace` directive that points to your local checkout, as shown in [Embed the library](docs/go.md#embed-the-library).

### Daemon mode

Start the Validator as an HTTP server with the `-D` option:

```sh
./validator -s <scenario-config-file> -D -H localhost -P 8080
```

Then send one XML document per request:

```sh
curl -i -H 'Content-Type: application/xml' --data-binary @invoice.xml http://localhost:8080/invoice.xml
```

The server responds with 200 for accepted documents, 406 for rejected ones and 422 for processing failures with a report.
It has no built-in authentication. See [HTTP service](docs/go.md#http-service) for the endpoints, options and deployment advice.

## Compatibility and performance

With the XRechnung 3.0.2 configuration, the Go port matched the official Java Validator 1.6.3 on decisions, fired rules, messages and severity levels for all 298 test documents.
In the same comparison on one host, measured with 16 clients and accepted invoices only:

| | Go | Java 1.6.3 |
| --- | ---: | ---: |
| Throughput, new connection per invoice | 498.3 invoices/s | 331.4 invoices/s |
| Throughput, persistent connections | 509.1 invoices/s | 202.5 invoices/s |
| Startup until ready | 0.38 s | 9.22 s |
| Median peak memory | 220 MiB | 1,980 MiB |

See the [full comparison](benchmarks/three-way/README.md) for the method and all results.
These results do not establish compatibility with every custom scenario. The engine targets XML 1.0 and XSD 1.0, and JVM extension functions are not supported.
Read the [known limits](benchmarks/README.md#limits) before you migrate.

## Development

| Command | Purpose |
| --- | --- |
| `make build` | Build the `validator` executable |
| `make test` | Run `go vet` and the tests |
| `make race` | Run the tests with the race detector |
| `make bench` | Run the Go benchmarks |
| `make compare JAR=<path>` | Compare the output with the Java standalone JAR |

### Java sources

The original Java implementation and its Maven build remain in this repository. You do not need them to build or run the Go validator.
The Go build does embed the schemas and daemon UI stored under `src/main`, and the Go tests use the examples under `src/test/resources`, so keep those directories.

The [CLI](docs/cli.md), [API](docs/api.md), [daemon](docs/daemon.md) and [contribution](docs/contribute.md) pages still describe the Java implementation.
For Java releases and Maven coordinates, see the [upstream project](https://github.com/itplr-kosit/validator).

## Authors & Acknowledgements

The original Validator is developed by the [Koordinierungsstelle für IT-Standards (KoSIT)](https://xeinkauf.de/).
We are thankful to numerous third-party [contributors](https://github.com/itplr-kosit/validator/graphs/contributors).

## License

The Validator is licensed under the [Apache 2.0 license](https://www.apache.org/licenses/LICENSE-2.0).
See [NOTICE](NOTICE) for attributions.
