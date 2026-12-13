---
title: "How Email Actually Works Under the Hood"
layout: post
tags:
  - email
  - networking
  - protocols
  - privacy
  - web-development
description: "A practical look at email clients and servers, MIME and HTML rendering, tracking pixels, threaded replies, and the standards that keep incompatible inboxes talking."
---

Email feels deceptively simple. You write a message, press send, and a few seconds later it appears in someone else's inbox, grouped into a conversation with formatting and images intact.

Behind that familiar interface is a patchwork of decades-old open standards, privacy controls, and unusual rendering behavior. Here is how email actually fits together.

## 1. Email has a client/server split

The two halves of email are the **client** and the **server**:

- The **client** is the application you use: Gmail, Apple Mail, Outlook, Thunderbird, or an application you build yourself.
- The **server** accepts, stores, routes, and relays the messages.

### What the email client does

An email client manages interaction, local state, synchronization, and safe display:

- **Protocol or API layer:** Clients receive mail through IMAP or POP3 and send it through SMTP. Providers can also expose APIs such as Gmail API or Microsoft Graph.
- **Authentication and encryption:** Clients authenticate users and protect connections with TLS and, increasingly, OAuth 2.0.
- **MIME parsing:** Raw email is a MIME message. The client decodes text parts, character encodings, attachments, and HTML.
- **Local state and synchronization:** It caches messages and metadata for search and offline use, then synchronizes flags and folder changes with the server.

### What the email server does

The server performs routing and mailbox operations:

1. Your outgoing server receives the message over SMTP.
2. It reads the recipient domain and looks up its MX records in DNS.
3. It connects to an accepting server and sends the message.
4. If the recipient server is unavailable, the sender queues the message and retries for a configured period.
5. The incoming server stores the message and applies spam, malware, and sender-authentication checks.

Sender authentication commonly combines SPF, DKIM, and DMARC. These mechanisms help receiving systems decide whether a message really came through infrastructure authorized by the domain it claims to represent.

| Responsibility | Email client | Email server |
| --- | --- | --- |
| Sending | Hands the message to an outgoing server | Finds the recipient server and relays the message |
| Receiving | Fetches and caches messages | Accepts and stores messages in mailboxes |
| Display | Renders HTML and threads conversations | Stores and transmits the raw MIME payload |
| Security | Sanitizes HTML and manages authentication | Applies SPF, DKIM, DMARC, spam, and malware checks |

The client and server protocols are defined in specifications maintained by the IETF. [SMTP](https://datatracker.ietf.org/doc/html/rfc5321), [message headers](https://datatracker.ietf.org/doc/html/rfc5322), [MIME](https://datatracker.ietf.org/doc/html/rfc2045), and [IMAP](https://datatracker.ietf.org/doc/html/rfc9051) are all public standards.

## 2. Why JavaScript is banned from normal email

A MIME message can contain HTML. That HTML can contain a script tag or event handler, just like a web page. Modern email clients do not execute JavaScript in ordinary message HTML and should sanitize or restrict the content before rendering it.

This is especially important for webmail and Electron applications. Rendering raw email HTML without a robust sanitizer can lead to cross-site scripting: an attacker might steal session data, expose other mail, or trigger actions in the user's account.

The risk is not only theoretical. Early web and desktop mail clients had a difficult relationship with active content. Script-capable Outlook and Outlook Express email were abused by viruses and worms in the late 1990s and early 2000s. A preview or message view could execute a script instead of requiring a separate application action.

Email filtering eventually converged on a stricter model: render a reduced, sandbox-like subset of HTML and CSS, remove active content, and disallow network and script behavior unless the client explicitly provides a controlled capability.

One limited exception is **AMP for Email**. Gmail and other supporting providers allow approved AMP components for interactions such as an RSVP or live form. AMP still does not give senders arbitrary JavaScript: it uses restricted components and a sandboxed execution model. [Google's AMP for Email documentation](https://developers.google.com/gmail/ampemail) provides the supported components and security model.

## 3. External images are also a network request

An attached image travels inside the MIME message. A newsletter is more likely to use HTML like this:

```html
<img src="https://images.example.com/banner.jpg" alt="Newsletter banner">
```

The browser or mail client fetches that URL separately. Senders prefer external images because they avoid adding large image payloads to every copy of a campaign, and because the fetch can return personalized or recently updated content.

They can also serve **tracking pixels**: transparent images sized to 1×1 pixel and tied to a unique recipient identifier. When a client requests the image URL, the sending server can record the request, including the time and network metadata. The IP address can reveal only an approximate location, and the exact information visible to the sender depends on the client's privacy behavior and server infrastructure.

Image loading is not a perfect open/read receipt, but it is one of the inputs campaign systems use to estimate engagement.

Modern clients use several approaches:

- **Manual blocking:** Thunderbird can block remote content until the user allows it. The user can also disable image loading from unknown senders. This is why some messages appear with placeholders until you approve the content. See [Mozilla's remote-content settings](https://support.mozilla.org/en-US/kb/remote-content-in-messages).
- **Provider proxies:** Gmail may fetch external resources through Google's image proxy rather than exposing the recipient's direct browser or mail client request to the sender. Google also describes [protecting recipients from dynamic content](https://support.google.com/a/answer/3199030).
- **Privacy pre-fetching:** Apple Mail Privacy Protection routes supported remote content through Apple's proxy and can prefetch it before the user opens the message. That means a proxy request is not necessarily evidence that a person read the email.

These approaches differ in privacy and analytics accuracy, but they share the same design principle: a remote image is code-independent at first, yet still a network request with observable side effects.

## 4. Email threads are only a client-side illusion

An email thread is not a shared chat record maintained by the mail server. Every reply is a separate message in the mailbox.

A mail client creates the appearance of a thread by inspecting headers and subject lines. When you reply, it can:

1. Copy the original message into the reply as a quotation.
2. Add `Re:` to the subject.
3. Add references that identify the original message and its conversation history.

The important headers are `Message-ID`, `In-Reply-To`, and `References`. [RFC 5322](https://datatracker.ietf.org/doc/html/rfc5322) defines their general message format:

```text
Message-ID: <msg3@example.com>
In-Reply-To: <msg2@example.com>
References: <msg1@example.com> <msg2@example.com>
```

`Message-ID` uniquely identifies one message. `In-Reply-To` identifies the message immediately being answered. `References` contains the ordered chain, when available.

The recipient's client uses that metadata to place the new message beside or beneath earlier messages. It may use a subject match as a fallback, but changing the subject, starting a new message instead of replying, or stripping the headers can split a conversation.

Quoting is also a transfer format, not a standardized document. A client can send plain text, HTML, or both as alternative MIME parts. Recipient clients differ in how they preserve signature separators, collapsed quotations, forwarded content, and reply position.

## 5. Standards keep delivery compatible

Email remains interoperable because the ecosystem follows public protocol specifications:

- **SMTP (RFC 5321)** describes mail transfer between servers.
- **RFC 5322** defines message syntax and common headers.
- **MIME (RFC 2045–2049)** describes text encodings, HTML bodies, multipart messages, and attachments.
- **IMAP (RFC 9051)** describes mailbox synchronization and message flags.
- **SPF (RFC 7208)** lets a domain publish authorized IP ranges for its mail.
- **DKIM (RFC 6376)** signs a message so receivers can verify its integrity and provenance.
- **DMARC (RFC 7489)** ties SPF and DKIM results to domain alignment and tells receiving systems how to handle failures.
- **JMAP (RFC 8620 and RFC 8621)** is a newer, JSON-based mailbox protocol, but SMTP and IMAP remain the broad base of the ecosystem.

## 6. HTML email is the compatibility exception

Delivery is standardized. Rendering is not.

There is no universal email CSS engine or guarantee that every client supports the same properties. Apple Mail uses WebKit. Gmail has strict filtering and transformation rules. Outlook on Windows has historically relied on Microsoft Word's rendering engine for HTML mail. That is one reason an email that looks polished in a browser can acquire borders, spacing, or font changes in an inbox.

That is also why email templates often use techniques common in 1990s HTML:

- nested `<table>` layouts;
- inline styles instead of a linked stylesheet;
- fixed widths or percentage widths;
- `<font>` or basic presentational attributes for broad compatibility;
- background and fallback styles repeated across elements;
- VML fallbacks for some Outlook versions.

These patterns are not fashionable, but they are often more predictable than modern CSS Grid or Flexbox. The safest email layout targets the lowest common denominator and progressively adds support where a client can handle it.

For email builders, the practical rules are:

1. Keep HTML and CSS small and intentionally supported.
2. Sanitize inbound HTML and remove scripts, event handlers, forms, and unsafe URLs.
3. Use a strict Content Security Policy for webmail, where applicable.
4. Reuse a conservative table layout for newsletters.
5. Test across clients and dark-mode settings instead of assuming browser parity.
6. Treat open-rate data as an estimate when proxies and privacy settings change image behavior.

Email looks ordinary because the interface hides a system with different control planes for transport, identity, storage, rendering, and privacy. Its oldest mechanisms still carry modern messages alongside HTML that is often closer to an archived webpage than to today's responsive CSS architecture.

## Sources

- [IETF RFC 5321: Simple Mail Transfer Protocol](https://datatracker.ietf.org/doc/html/rfc5321)
- [IETF RFC 5322: Internet Message Format](https://datatracker.ietf.org/doc/html/rfc5322)
- [IETF RFC 2045: MIME Part One](https://datatracker.ietf.org/doc/html/rfc2045)
- [IETF RFC 2046: MIME Media Types](https://datatracker.ietf.org/doc/html/rfc2046)
- [IETF RFC 2047: MIME Header Extensions](https://datatracker.ietf.org/doc/html/rfc2047)
- [IETF RFC 2048: MIME Registration Procedures](https://datatracker.ietf.org/doc/html/rfc2048)
- [IETF RFC 2049: MIME Conformance](https://datatracker.ietf.org/doc/html/rfc2049)
- [IETF RFC 9051: Internet Message Access Protocol 4rev2](https://datatracker.ietf.org/doc/html/rfc9051)
- [IETF RFC 7208: Sender Policy Framework](https://datatracker.ietf.org/doc/html/rfc7208)
- [IETF RFC 6376: DomainKeys Identified Mail](https://datatracker.ietf.org/doc/html/rfc6376)
- [IETF RFC 7489: Domain-based Message Authentication, Reporting, and Conformance](https://datatracker.ietf.org/doc/html/rfc7489)
- [Google: Protect dynamic content in email](https://support.google.com/a/answer/3199030)
- [Mozilla: Remote content in Thunderbird](https://support.mozilla.org/en-US/kb/remote-content-in-messages)
- [Apple: Mail Privacy Protection](https://support.apple.com/en-us/HT211724)
- [Google: AMP for Email](https://developers.google.com/gmail/ampemail)
- [OWASP: Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
