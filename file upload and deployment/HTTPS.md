# HTTP

The **HyperText Transfer Protocol (HTTP)** is the underlying network [protocol](https://developer.mozilla.org/en-US/docs/Glossary/Protocol) that enables transfer of hypermedia documents on the [Web](https://developer.mozilla.org/en-US/docs/Glossary/World_Wide_Web), typically between a browser and a server so that humans can read them. The current version of the HTTP specification is called [HTTP/2](https://developer.mozilla.org/en-US/docs/Glossary/HTTP_2).

## Schemes: `http` vs. `https`

As part of a [URI](https://developer.mozilla.org/en-US/docs/Glossary/URI), the "http" within `http://example.com/` is called a **scheme**.

| Scheme | Example | Transport |
|---|---|---|
| `http` | `http://example.com/` | Typically transported over unencrypted connections using the HTTP protocol |
| `https` | `https://developer.mozilla.org` | Transported using the HTTP protocol, but over a secure [TLS](https://developer.mozilla.org/en-US/docs/Glossary/TLS) channel |

## Key properties

HTTP is:

- **Textual:** all communication is done in plain text.
- **Stateless:** no communication is aware of previous communications.

These properties make it ideal for humans to read documents (websites) on the World Wide Web.

## Other uses

HTTP can also be used as a basis for:

- [REST](https://developer.mozilla.org/en-US/docs/Glossary/REST) web services, from server to server
- `fetch()` requests within websites, to make them more dynamic
