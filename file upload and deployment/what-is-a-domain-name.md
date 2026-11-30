# What is a Domain Name?

Learn what domain names are, how they work, and why they are important.

## Overview

| | |
|---|---|
| **Prerequisites** | You need to know how the Internet works and understand what URLs are. |
| **Objective** | Learn what domain names are, how they work, and why they are important. |

## Table of Contents

- [Summary](#summary)
- [Deeper dive](#deeper-dive)
  - [Structure of domain names](#structure-of-domain-names)
  - [Buying a domain name](#buying-a-domain-name)
  - [DNS refreshing](#dns-refreshing)
  - [How does a DNS request work?](#how-does-a-dns-request-work)

---

## Summary

Domain names are a key part of the Internet infrastructure. They provide a human-readable address for any web server available on the Internet.

Any Internet-connected computer can be reached through a public IP address, either an IPv4 address (for example, `192.0.2.172`) or an IPv6 address (for example, `2001:db8:8b73:0000:0000:8a2e:0370:1337`).

Computers handle such addresses easily, but people have a hard time finding out who is running the server or what service the website offers. IP addresses are hard to remember and might change over time.

To solve all those problems, we use human-readable addresses called **domain names**.

---

## Deeper dive

### Structure of domain names

A domain name has a simple structure made of several parts (it might be one part only, two, three…), separated by dots and read from right to left.

```text
developer . mozilla . org
subdomain   label     TLD
            (SLD)
```

Each of those parts provides specific information about the whole domain name.

#### TLD (Top-Level Domain)

TLDs tell users the general purpose of the service behind the domain name. The most generic TLDs (`.com`, `.org`, `.net`) don't require web services to meet any particular criteria, but some TLDs enforce stricter policies so it is clearer what their purpose is. For example:

- **Local TLDs** such as `.us`, `.fr`, or `.se` can require the service to be provided in a given language or hosted in a certain country. They are supposed to indicate a resource in a particular language or country.
- TLDs containing `.gov` are only allowed to be used by government departments.
- The `.edu` TLD is only for use by educational and academic institutions.

TLDs can contain special as well as Latin characters. A TLD's maximum length is 63 characters, although most are around 2–3.

The full list of TLDs is maintained by ICANN.

#### Label (or component)

The labels are what follow the TLD. A label is a case-insensitive character sequence anywhere from one to sixty-three characters in length, containing only:

- the letters `A` through `Z`
- digits `0` through `9`
- the `-` character (which may not be the first or last character in the label)

`a`, `97`, and `hello-strange-person-16-how-are-you` are all examples of valid labels.

The label located right before the TLD is also called a **Secondary Level Domain (SLD)**.

A domain name can have many labels (or components). It is not mandatory or necessary to have 3 labels to form a domain name. For instance, `informatics.ed.ac.uk` is a valid domain name. For any domain you control (for example, `mozilla.org`), you can create "subdomains" with different content located at each, like `developer.mozilla.org`, `support.mozilla.org`, or `bugzilla.mozilla.org`.

---

### Buying a domain name

#### Who owns a domain name?

You cannot "buy a domain name". This is so that unused domain names eventually become available to be used again by someone else. If every domain name was bought, the web would quickly fill up with unused domain names that were locked and couldn't be used by anyone.

Instead, you pay for the right to use a domain name for one or more years. You can renew your right, and your renewal has priority over other people's applications. But you never own the domain name.

Companies called **registrars** use domain name registries to keep track of technical and administrative information connecting you to your domain name.

> **Note:** For some domain names, it might not be a registrar that is in charge of keeping track. For instance, every domain name under `.fire` is managed by Amazon.

#### Finding an available domain name

To find out whether a given domain name is available:

1. Go to a domain name registrar's website. Most of them provide a "whois" service that tells you whether a domain name is available.
2. Alternatively, if you use a system with a built-in shell, type a `whois` command into it, as shown here for `mozilla.org`:

   ```bash
   whois mozilla.org
   ```

   This will output the following:

   ```text
   Domain Name:MOZILLA.ORG
   Domain ID: D1409563-LROR
   Creation Date: 1998-01-24T05:00:00Z
   Updated Date: 2013-12-08T01:16:57Z
   Registry Expiry Date: 2015-01-23T05:00:00Z
   Sponsoring Registrar:MarkMonitor Inc. (R37-LROR)
   Sponsoring Registrar IANA ID: 292
   WHOIS Server:
   Referral URL:
   Domain Status: clientDeleteProhibited
   Domain Status: clientTransferProhibited
   Domain Status: clientUpdateProhibited
   Registrant ID:mmr-33684
   Registrant Name:DNS Admin
   Registrant Organization:Mozilla Foundation
   Registrant Street: 650 Castro St Ste 300
   Registrant City:Mountain View
   Registrant State/Province:CA
   Registrant Postal Code:94041
   Registrant Country:US
   Registrant Phone:+1.6509030800
   ```

   As you can see, `mozilla.org` can't be registered because the Mozilla Foundation has already registered it.

3. On the other hand, let's see if `afunkydomainname.org` is available:

   ```bash
   whois afunkydomainname.org
   ```

   This will output the following (at the time of writing):

   ```text
   NOT FOUND
   ```

   As you can see, the domain does not exist in the whois database, so we could ask to register it. Good to know!

#### Getting a domain name

The process is quite straightforward:

1. Go to a registrar's website.
2. Usually there is a prominent "Get a domain name" call to action. Click on it.
3. Fill out the form with all required details. Make sure, especially, that you have not misspelled your desired domain name. Once it's paid for, it's too late!
4. The registrar will let you know when the domain name is properly registered. Within a few hours, all DNS servers will have received your DNS information.

> **Note:** In this process the registrar asks you for your real-world address. Make sure you fill it in properly, since in some countries registrars may be forced to close the domain if they cannot provide a valid address.

---

### DNS refreshing

DNS databases are stored on every DNS server worldwide, and all these servers refer to a few special servers called **authoritative name servers** or **top-level DNS servers**. These are like the boss servers that manage the system.

Whenever your registrar creates or updates any information for a given domain, the information must be refreshed in every DNS database. Each DNS server that knows about a given domain stores the information for some time before it is automatically invalidated and then refreshed (the DNS server queries an authoritative server and fetches the updated information from it). Thus, it takes some time for DNS servers that know about this domain name to get the up-to-date information.

---

### How does a DNS request work?

When you want to display a webpage in your browser, it's easier to type a domain name than an IP address. Here is the process:

1. Type `mozilla.org` in your browser's location bar.
2. Your browser asks your computer if it already recognizes the IP address identified by this domain name (using a local DNS cache). If it does, the name is translated to the IP address and the browser negotiates contents with the web server. End of story.
3. If your computer does not know which IP is behind the `mozilla.org` name, it goes on to ask a DNS server, whose job is precisely to tell your computer which IP address matches each registered domain name.
4. Now that the computer knows the requested IP address, your browser can negotiate contents with the web server.

```text
Browser --> local DNS cache --(miss)--> DNS server --> IP address --> Web server
```



# Glossary

Short definitions of key web terms.

## Contents

- [World Wide Web](#world-wide-web)
- [Transport Layer Security (TLS)](#transport-layer-security-tls)
- [URI](#uri)
- [REST](#rest)
- [fetch()](#fetch)
- [ISP](#isp)
- [404 Not Found](#404-not-found)
- [FTP](#ftp)
- [Rsync](#rsync)

---

## World Wide Web

The **World Wide Web** (commonly referred to as WWW, W3, or the Web) is a system of interconnected public webpages accessible through the [Internet](https://developer.mozilla.org/en-US/docs/Glossary/Internet). The Web is not the same as the Internet: the Web is one of many applications built on top of the Internet.

Tim Berners-Lee proposed the architecture of what became known as the World Wide Web. He created the first web [server](https://developer.mozilla.org/en-US/docs/Glossary/Server), web [browser](https://developer.mozilla.org/en-US/docs/Glossary/Browser), and webpage on his computer at the CERN physics research lab in 1990. In 1991, he announced his creation on the `alt.hypertext` newsgroup, marking the moment the Web was first made public.

The system we know today as "the Web" consists of several components:

- The [HTTP](https://developer.mozilla.org/en-US/docs/Glossary/HTTP) protocol governs data transfer between a server and a client.
- To access a Web component, a client supplies a unique universal identifier, called a [URL](https://developer.mozilla.org/en-US/docs/Glossary/URL) (uniform resource locator) or [URI](https://developer.mozilla.org/en-US/docs/Glossary/URI) (uniform resource identifier), formally called Universal Document Identifier (UDI).
- [HTML](https://developer.mozilla.org/en-US/docs/Glossary/HTML) (hypertext markup language) is the most common format for publishing web documents.

Linking, or connecting resources through [hyperlinks](https://developer.mozilla.org/en-US/docs/Glossary/Hyperlink), is a defining concept of the Web, aiding its identity as a collection of connected documents.

Soon after inventing the Web, Tim Berners-Lee founded the [W3C](https://developer.mozilla.org/en-US/docs/Glossary/W3C) (World Wide Web Consortium) to standardize and develop the Web further. This consortium consists of core Web interest groups, such as web browser developers, government entities, researchers, and universities. Its mission includes education and outreach.

---

## Transport Layer Security (TLS)

**Transport Layer Security (TLS)**, formerly known as [Secure Sockets Layer (SSL)](https://developer.mozilla.org/en-US/docs/Glossary/SSL), is a [protocol](https://developer.mozilla.org/en-US/docs/Glossary/Protocol) used by applications to communicate securely across a network, preventing tampering with and eavesdropping on email, web browsing, messaging, and other protocols.

Both TLS and SSL are client/server protocols that ensure communication privacy by using cryptographic protocols to provide security over a network. When a server and client communicate using TLS, it ensures that no third party can eavesdrop or tamper with any message.

All modern browsers support the TLS protocol, requiring the server to provide a valid [digital certificate](https://developer.mozilla.org/en-US/docs/Glossary/Digital_certificate) confirming its identity in order to establish a secure connection. It is possible for both the client and server to mutually authenticate each other, if both parties provide their own individual digital certificates.

---

## URI

A **URI** (Uniform Resource Identifier) is a string that refers to a resource.

The most common are [URLs](https://developer.mozilla.org/en-US/docs/Glossary/URL), which identify the resource by giving its location on the Web. [URNs](https://developer.mozilla.org/en-US/docs/Glossary/URN), by contrast, refer to a resource by a name, in a given namespace, such as the ISBN of a book.

---

## REST

**REST** (Representational State Transfer) refers to a group of software architecture design constraints that bring about efficient, reliable, and scalable distributed systems.

The basic idea of REST is that a resource, for example a document, is transferred via well-recognized, language-agnostic, and reliably standardized client/server interactions. Services are deemed RESTful when they adhere to these constraints.

HTTP APIs in general are sometimes colloquially referred to as RESTful APIs, RESTful services, or REST services, although they don't necessarily adhere to all REST constraints. Beginners can assume a REST API means an HTTP service that can be called using standard web libraries and tools.

---

## fetch()

> **Baseline: widely available.** This feature is well established and works across many devices and browser versions. It has been available across browsers since March 2017. Some parts of this feature may have varying levels of support. See the [full compatibility table](https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch#browser_compatibility).

The `fetch()` method of the `Window` interface starts the process of fetching a resource from the network, returning a promise that is fulfilled once the response is available. The promise resolves to the `Response` object representing the response to your request.

A `fetch()` promise only rejects when the request fails, for example because of a badly formed request URL or a network error. It does **not** reject if the server responds with HTTP status codes that indicate errors (`404`, `504`, etc.). Instead, a `then()` handler must check the `Response.ok` and/or `Response.status` properties.

The `fetch()` method is controlled by the `connect-src` directive of [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy) rather than the directive of the resources it's retrieving.

---

## ISP

An **ISP** (Internet Service Provider) sells Internet access, and sometimes email, web hosting, and voice over IP. Service is provided either by a dial-up connection over a phone line (formerly more common) or through a broadband connection such as a cable modem or DSL service.

---

## 404 Not Found

The HTTP `404 Not Found` [client error response](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status#client_error_responses) status code indicates that the server cannot find the requested resource. Links that lead to a 404 page are often called broken or dead links and can be subject to [link rot](https://en.wikipedia.org/wiki/Link_rot).

A 404 status code only indicates that the resource is missing, without indicating whether this is temporary or permanent. If a resource is permanently removed, servers should send the `410 Gone` status instead.

404 errors on a website can lead to a poor user experience for your visitors, so the number of broken links (internal and external) should be minimized to prevent frustration for readers. Common causes of 404 responses are mistyped URLs or pages that are moved or deleted without redirection. For more information, see the [Redirections in HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Redirections) guide.

### Status

```http
404 Not Found
```

### Examples

#### Page not found

Fetching a non-existent page may look like the following request:

```http
GET /my-deleted-blog-post HTTP/1.1
Host: example.com
```

The server returns a response similar to this:

```http
HTTP/1.1 404 Not Found
Age: 249970
Cache-Control: max-age=604800
Content-Type: text/html; charset=UTF-8
Date: Fri, 28 Jun 2024 11:40:58 GMT
Expires: Fri, 05 Jul 2024 11:40:58 GMT
Last-Modified: Tue, 25 Jun 2024 14:14:48 GMT
Server: ECAcc (nyd/D13E)
Vary: Accept-Encoding
X-Cache: 404-HIT
Content-Length: 1256

<!doctype html>
<head>
    <title>404 not found</title>
    ...
```

#### Custom error page in Apache

For the Apache server, you can specify a path to a custom 404 page in a `.htaccess` file. The example below uses `notfound.html` as the page to show visitors on 404s, although a common approach is to name the file `404.html` or `404.php` (depending on the server-side technology) at the top level of the server:

```apacheconf
ErrorDocument 404 /notfound.html
```

> **Note:** Custom 404 page design is a good thing in moderation. Feel free to make your 404 page humorous and human, but don't confuse your visitors as to why they are seeing something unexpected.

For an example of a custom 404 page, see the [KonMari 404 page](https://konmari.com/404).

---

## FTP

**FTP** (File Transfer Protocol) is an insecure [protocol](https://developer.mozilla.org/en-US/docs/Glossary/Protocol) for transferring files from one [host](https://developer.mozilla.org/en-US/docs/Glossary/Host) to another over the Internet.

For many years it was the de facto standard way of transferring files, but as it is inherently insecure, it is no longer supported by many hosting accounts. Instead you should use SFTP (a secure, encrypted version of FTP) or another secure method for transferring files, such as Rsync over SSH.

---

## Rsync

[Rsync](https://rsync.samba.org/) is an open-source file synchronizing tool that provides incremental file transfer. It can be used over insecure and secure transports (like SSH). It is available on most Unix-based systems (such as macOS and Linux) and Windows. There are also GUI-based tools that use rsync, for example [Acrosync](https://acrosync.com/mac.html).

A basic command looks like this:

```bash
rsync [-options] SOURCE user@x.x.x.x:DESTINATION
```

| Part | Meaning |
|---|---|
| `-options` | A dash followed by one or more letters, for example `-v` for verbose error messages and `-b` to make backups. See the full list at the [rsync man page](https://linux.die.net/man/1/rsync) (search for "Options summary"). |
| `SOURCE` | The path to the local file or directory that you want to copy or synchronize. |
| `user@` | The credentials of the user on the remote server you want to copy files over to. |
| `x.x.x.x` | The IP address of the remote server. |
| `DESTINATION` | The path to the location you want to copy your directory or files to on the remote server. |

You can also make a connection over SSH using the `-e` option:

```bash
rsync [-options] -e "ssh [SSH DETAILS GO HERE]" SOURCE user@x.x.x.x:DESTINATION
```

There are numerous examples on the Internet, including those at the [official website](https://rsync.samba.org/examples.html) and the [Wikipedia entry](https://en.wikipedia.org/wiki/Rsync#Examples) for rsync.
