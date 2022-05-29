As of 29 May 2022, some websites (e.g., Twitter) that use TLS 1.3 start to require post-handshake authentication for HTTP/1.1 clients. This means that you-get will not work for Twitter if running on a Python version older than 3.7.4, as the support for TLS 1.3 PHA is enabled only in later versions ([[1]](https://github.com/urllib3/urllib3/issues/1634), [[2]](https://github.com/python/cpython/commit/d1bd6e79da1ee56dc1b902d804216ffd267399db)).

Due to this reason, you-get will drop support for Python <=3.7 in the forthcoming future.
