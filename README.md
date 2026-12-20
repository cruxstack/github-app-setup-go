# github-app-setup-go

A Go library that creates a GitHub App from a
[manifest](https://docs.github.com/en/apps/sharing-github-apps/registering-a-github-app-from-a-manifest)
through a web installer, stores its credentials, and holds a service back until
its configuration loads.

## Features

- Creates a GitHub App in a few clicks, with preset permissions and events.
- Works the same in long-running HTTP servers and AWS Lambda functions.
- Saves credentials to SSM Parameter Store, a `.env` file or one file each.
- Answers 503 until configuration loads, while the installer stays reachable.
- Reloads configuration on SIGHUP or as soon as the installer saves an app.
- Resolves SSM Parameter Store ARNs in environment variables.
- Works with GitHub Enterprise Server and organization-owned apps.

## How it works

1. The installer serves a page at `/setup` that posts your manifest to GitHub.
2. You name the app and create it on GitHub, which redirects to `/callback`.
3. The installer exchanges the code for the app's ID, private key, webhook
   secret and OAuth credentials, and saves them to the store.
4. The runtime calls your load function again; once it succeeds, the ready
   gate lets all requests through.
5. From the success page you can install the app and disable the installer.
   After that, `/callback` refuses new codes and `/` returns 404.

| Package       | Description                                                |
| ------------- | ---------------------------------------------------------- |
| `ghappsetup`  | Runtime that ties the others together for HTTP and Lambda  |
| `installer`   | HTTP handler for the GitHub App Manifest flow              |
| `configstore` | Storage backends for the app's credentials                 |
| `configwait`  | Retry loop for loading configuration, and the ready gate   |
| `ssmresolver` | Replaces SSM Parameter Store ARNs in environment variables |

## Usage

```bash
go get github.com/cruxstack/github-app-setup-go
```

An HTTP server with the installer:

```go
package main

import (
    "context"
    "errors"
    "log"
    "net/http"
    "os"

    "github.com/cruxstack/github-app-setup-go/ghappsetup"
    "github.com/cruxstack/github-app-setup-go/installer"
)

func main() {
    ctx := context.Background()

    runtime, err := ghappsetup.NewRuntime(ghappsetup.Config{
        LoadFunc:     loadConfig,
        AllowedPaths: []string{"/healthz", "/setup", "/callback", "/"},
    })
    if err != nil {
        log.Fatal(err)
    }

    // Wires in the runtime's store and reload callback.
    setup, err := runtime.InstallerHandler(installer.Config{
        AppDisplayName: "My GitHub App",
        Manifest: installer.Manifest{
            URL: "https://example.com",
            DefaultPerms: map[string]string{
                "contents":      "read",
                "pull_requests": "write",
            },
            DefaultEvents: []string{"pull_request", "push"},
        },
    })
    if err != nil {
        log.Fatal(err)
    }

    mux := http.NewServeMux()
    mux.HandleFunc("/healthz", runtime.HealthHandler())
    mux.HandleFunc("/webhook", handleWebhook)
    for _, path := range []string{"/setup", "/setup/", "/callback", "/"} {
        mux.Handle(path, setup)
    }

    go func() { log.Fatal(http.ListenAndServe(":8080", runtime.Handler(mux))) }()

    if err := runtime.Start(ctx); err != nil {
        log.Fatal(err)
    }
    <-runtime.ListenForReloads(ctx)
}

func loadConfig(ctx context.Context) error {
    if os.Getenv("GITHUB_APP_ID") == "" {
        return errors.New("GITHUB_APP_ID not set")
    }
    return nil
}

func handleWebhook(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK)
}
```

`Start` blocks until `LoadFunc` succeeds, trying 30 times, 2 seconds apart, by
default; set `MaxRetries` and `RetryInterval` to wait longer for someone to
use the installer. `ListenForReloads` then calls `LoadFunc` again on SIGHUP
and after the installer saves an app; `runtime.Reload(ctx)` reloads at once.
A failed reload is logged and the service keeps running.

With no `Store` in its config, the runtime picks one from the environment (see
[Configuration](#configuration)). See [examples/simple](examples/simple) for a
complete app that runs in Docker Compose.

### AWS Lambda

When `AWS_LAMBDA_FUNCTION_NAME` is set, the runtime has no ready gate and tries
5 times, 1 second apart. Call `EnsureLoaded` at the start of each invocation:
it loads once, and after a failure tries again on the next call.

```go
var runtime *ghappsetup.Runtime

func init() {
    runtime, _ = ghappsetup.NewRuntime(ghappsetup.Config{
        LoadFunc: func(ctx context.Context) error {
            // Replace SSM parameter ARNs in the environment with their values.
            if err := ssmresolver.ResolveEnvironmentWithDefaults(ctx); err != nil {
                return err
            }
            return validateConfig()
        },
    })
}

func handler(ctx context.Context, req events.APIGatewayV2HTTPRequest) (events.APIGatewayV2HTTPResponse, error) {
    if err := runtime.EnsureLoaded(ctx); err != nil {
        return events.APIGatewayV2HTTPResponse{StatusCode: 503}, nil
    }
    return handleRequest(ctx, req)
}
```

`ssmresolver` can also resolve with retries, or resolve a single value:

```go
err := ssmresolver.ResolveEnvironmentWithRetry(ctx, ssmresolver.NewRetryConfigFromEnv())

resolver, err := ssmresolver.New(ctx)
value, err := resolver.ResolveValue(ctx, os.Getenv("MY_SECRET"))
```

### App logo

GitHub can't set an app's logo from a manifest and has no API for it. Pass the
logo as `Icon` instead: the installer pages show it with a download link and,
once the app exists, a link to the app's settings, where you upload it under
**Display information**. GitHub takes a PNG, JPEG or GIF of at most 1 MB, and
`installer.New` returns an error for anything else.

```go
//go:embed logo.png
var logo []byte

setup, err := runtime.InstallerHandler(installer.Config{
    Manifest:       manifest,
    AppDisplayName: "My GitHub App",
    Icon:           logo,
})
```

## Configuration

The library reads these environment variables only through the functions
named.

| Variable                       | Description                                          | Default                      | Read by                        |
| ------------------------------ | ---------------------------------------------------- | ---------------------------- | ------------------------------ |
| `STORAGE_MODE`                 | Backend: `envfile`, `files` or `aws-ssm`             | `envfile`                    | `configstore.NewFromEnv`       |
| `STORAGE_DIR`                  | `.env` file path, or directory for `files`           | `./.env`                     | `configstore.NewFromEnv`       |
| `AWS_SSM_PARAMETER_PREFIX`     | Parameter path prefix; required for `aws-ssm`        |                              | `configstore.NewFromEnv`       |
| `AWS_SSM_KMS_KEY_ID`           | KMS key for the parameters                           | AWS managed key              | `configstore.NewFromEnv`       |
| `AWS_SSM_TAGS`                 | JSON object of tags for the parameters               |                              | `configstore.NewFromEnv`       |
| `GITHUB_URL`                   | GitHub base URL, for GitHub Enterprise Server        | `https://github.com`         | `installer.NewConfigFromEnv`   |
| `GITHUB_ORG`                   | Organization to own the app; empty for your account  |                              | `installer.NewConfigFromEnv`   |
| `GITHUB_APP_INSTALLER_ENABLED` | Whether to serve the installer: `true`, `1` or `yes` |                              | `configstore.InstallerEnabled` |
| `CONFIG_WAIT_MAX_RETRIES`      | Attempts to load configuration                       | `30` (`5` in `ssmresolver`)  | `configwait`, `ssmresolver`    |
| `CONFIG_WAIT_RETRY_INTERVAL`   | Time between attempts, such as `2s`                  | `2s` (`1s` in `ssmresolver`) | `configwait`, `ssmresolver`    |

`ghappsetup.NewRuntime` calls `configstore.NewFromEnv` when `Config.Store` is
nil. The `CONFIG_WAIT_*` variables are read by `configwait.NewConfigFromEnv`
and `ssmresolver.NewRetryConfigFromEnv`, not by the runtime, which takes
`MaxRetries` and `RetryInterval` from its config.

## Storage

| Mode      | Constructor                                   | Where credentials go                                                                   |
| --------- | --------------------------------------------- | -------------------------------------------------------------------------------------- |
| `envfile` | `configstore.NewLocalEnvFileStore(path)`      | Lines in a `.env` file, keeping its other lines, and the process environment           |
| `files`   | `configstore.NewLocalFileStore(dir)`          | One file per value in a directory                                                      |
| `aws-ssm` | `configstore.NewAWSSSMStore(prefix, opts...)` | SecureString parameters such as `/my-app/prod/GITHUB_APP_ID`; `WithKMSKey`, `WithTags` |

```go
store, err := configstore.NewAWSSSMStore("/my-app/prod/",
    configstore.WithKMSKey("alias/my-key"),
    configstore.WithTags(map[string]string{"Environment": "production"}),
)
```

Each store saves these values. The `envfile` store writes the private key on
one line, with `\n` for newlines.

| Key                      | File in `files` mode | Description                     |
| ------------------------ | -------------------- | ------------------------------- |
| `GITHUB_APP_ID`          | `app-id`             | The numeric app ID              |
| `GITHUB_APP_SLUG`        | `app-slug`           | The app's URL slug              |
| `GITHUB_APP_HTML_URL`    | `app-html-url`       | URL of the app's page on GitHub |
| `GITHUB_WEBHOOK_SECRET`  | `webhook-secret`     | Webhook signature secret        |
| `GITHUB_CLIENT_ID`       | `client-id`          | OAuth client ID                 |
| `GITHUB_CLIENT_SECRET`   | `client-secret`      | OAuth client secret             |
| `GITHUB_APP_PRIVATE_KEY` | `private-key.pem`    | Private key, PEM                |

Disabling the installer sets `GITHUB_APP_INSTALLER_ENABLED` to `false` in the
`envfile` and `aws-ssm` stores, and writes an `installer-disabled` file in the
`files` store.

## Development

```bash
make test               # unit tests
make test-integration   # installer flow against a mock GitHub over HTTPS
make lint               # golangci-lint, if installed
make help               # every target
```

See [integration/README.md](integration/README.md) for the integration test
scenarios.

## License

Apache-2.0. See [LICENSE](LICENSE).
