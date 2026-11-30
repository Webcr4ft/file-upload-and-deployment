# Publishing Your Website

A beginner-friendly guide to getting your website online once you've finished writing the code and organizing your files.

## Overview

| | |
|---|---|
| **Prerequisites** | Basic familiarity with your computer's operating system, the basic software you'll use to build a website, and file systems. |

### Learning Outcomes

- Understand the basic tools and concepts involved in publishing a website: hosting, domains, and FTP programs.
- Know what alternative hosting options are available, such as GitHub and CodePen.
- Publish a website using GitHub Pages.
- Understand hosting, how to purchase it, and how to put a website online.
- Learn how to register a domain.

## Table of Contents

- [What are the options?](#what-are-the-options)
- [Getting hosting and a domain name](#getting-hosting-and-a-domain-name)
- [Publishing to your server](#publishing-to-your-server)
  - [(S)FTP](#sftp)
  - [Rsync](#rsync)
- [Using a web-based IDE such as CodePen](#using-a-web-based-ide-such-as-codepen)
- [Using an online publishing tool](#using-an-online-publishing-tool)
- [Recommended approach: GitHub Pages](#recommended-approach-github-pages)

---

## What are the options?

Publishing a website is a complex topic because there are many ways to go about it. The three most common approaches are:

1. **Getting hosting and a domain name** (low cost for small projects)
2. **Using a web-based IDE** (free for basic sites)
3. **Using an online publishing tool** (free for basic sites)

---

## Getting hosting and a domain name

To have more control over content and website appearance, most professionals and businesses buy web hosting and a domain name.

### Web hosting

Web hosting is rented file space on a hosting company's web server. You put your website files on the server, and the server provides the content to your visitors. Some hosting services are free for basic static file hosting, while others cost a small amount per month (say $5–10).

### Domain name

A domain name is the unique web address where people find your website, such as `https://www.mozilla.org` or `https://www.bbc.co.uk`. You can rent a domain name for as many years as you want from a domain registrar. It usually costs **$5–15 per year**, depending on:

- **Top-level domain (TLD) registry:** TLDs like `.com`, `.org`, and `.io` are managed by different registries that set fees for registrars. Some countries use registry fees as a revenue stream and set high prices, and popular TLDs like `.io` and `.ai` can be much more expensive than standard `.com`.
- **Registrar markup:** The same TLD may cost more at different registrars depending on supply and demand, and "premium" names (especially short ones like `ai.com`) can be more expensive.
- **Associated services:** Some registrars offer a promotional first-year price that rises on renewal, or provide extras such as email services.

### Linking your domain to your hosting

If you get your hosting and domain from the same company, they may be linked automatically. If you use separate companies, or want to change hosting, you need to point the domain at the correct server so visitors see your site.

Your hosting provider gives you a web address, either a public IP address or a subdomain of theirs (for example `my-app.pages.dev` or `my-app.github.io`). You then configure your DNS records to add an **A record** or a **CNAME record**.

### Tips for finding hosting and domains

> This guide does not promote specific commercial hosting companies or domain registrars.

- Search for "web hosting" and "domain names" to find providers. All registrars let you check whether a domain name is available.
- Your home or office internet service provider may offer limited hosting for a small website. The feature set will be limited, but it may be perfect for first experiments.
- Free services such as **Neocities**, **Google Sites**, and **WordPress** are also available. They can be limited in scope, but they're good enough for initial experiments.

---

## Publishing to your server

Companies use various mechanisms to transfer static files to their web servers. Typical options include:

- Using an (S)FTP client
- Using Rsync
- Keeping your source code in a GitHub repo and granting the hosting company access so they can fetch the source, build it if necessary, and publish it

### (S)FTP

Every operating system includes an (S)FTP client as part of its file manager (Windows Explorer, Nautilus on Linux, and the Mac Finder). However, people often choose dedicated clients because they display local and remote directories side by side and store server passwords.

Reliable, free options include:

- [FileZilla](https://filezilla-project.org/) (all platforms)
- [WinSCP](https://winscp.net/) (Windows)
- [Cyberduck](https://cyberduck.io/) (Mac or Windows)

Your hosting provider will typically give you connection details like these:

```text
SFTP server: sftp://demozilla.examplehostingprovider.net
Username:    demozilla
Password:    quickbrownfox
Port:        5548
To publish on the web, put your files into the Public/htdocs directory.
```

See your client's documentation for where to enter this information.

Once connected, clients show either a one-pane view of the remote filesystem, or a two-pane view with the remote filesystem on one side and your local one on the other. Either way, you generally drag and drop your local site files onto the remote view. For static files, the default location is usually `Public/htdocs`.

### Rsync

Rsync is a local-to-remote file synchronizing tool. It's considered more advanced than (S)FTP because it's typically used on the command line, although GUI clients exist, such as Acrosync (Windows and macOS) and Grsync (all platforms).

A basic command looks like this:

```bash
rsync [-options] -e "ssh [SSH DETAILS GO HERE]" SOURCE user@x.x.x.x:DESTINATION
```

| Part | Meaning |
|---|---|
| `-options` | A dash followed by one or more letters, for example `-v` for verbose output and `-b` to make backups. See the rsync man page ("Options summary") for the full list. |
| `-e "ssh [SSH DETAILS GO HERE]"` | SSH details to provide a secure connection. |
| `SOURCE` | Path to the local file or directory you want to copy from. |
| `user@` | The user credentials on the remote server you're copying to. |
| `x.x.x.x` | The IP address of the remote server. |
| `DESTINATION` | Path on the remote server where the files or directory should go. |

Your hosting provider supplies these details.

**Further reading:**

- [How to Use Rsync to Copy/Sync Files Between Servers](https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories)
- [How To Copy Files With Rsync Over SSH](https://www.digitalocean.com/community/tutorials/how-to-copy-files-with-rsync-over-ssh)

---

## Using a web-based IDE such as CodePen

Several web apps emulate a website development environment: you write HTML, CSS, and JavaScript, and the result is rendered in an output pane. These tools are:

- Easy to use and great for learning
- Good for sharing code, such as a technique or a debugging question for colleagues
- Free for basic features
- Hosted at a unique web address

The trade-off is that features are limited, and these apps often don't provide hosting space for assets like images.

Try a few to find which works best for you:

- Scrimba (MDN learning partner)
- [JSFiddle](https://jsfiddle.net/)
- [JSBin](https://jsbin.com/)
- [CodePen](https://codepen.io/)

---

## Using an online publishing tool

- **[GitHub](https://github.com/)** is a "social coding" site that lets you upload code repositories for storage in the Git version control system. You can collaborate on projects, and the system is open source by default, so anyone can find, use, learn from, and improve your code. Its **GitHub Pages** feature exposes your website code live on the web.
- **[Netlify](https://www.netlify.com/)** is a web hosting platform that hosts static websites directly from your GitHub repository. It also offers deployment previews, serverless functions, and form handling.

These options are generally free with a limited feature set.

---

## Recommended approach: GitHub Pages

If you're just getting started, GitHub Pages is recommended for its ease of use.

1. **Sign up** for a [GitHub](https://github.com/) account if you don't already have one.
2. **Create a repository** to store your site (see GitHub's guide, "Creating a repository for your site").
3. **Upload your site files** to the new repository using the GitHub UI (see "Adding a file to a repository on GitHub").
4. **Enable GitHub Pages** so the repository publishes its contents (see "Publishing from a branch").
5. After a short while, you should see a message like:

   ```text
   Your site is live at https://username.github.io/repositoryname/
   ```

   For example, if your GitHub username is `bobsmith` and your repository is `my-first-website`, your site will be at `https://bobsmith.github.io/my-first-website/`. A **Visit site** button will appear that you can click to view it.

> **Note:** If you have your own domain and want it to point to a GitHub Pages site, see GitHub's guide, "Configure a custom domain for your GitHub Pages site."

---

## Further Reading

- GitHub Docs: Creating a repository for your site
- GitHub Docs: Adding a file to a repository
- GitHub Docs: Publishing from a branch
- GitHub Docs: Configuring a custom domain for GitHub Pages
