# What is a Web Server?

A beginner-friendly explanation of what web servers are, how they work, and why they are important.

## Overview

| | |
|---|---|
| **Prerequisites** | You should already know how the Internet works, and understand the difference between a web page, a website, a web server, and a search engine. |
| **Objective** | Learn what a web server is and gain a general understanding of how it works. |

## Table of Contents

- [Summary](#summary)
- [Deeper dive](#deeper-dive)
  - [Hosting files](#hosting-files)
  - [Communicating through HTTP](#communicating-through-http)
  - [Static vs. dynamic content](#static-vs-dynamic-content)

---

## Summary

The term **web server** can refer to hardware, software, or both working together.

- **Hardware:** A web server is a computer that stores web server software and a website's component files (for example, HTML documents, images, CSS stylesheets, and JavaScript files). It connects to the Internet and supports physical data interchange with other devices connected to the web.
- **Software:** A web server includes several parts that control how web users access hosted files. At a minimum, this is an **HTTP server**: software that understands URLs (web addresses) and HTTP (the protocol your browser uses to view webpages). An HTTP server can be accessed through the domain names of the websites it stores, and it delivers the content of those websites to the end user's device.

At the most basic level, whenever a browser needs a file hosted on a web server:

1. The browser requests the file via HTTP.
2. The request reaches the correct (hardware) web server.
3. The (software) HTTP server accepts the request, finds the requested document, and sends it back to the browser, also through HTTP.
4. If the server doesn't find the requested document, it returns a **404** response instead.

```text
Browser (client)  --- HTTP request --->  Web server
Browser (client)  <-- HTTP response ---  Web server
```

To publish a website, you need either a static or a dynamic web server.

### Static web server

A static web server, or stack, consists of a computer (hardware) with an HTTP server (software). It is called "static" because the server sends its hosted files **as-is** to your browser.

### Dynamic web server

A dynamic web server consists of a static web server plus extra software, most commonly an **application server** and a **database**. It is called "dynamic" because the application server updates the hosted files before sending content to your browser via the HTTP server.

For example, to produce the final webpages you see in the browser, the application server might fill an HTML template with content from a database. Sites like MDN or Wikipedia have thousands of webpages, but they are typically composed of only a few HTML templates and a giant database, rather than thousands of static HTML documents. This setup makes the content easier to maintain and deliver.

---

## Deeper dive

To fetch a webpage, your browser sends a request to the web server, which searches for the requested file in its own storage space. Upon finding the file, the server reads it, processes it as needed, and sends it to the browser. Here are those steps in more detail.

### Hosting files

First, a web server has to store the website's files: all HTML documents and their related assets, including images, CSS stylesheets, JavaScript files, fonts, and video.

Technically, you could host all those files on your own computer, but it's far more convenient to use a dedicated web server because:

- It is typically more available (up and running).
- Excluding downtime and system troubles, it is always connected to the Internet.
- It can have the same IP address all the time, known as a **dedicated IP address**. (Not all ISPs provide a fixed IP address for home lines.)
- It is typically maintained by a third party.

For all these reasons, finding a good hosting provider is a key part of building your website. Examine the various services companies offer and choose one that fits your needs and budget. See *Getting hosting and a domain name* for more details.

Once you have a web hosting service, you must upload your files to your web server. See *Publishing your website > Publishing to your server*.

### Communicating through HTTP

Second, a web server provides support for **HTTP** (Hypertext Transfer Protocol). As its name implies, HTTP specifies how to transfer hypertext (linked web documents) between two computers.

A **protocol** is a set of rules for communication between two computers. HTTP is a textual, stateless protocol:

- **Textual:** All commands are plain-text and human-readable.
- **Stateless:** Neither the server nor the client remembers previous communications. For example, relying on HTTP alone, a server can't remember a password you typed or your progress on an incomplete transaction. You need an application server for tasks like that.

HTTP provides clear rules for how a client and server communicate. A few things to keep in mind:

- Clients make HTTP requests to servers, and servers respond to them.
- When requesting a file via HTTP, clients must provide the file's URL.
- The web server must answer every HTTP request, at least with an error message.

On a web server, the HTTP server is responsible for processing and answering incoming requests:

1. Upon receiving a request, the HTTP server checks whether the requested URL matches an existing file.
2. If so, the web server sends the file content back to the browser.
3. If not, the server checks whether it should generate a file dynamically for the request (see [Static vs. dynamic content](#static-vs-dynamic-content)).
4. If neither is possible, the web server returns an error message to the browser, most commonly **404 Not Found**.

The 404 error is so common that some web designers devote considerable time and effort to designing 404 error pages.

### Static vs. dynamic content

Roughly speaking, a server can serve either static or dynamic content.

| | Static | Dynamic |
|---|---|---|
| **Meaning** | Served as-is | Processed, or generated on the fly from a database |
| **Setup** | Easiest to set up | More complex technical stack |
| **Flexibility** | Less flexible | More flexible |
| **Difficulty** | Best for a first site | Dramatically more challenging to build |

It is impossible to suggest a single off-the-shelf application server that is right for every use case. Some application servers are designed to host and manage blogs, wikis, or e-commerce solutions, while others are more generic. If you're building a dynamic website, take the time to research your requirements and find the technology that best fits your needs.

Most website developers won't need to create an application server from scratch, because there are so many off-the-shelf solutions, many of which are highly configurable. If you do need to create your own server, you will probably want to use a server framework, leveraging its existing code and libraries and extending only the parts you need. Only a relatively small number of developers should need to build a server completely from scratch, for example to meet tight resource constraints on an embedded system.

If you'd like to experiment with building a server, see the *Server-side website programming* learning pathway.
