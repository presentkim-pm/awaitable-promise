# awaitable-promise

> [!IMPORTANT]
> **This library moved to [await-utils](https://github.com/presentkim-pm/await-utils)** together with
> [await-sleep](https://github.com/presentkim-pm/await-sleep), [await-command](https://github.com/presentkim-pm/await-command)
> and [awaitable-promise](https://github.com/presentkim-pm/awaitable-promise). This repository is archived and gets no
> more updates.

## Moving to await-utils

```sh
composer remove presentkim/awaitable-promise
composer require presentkim/await-utils
```

Then replace the namespace in your code. Class, method and function names are unchanged.

| awaitable-promise | await-utils |
|---|---|
| `kim\present\awaitablepromise\AwaitablePromise` | `kim\present\awaitutils\AwaitablePromise` |

await-utils also adds `AwaitSleep::timeout()` and `AwaitSleep::seconds()`. See its
[README](https://github.com/presentkim-pm/await-utils#readme) and
[changelog](https://github.com/presentkim-pm/await-utils/blob/main/CHANGELOG.md).

The last release of this library (2.0.0) keeps working; its code is still in this repository and on Packagist.

## License

Distributed under the **MIT** License. See [LICENSE](LICENSE) for more information.
