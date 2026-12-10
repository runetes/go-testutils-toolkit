# go-testutils-toolkit

Helpers for the setup that Go tests repeat: self-signed TLS certificates, files on an [`afero`](https://github.com/spf13/afero) filesystem, faked HTTP responses and opt-in integration tests. Assertions follow the `testify` style.

Maturity: Experimental ([what that means](https://runetes.dev/#maturity)).

## Install

You need Go 1.22 or later. There are no external binaries.

```sh
go get github.com/runetes/go-testutils-toolkit@latest
```

There is no tagged release, so this records a pseudo-version of `main`. The package name is `testutils`.

## Use it

```go
package demo_test

import (
	"io"
	"net/http"
	"testing"

	testutils "github.com/runetes/go-testutils-toolkit"
	"github.com/spf13/afero"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

func TestCertificateAndFiles(t *testing.T) {
	fs := afero.NewMemMapFs()
	testutils.NewSelfSignedCertificate(t, fs, "/certs", "localhost")
	testutils.RequireFileExists(t, fs, "/certs/tls.crt")
	testutils.RequireFileExists(t, fs, "/certs/tls.key")

	testutils.EnsureYAMLFileContent(t, fs, "/app.yaml", map[string]int{"replicas": 2})
	testutils.AssertFileContents(t, fs, "/app.yaml", "replicas: 2\n")
}

func TestFakeHTTP(t *testing.T) {
	client := &http.Client{Transport: testutils.RoundTripperFunc(
		func(r *http.Request) (*http.Response, error) {
			return testutils.NewHTTPResponseBuilder().
				WithTB(t).
				WithStatusCode(http.StatusOK).
				WithJsonBody(map[string]string{"name": "jane"}).
				Build(), nil
		},
	)}

	resp, err := client.Get("http://api.example/users/1")
	require.NoError(t, err)
	body, err := io.ReadAll(resp.Body)
	require.NoError(t, err)
	assert.JSONEq(t, `{"name":"jane"}`, string(body))
}

func TestSlowThing(t *testing.T) {
	testutils.IntegrationTest(t) // skips unless RUN_INTEGRATION_TESTS=true
}
```

Run integration tests with `RUN_INTEGRATION_TESTS=true go test ./...`.

## Main functions

| Function | What it does |
| --- | --- |
| `NewSelfSignedCertificate` | Write `tls.crt` and `tls.key` (ECDSA P-521, 180 days, server auth) into a folder. |
| `IntegrationTest` | Skip unless `RUN_INTEGRATION_TESTS` is exactly `true`. |
| `RoundTripperFunc` | Use a function as an `http.RoundTripper`. |
| `NewHTTPResponseBuilder`, `StringBody` | Build an `*http.Response`. Set the status code: it is 0 otherwise. |
| `EnsureFileContent`, `EnsureYAMLFileContent` | Write a file, overwriting it. |
| `AssertFileExists`, `AssertFileContents` | Check a file. `Require...` variants stop the test. |
| `AssertFsFileEquivalent` | Compare mode, size and content of one path on two filesystems. |
| `FakeTest` | Record what your own assertion helpers report. |

## Known limitations

- Certificate names go in the DNS field only, so verification by IP address fails. Set `ServerName: "localhost"` for an `httptest` server. With no host at all the function panics.
- The certificate cannot sign others and has no client authentication usage, so it is not enough for mutual TLS.
- `FakeTest.FailNow` returns, so code after a `require` call keeps running and later errors are not recorded.
- `EnsureFileContent` and `EnsureYAMLFileContent` take `*testing.T`, so benchmarks and fuzz targets cannot call them. On disk, create the parent directory first.
- YAML is written with `gopkg.in/yaml.v3`, which ignores `json` tags: Kubernetes types get wrong field names.
- `AssertFileExists` passes for directories and for stat errors other than "does not exist".
- `AssertFsFileEquivalent` passes when the file is missing from both filesystems.
- The response builder has no method to set other headers. Set them on the built response.

## Documentation

- <https://go-testutils-toolkit.runetes.dev/> (source: [`site/index.html`](site/index.html))
- <https://pkg.go.dev/github.com/runetes/go-testutils-toolkit>

## Develop

```sh
go test ./...
```

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

MIT, see [LICENSE](LICENSE) and [DISCLAIMER.md](DISCLAIMER.md). A community fork of [adevinta/go-testutils-toolkit](https://github.com/adevinta/go-testutils-toolkit), maintained by Runetes.
