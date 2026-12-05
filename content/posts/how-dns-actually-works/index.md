---
title: "How DNS Actually Works: From Query to Resolution"
date: 2026-12-06
draft: false
tags: ["DNS", "Networking", "Linux", "System Internals", "Networking Fundamentals"]
showToc: true
TocOpen: false
description: "Understanding how DNS works internally, from recursive resolvers and root servers to authoritative nameservers, caching and DNS troubleshooting."
---

---

## Introduction

What's up folks!

Have you ever wondered what actually happens when you type a website like `google.com` into your browser and press Enter?

How does your computer know where that website is hosted? How does it find the server's IP address? And how does the entire process happen within milliseconds?

Well, the answer is **DNS (Domain Name System)**.

DNS is one of the most important components of the Internet. Almost every time we access a website, connect to an API, send an email, or communicate with a remote service, DNS is involved somewhere in the process.

We generally interact with domain names like:

```text
google.com
github.com
microsoft.com
```

But computers communicate with network addresses such as:

```text
142.250.183.14
140.82.112.3
```

Remembering IP addresses for every website and service would be a nightmare. That's exactly the problem DNS solves.

In simple words, DNS translates human-readable domain names into IP addresses that computers can use to communicate with each other.

But there's a lot more happening behind the scenes than just translating a domain name into an IP address.

In this post, we're going to understand how DNS works internally, what happens when we query a domain, how different DNS servers communicate with each other, and how we can inspect the entire process using Linux tools.

Let's get our hands dirty!

---

## What Exactly is DNS?

DNS stands for **Domain Name System**.

It is a distributed and hierarchical naming system responsible for translating domain names into different types of DNS records, including IP addresses.

For example, when we query:

```text
google.com
```

DNS may return an IPv4 address through an `A` record or an IPv6 address through an `AAAA` record.

But DNS is not limited to IP address resolution.

It also stores information about:

* Mail servers using `MX` records.
* Name servers using `NS` records.
* Domain aliases using `CNAME` records.
* Text-based information using `TXT` records.
* Service discovery using `SRV` records.
* Reverse IP-to-name lookups using `PTR` records.

We'll look at these records in a bit.

### Why Do We Need DNS?

Imagine there was no DNS.

Every time you wanted to visit a website, you would need to remember its IP address.

For example:

```text
https://142.250.183.14
```

Instead of:

```text
https://google.com
```

And this becomes even more complicated when websites use multiple servers, load balancers, CDNs and dynamically changing IP addresses.

DNS provides a centralized naming system that allows us to use domain names instead of remembering individual IP addresses.

---

## Understanding the DNS Hierarchy

Before understanding how a DNS query works, we need to understand how DNS servers are organized.

DNS follows a hierarchical structure.

At the top, we have Root DNS Servers, followed by Top-Level Domain (TLD) servers and Authoritative DNS Servers.

Let's break them down.

### 1. Root DNS Servers

Root DNS servers sit at the top of the DNS hierarchy.

Their primary responsibility is to direct DNS resolvers towards the appropriate TLD nameservers.

For example, if we query:

```text
google.com
```

The root server doesn't normally provide the IP address of `google.com`.

Instead, it tells the resolver where to find the nameservers responsible for the `.com` domain.

There are 13 named root server identities, from `A` through `M`, operated by different organizations. However, these identities are served by many instances distributed globally using Anycast.

So don't confuse 13 named root server identities with only 13 physical machines.

### 2. Top-Level Domain (TLD) Servers

The next level is the TLD nameserver.

A TLD is the last part of a domain name.

Some examples:

| Domain | TLD |
|---|---|
| google.com | `.com` |
| microsoft.com | `.com` |
| example.org | `.org` |
| example.net | `.net` |
| google.in | `.in` |

When the resolver contacts a root server for `google.com`, the root server directs it towards the `.com` TLD nameservers.

The TLD nameserver then provides information about the authoritative nameservers responsible for `google.com`.

### 3. Authoritative DNS Servers

Now we reach the most important part.

Authoritative DNS servers contain the actual DNS records for a domain.

For example, the authoritative nameservers for a domain may contain records such as:

```text
google.com       A       <IPv4 address>
google.com       AAAA    <IPv6 address>
mail.google.com  MX      <mail server>
www.google.com   CNAME   <canonical name>
```

The authoritative server provides the final answer to the resolver for the records it manages.

It is called authoritative because it provides answers from the DNS zone data it is responsible for.

### DNS Hierarchy Diagram

```text
                 Root DNS Servers
                        |
                        |
                        v
                 TLD DNS Servers
                     (.com)
                        |
                        |
                        v
               Authoritative DNS
                  (google.com)
                        |
                        |
                        v
                  DNS Records
                        |
                        |
                        v
                 IP Address
```

Now that we understand the hierarchy, let's see how all these components work together.

---

## What Happens When You Visit a Website?

This is where things get interesting.

Let's assume we open our browser and visit:

```text
https://example.com
```

Before the browser can establish a connection to the web server, it needs to resolve the domain name.

The DNS resolution process generally looks like this:

### Step 1: Browser DNS Cache

The browser may already have the DNS result cached from an earlier visit.

If the required record is available and still valid, the browser may reuse it instead of performing another DNS lookup.

### Step 2: Operating System DNS Cache

If the browser doesn't have a usable result, the request may be handled by the operating system's DNS resolver.

Depending on the operating system and configuration, it may check a local DNS cache or forward the query to a configured resolver.

On Linux systems using `systemd-resolved`, DNS caching and resolution can be handled by the `systemd-resolved` service.

### Step 3: DNS Resolver

If the answer is not available locally, the query is sent to a configured DNS resolver.

This is commonly a recursive resolver provided by:

* Your Internet Service Provider.
* Your organization.
* A public DNS provider.
* A locally configured DNS server.

The recursive resolver is responsible for obtaining the answer on behalf of the client.

### Step 4: Root DNS Server

If the recursive resolver doesn't already have the answer cached, it begins the resolution process.

It first queries a Root DNS Server.

The root server responds with a referral containing information about the relevant TLD nameservers.

### Step 5: TLD DNS Server

The resolver then queries the TLD nameserver.

For `example.com`, it contacts a `.com` nameserver.

The TLD server responds with information about the authoritative nameservers for `example.com`.

### Step 6: Authoritative DNS Server

Now the resolver contacts the authoritative nameserver.

This server contains the DNS records for the requested domain.

It returns the requested record, such as an `A` record containing the IPv4 address.

### Step 7: Response to Client

The recursive resolver sends the final answer back to the client.

It may also cache the result according to the record's TTL.

Finally, the browser can use the resolved address to establish a connection to the destination server.

### Complete DNS Resolution Flow

```text
        User Opens example.com
                  |
                  v
           Browser DNS Cache
                  |
                  v
           OS DNS Resolver
                  |
                  v
          Recursive Resolver
                  |
                  v
             Root Server
                  |
                  v
              TLD Server
                  |
                  v
        Authoritative Server
                  |
                  v
             DNS Answer
                  |
                  v
          Recursive Resolver
                  |
                  v
             Client Browser
                  |
                  v
          Connect to Web Server
```

One important thing to remember: this is the general cold-cache resolution flow. If the resolver already has the answer cached, it can return it without contacting the root, TLD and authoritative servers again.

---

## Recursive vs Iterative DNS Queries

These two terms are very important when understanding DNS.

Although they sound similar, they describe different query behaviours.

### Recursive Query

In a recursive query, the client expects the DNS resolver to return a final answer or an error.

The client doesn't want to contact multiple DNS servers itself.

For example:

```text
Your Machine → Recursive Resolver
```

The recursive resolver takes responsibility for finding the answer.

It may contact root, TLD and authoritative servers on behalf of the client.

### Iterative Query

In an iterative query, the DNS server can return the best information it currently has.

If it doesn't have the final answer, it may provide a referral to another DNS server.

The resolver then contacts that server and continues the resolution process.

For example:

```text
Resolver → Root Server
Resolver → TLD Server
Resolver → Authoritative Server
```

Each server provides either an answer or information about where to continue.

### Difference Between Recursive and Iterative Queries

| Feature | Recursive | Iterative |
|---|---|---|
| Client expects final answer | Yes | Not necessarily |
| Server performs further resolution | Yes, for recursive service | No |
| May return referrals | Not normally to a recursive client | Yes |
| Common usage | Client to recursive resolver | Resolver to DNS hierarchy |

In a typical DNS setup, your machine sends a recursive query to its configured resolver, while that resolver performs iterative queries against the DNS hierarchy.

---

## Understanding DNS Records

Now let's look at the different types of DNS records.

DNS doesn't just store IP addresses. It supports multiple record types, each serving a different purpose.

Here are some commonly used DNS records.

| Record | Purpose | Example |
|---|---|---|
| A | Maps a domain to an IPv4 address | `example.com → 93.184.216.34` |
| AAAA | Maps a domain to an IPv6 address | `example.com → IPv6 address` |
| CNAME | Creates an alias for another domain name | `www.example.com → example.com` |
| MX | Specifies mail servers | `example.com → mail server` |
| NS | Specifies authoritative nameservers | `example.com → ns1.example.net` |
| TXT | Stores text-based information | SPF, verification records |
| PTR | Maps an IP address to a hostname | Reverse DNS lookup |
| SRV | Specifies the location of a service | LDAP, Kerberos |
| SOA | Contains administrative information about a DNS zone | Primary nameserver and serial number |

### A Record

An A record maps a hostname to an IPv4 address.

Example:

```text
example.com    A    93.184.216.34
```

### AAAA Record

An AAAA record performs the same function as an A record, but for IPv6 addresses.

### CNAME Record

A CNAME record creates an alias pointing to another canonical domain name.

Example:

```text
www.example.com    CNAME    example.com
```

This means `www.example.com` is an alias of `example.com`.

A CNAME record points to another name, not directly to an IP address.

### MX Record

An MX record specifies which mail servers are responsible for receiving email for a domain.

Example:

```text
example.com    MX    mail.example.com
```

### TXT Record

TXT records are commonly used to store text-based information.

They are frequently used for:

* SPF records.
* DKIM configuration.
* Domain ownership verification.
* DMARC-related configuration.

### SRV Record

This one is particularly interesting, especially when working with Active Directory.

SRV records are used to locate services within a domain.

For example, Active Directory uses SRV records to help clients discover Domain Controllers and services such as LDAP and Kerberos.

Some examples:

```text
_ldap._tcp.dc._msdcs.corp.local
```

```text
_kerberos._tcp.corp.local
```

These records help domain clients locate the appropriate services without manually specifying the server address.

### SOA Record

The Start of Authority record contains important information about a DNS zone.

It includes information such as:

* Primary authoritative nameserver.
* Responsible party's email address in DNS format.
* Zone serial number.
* Refresh and retry intervals.
* Expiration interval.
* Negative caching TTL information.

---

## Understanding DNS Caching and TTL

Now let's talk about something that makes DNS much faster.

**DNS Caching**.

Imagine every time you visited a website, your DNS resolver had to contact the Root Server, TLD Server and Authoritative Server again.

That would create unnecessary network traffic and increase resolution time.

To avoid this, DNS uses caching.

When a resolver receives a DNS answer, it can store that answer temporarily and reuse it for subsequent queries.

But how long should it keep the result?

That's where **TTL (Time To Live)** comes in.

TTL specifies how long a DNS record can be cached before it needs to be refreshed.

For example:

```text
example.com    300    IN    A    93.184.216.34
```

Here:

```text
300 = TTL in seconds
```

This means the record can be cached for 300 seconds, or 5 minutes.

Once the TTL expires, the resolver needs to obtain a fresh answer before treating the cached record as valid.

### Why Does TTL Matter?

Let's say a website changes its server IP address.

If the previous DNS record had a TTL of 3600 seconds, some recursive resolvers may continue using the old cached address until the remaining TTL expires.

This is why DNS changes don't always appear immediately everywhere.

Also remember that different DNS resolvers may have different cache states.

A DNS record can be updated on the authoritative server while some recursive resolvers are still serving an older cached answer.

---

## Let's Get Our Hands Dirty - DNS Enumeration Using Linux

Enough theory. Let's actually interact with DNS.

We'll use some commonly available Linux tools to query DNS records and understand how resolution works.

For this demonstration, I'll be using:

* `dig`
* `nslookup`
* `host`
* `tcpdump`

You can install the required tools using:

```bash
sudo apt update
sudo apt install dnsutils tcpdump
```

On Ubuntu, the `dnsutils` package provides tools such as `dig` and `nslookup`.

### 1. Basic DNS Lookup Using dig

Let's start with a simple query.

```bash
dig example.com
```

This command performs a DNS query and displays the response.

You will see several sections in the output.

```text
; <<>> DiG <<>> example.com
;; ->>HEADER<<- opcode: QUERY, status: NOERROR
;; QUESTION SECTION:
;example.com.                  IN      A

;; ANSWER SECTION:
example.com.       300    IN      A       93.184.216.34

;; Query time: 25 msec
;; SERVER: 127.0.0.53#53
```

The actual IP address, TTL and query time may differ depending on the DNS response and resolver.

Let's understand some important fields.

* `status: NOERROR` means the DNS query completed successfully.
* `QUESTION SECTION` shows what we requested.
* `ANSWER SECTION` contains the returned DNS records.
* `Query time` indicates how long the query took.
* `SERVER` tells us which DNS server answered our query.

One interesting thing here is:

```text
SERVER: 127.0.0.53#53
```

Why is it showing `127.0.0.53` instead of our actual DNS server?

On many Ubuntu installations, this is the local DNS stub address provided by `systemd-resolved`.

Your applications send DNS queries to this local resolver, which forwards them to the configured DNS server.

### 2. Query Specific DNS Record Types

We can also request specific DNS record types using `dig`.

**A Record:**

```bash
dig example.com A
```

**AAAA Record:**

```bash
dig example.com AAAA
```

**MX Record:**

```bash
dig example.com MX
```

**NS Record:**

```bash
dig example.com NS
```

**TXT Record:**

```bash
dig example.com TXT
```

**SOA Record:**

```bash
dig example.com SOA
```

This is useful when troubleshooting DNS configurations or understanding how a domain is configured.

### 3. Query a Specific DNS Server

By default, `dig` uses the DNS resolver configured on your system.

But what if we want to query a specific DNS server?

We can use the `@` operator.

For example:

```bash
dig @8.8.8.8 example.com
```

Here, we are explicitly asking Google's public DNS resolver to resolve `example.com`.

Similarly:

```bash
dig @1.1.1.1 example.com
```

This sends the query to Cloudflare's public DNS resolver.

This is particularly useful when troubleshooting DNS problems because we can compare responses from different resolvers.

### 4. Trace the Complete DNS Resolution

Now this is one of my favourite commands.

What if we want to see how a DNS query travels through the DNS hierarchy?

We can use:

```bash
dig +trace example.com
```

This performs an iterative trace starting from the root servers and follows referrals towards the authoritative nameservers.

You should see output showing information about:

* Root DNS servers.
* `.com` TLD nameservers.
* Authoritative nameservers.
* Final DNS response.

This is a great way to understand the DNS resolution process practically.

**Note:** `dig +trace` performs its own iterative queries. It does not simply display the internal cache or query history of your configured recursive resolver.

### 5. Using nslookup

Another commonly used DNS troubleshooting tool is `nslookup`.

Basic lookup:

```bash
nslookup example.com
```

Query a specific record:

```bash
nslookup -type=MX example.com
```

Query a specific DNS server:

```bash
nslookup example.com 8.8.8.8
```

You can also use it to verify internal DNS records in an Active Directory environment.

For example:

```bash
nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.local
```

### 6. Using host

The `host` command is another simple tool for DNS queries.

```bash
host example.com
```

Query MX records:

```bash
host -t MX example.com
```

Query NS records:

```bash
host -t NS example.com
```

It provides a compact output, which makes it useful for quick DNS checks.

---

## Capturing DNS Traffic Using tcpdump

Now let's go one step further.

Instead of only looking at DNS responses, what if we want to inspect the actual network packets?

We can use `tcpdump`.

DNS commonly uses UDP port `53` for regular queries and responses. TCP port `53` is also used, including for some larger responses and zone transfers.

Let's capture DNS traffic.

```bash
sudo tcpdump -i any port 53
```

Now open another terminal and run:

```bash
dig example.com
```

You should start seeing DNS packets in the `tcpdump` output.

For a more readable output:

```bash
sudo tcpdump -i any -n -vv port 53
```

Let's understand the options:

* `-i any` captures traffic from available interfaces.
* `-n` prevents hostname and service-name resolution.
* `-vv` provides more detailed packet information.
* `port 53` filters DNS traffic.

You can also save the captured packets into a file:

```bash
sudo tcpdump -i any -n port 53 -w dns-capture.pcap
```

Now open the file using Wireshark:

```bash
wireshark dns-capture.pcap
```

In Wireshark, use the following display filter:

```text
dns
```

This will help you inspect DNS queries, responses, record types and other information at the packet level.

---

## What About DNS over HTTPS and DNS over TLS?

Until now, we've mostly discussed traditional DNS queries.

Traditional DNS commonly uses UDP or TCP port `53`.

But there's another important topic worth understanding: encrypted DNS.

When using traditional DNS, queries are generally visible to devices and network infrastructure that can observe the traffic.

To improve DNS query privacy, two commonly used technologies are:

### DNS over TLS (DoT)

DNS over TLS encrypts DNS traffic using TLS.

It commonly operates over:

```text
TCP Port 853
```

Instead of sending DNS queries as traditional unencrypted DNS messages, the client establishes an encrypted TLS connection with the resolver.

### DNS over HTTPS (DoH)

DNS over HTTPS sends DNS queries through HTTPS connections.

It commonly uses:

```text
TCP Port 443
```

DNS messages are exchanged using HTTPS, making them part of encrypted web traffic.

### DoT vs DoH

| Feature | DNS over TLS | DNS over HTTPS |
|---|---|---|
| Full Form | DNS over TLS | DNS over HTTPS |
| Common Port | 853 | 443 |
| Encryption | TLS | TLS through HTTPS |
| Transport | TCP | HTTP over TCP or QUIC |
| Main Purpose | Encrypt DNS queries | Encrypt DNS queries |

Both technologies help protect DNS queries from being read by observers along the network path.

However, encrypted DNS does not automatically make browsing anonymous or prevent all forms of tracking.

---

## DNS and Active Directory

Since we've already built an Active Directory homelab, let's connect this topic with something practical.

DNS is extremely important in Active Directory environments.

Without correctly configured DNS, domain clients may fail to locate Domain Controllers and other domain services.

For example, when a Windows or Linux client tries to join:

```text
corp.local
```

It needs to discover the Domain Controller.

Active Directory uses DNS SRV records to advertise services such as LDAP and Kerberos.

Some examples:

```text
_ldap._tcp.dc._msdcs.corp.local
```

```text
_kerberos._tcp.corp.local
```

We can query these records using:

```bash
nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.local
```

Or:

```bash
dig SRV _ldap._tcp.dc._msdcs.corp.local
```

The response contains information about the servers providing the requested service.

This is one of the reasons why configuring the Domain Controller as the DNS server for domain clients is so important.

If the client uses an unrelated public DNS resolver, it may not be able to discover the internal AD records.

For example, Google's public DNS server doesn't know the private DNS records for our internal `corp.local` domain.

That's why our Windows and Ubuntu clients must use the internal DNS server configured for the lab.

---

## Conclusion

And that's a wrap!

Today, we explored how DNS works internally and how a simple domain lookup involves multiple components working together.

At this stage, we have covered:

* What DNS is and why we need it.
* The DNS hierarchy and different types of DNS servers.
* How recursive and iterative queries work.
* What happens when we open a website.
* Different DNS record types.
* DNS caching and TTL.
* How to perform DNS queries using `dig`, `nslookup` and `host`.
* How to trace DNS resolution using `dig +trace`.
* How to capture DNS packets using `tcpdump` and Wireshark.
* The difference between DNS over TLS and DNS over HTTPS.
* Why DNS is important in Active Directory environments.

The important thing to remember is that DNS is much more than just converting domain names into IP addresses. It is a distributed system that plays a major role in how modern networks and applications communicate.

Once you understand how DNS works internally, troubleshooting network issues becomes much easier.

In the next post, we'll explore another important networking concept: **Understanding TCP - What Actually Happens Behind a Connection?**

Stay tuned. 🚀

---

## Further Reading

Here are some useful resources if you want to explore DNS in more detail:

1. [RFC 1034 - Domain Names: Concepts and Facilities](https://datatracker.ietf.org/doc/html/rfc1034)
2. [RFC 1035 - Domain Names: Implementation and Specification](https://datatracker.ietf.org/doc/html/rfc1035)
3. [RFC 8484 - DNS Queries over HTTPS](https://datatracker.ietf.org/doc/html/rfc8484)
4. [RFC 7858 - DNS over TLS](https://datatracker.ietf.org/doc/html/rfc7858)
5. [Google Public DNS Documentation](https://developers.google.com/speed/public-dns)
6. [Cloudflare Learning - What is DNS?](https://www.cloudflare.com/learning/dns/what-is-dns/)

Until next time, Keep Hacking!! 🚀