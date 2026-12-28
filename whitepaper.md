---
title: neforgeso
subtitle: "The library that does not forget"  # quoted: a tagline may contain a colon; new-project refuses " and \
version: "0.12"
status: Draft
---

> [!NOTE]
> v0.12, 2026-12-28 (all decided): numbers of copies, countries and witnesses are primes – at least five copies of a text, seven as the aim;
> three and five for large media and for countries; five of seven witnesses. Ninety days of notice, how operators are admitted, what official
> catalogues never list, PDF/A. Sections 4 and 7 are confirmed.
> Before: checks also come from strangers, and nobody is a sponsor without agreeing, after the second review of the
> protocol draft. Own code throughout, except where security rests on established libraries (decided). Tor, direct ways through routers and private networks from the first version on (decided); what a silent node does show, and who notices a loss, after the first
> review of the protocol draft. Decided before: pledges for whole shelves, and silent nodes for operators in danger. A node of its own in Rust that
> speaks several protocols, HTTPS and peer-to-peer (decided). Decided by the maintainer – 2026-12-27: no cryptocurrency, blockchain not ruled out as a
> technique; what many nodes or strong ones want to keep cannot be deleted; falkOSS first, a foundation later, forks welcome;
> text instead of scans only where the rights are cleared. 2026-12-28: other media follow; no state decides; consent of
> authors for official operators only; pledges without end but with notice; one sponsor
> with a copy; EPUB for books, plain formats as they are; a yearly rebuild from a sample.
> Everything else is proposed and not confirmed yet. Notes like this one and the section "Open points" stay in the
> Markdown only – the PDF leaves them out. Statements that are not verified yet are marked **OPEN**.

## 1. Summary

neforgeso is to be an open library that volunteers all over the world keep together. It begins with the written word –
from novels and poetry to journals, research and documents – and is meant to grow to other media: sound, images and film. No
single state, company or operator should be able to switch it off.

It does not promise that nothing ever fails. Machines break, people lose interest, addresses are blocked. The aim is that
the library can be rebuilt from what is left – a disk in a school, a node in another country, a stick in a drawer.

The idea in five points:

- **Works are packages that never change.** Each is named by its own fingerprint, so every copy can be checked, wherever
  it comes from.
- **Many keep, many choose.** Storage is spread over independent operators; what belongs in a collection is decided by
  libraries and groups, each in a catalogue of its own. Readers choose whom they trust.
- **Copies are counted and repaired.** If one is lost, the network looks for someone else to keep it.
- **Text comes first, other media follow.** A book as text is small enough for a library to fit on one disk. Recordings,
  pictures and films are kept in the same way, but need far more space.
- **No state decides what may be read.** A ban in one country does not remove a work from the library.

There is no cryptocurrency in it, and nothing to earn by keeping a copy.

neforgeso is at its beginning: there is a concept, but no software. The principles in this paper are decided; whether they
hold in practice has yet to be tried, and open questions are marked **OPEN**. neforgeso will write
a node of its own, in Rust. Before that come talks with those who have been preserving knowledge for years, to learn from them
and to find out where the systems can work together, and advice on the legal questions.

neforgeso is published by falkOSS under the AGPL-3.0-or-later: one edition, everything included, no telemetry.

## 2. The problem

### 2.1 Knowledge disappears quietly

Knowledge does not need an enemy to be lost. It is on one server, and one day nobody pays for it any more. A study of open access
journals found 174 that vanished from the web between 2000 and 2019, from all major fields and regions of the
world.[^vanished] Anyone was free to read them. Making sure that they last was, it seems, nobody's task.

The gap is large. In a sample of more than seven million works with a DOI, the permanent identifier of scholarly
publishing, about 28 % seemed to be preserved in none of the archives examined. The study did not look at every archive, and leaves out
the repositories of universities.[^eve]

### 2.2 One address is easy to block

From April 2017 to January 2020, Wikipedia was blocked in Turkey, for 991 days.[^turkey] The encyclopedia itself was
unharmed; people in one country could no longer reach it in the usual way. Whoever had a copy on their own device could go
on reading.

A block does not only take away books. Where reading itself is watched, asking a server for a certain title can be
dangerous. A library for such places has to know as little as possible about its readers.

### 2.3 One operator is one point of failure

On 9 October 2024 the Internet Archive was attacked. The Wayback Machine came back on 13 October; archive.org followed on
21 October, at first only for reading.[^ia] This is no reproach: the Internet
Archive is one of the great libraries of the web, and the study of vanished journals relied on it. But when much depends on one
organisation and it is down, so is the way to what it keeps.

Servers are only one such point. Domain, search, money and the few people who hold the keys can fail just as well. A
library that spreads its files but keeps these in one place has only moved the problem.

### 2.4 Copies alone are not enough

It is tempting to answer: then let us make many copies. But copies nobody checks decay unnoticed. Copies nobody counts
are missed only when the last one is gone. And files without a catalogue are a heap, not a library: nobody finds the book,
or knows whether it is the right edition.

So a library that lasts needs more than storage: copies that can be verified, someone who notices when they become few, and
catalogues that survive the loss of whoever made them.

## 3. The idea

### 3.1 Rebuild instead of never fail

neforgeso is measured by one question: **can the library be rebuilt from what is left?** This is tried in public once a
year, without the help of those who started it: the catalogue as a whole, the works as a random sample. The result is published,
also when it fails.

For this, a node should hold more than files. Works, catalogue, reader and the source code belong together, so that a
single box is a small library of its own – also without the internet.

### 3.2 Decentralised storage, federated trust

Two questions are often mixed up: *who keeps the works?* and *who decides what is in the library?* neforgeso answers them
separately.

| | Form | Why |
|---|---|---|
| **Works** | packages that never change, named by their fingerprint | a copy can be checked without trusting whoever gave it to you |
| **Storage** | decentralised: volunteers give space | no operator is needed for the whole |
| **Catalogues** | federated: libraries and groups sign their own | choosing and describing is the work of people with a name |
| **Ways of delivery** | several, up to a stick passed from hand to hand | if one is blocked, others remain |

There is no central list of all books and no world-wide name for each. Two catalogues may disagree, and a reader may use
both. If a group parts ways with the others, the works stay the same for everyone, because their fingerprints do.

### 3.3 Keeping is the vote

**The network has no command to delete.** Everyone can remove their own copy, nobody that of someone else. A work stays as
long as many nodes want to keep it, or a few strong ones, such as a library or a foundation.

- Whoever keeps works says so in a signed **pledge** – for a whole shelf, never for a single title (section 3.8). It has no end date, but a period of notice of ninety days
  so that the network finds a replacement in time. Institutions may promise a fixed term on top. If a node simply
  disappears, the regular checks notice it.
- **One sponsor is enough:** a known operator who lists the work in a catalogue and keeps a copy of it. Otherwise what interests only a few would be missing: small
  languages, local history, inconvenient books.
- **Popularity only adds copies**; it never decides whether the minimum is kept. The minimum is **five
  copies** with operators who are known and independent of each other, in several countries. Large works such as scans, sound
  and film begin with **three**. The network aims at two more, **seven** and **five**: weeks can pass until a loss is noticed and made good, and
  the further copies bridge them. Anonymous nodes are welcome, but do not count. More countries matter as much as more copies: if all
  copies stand in countries that ban a book at the same time, it is gone. So they stand in at least three countries, and the aim is five. **OPEN:** whether these numbers are enough – a pilot has
  to show it.
- **Operators may refuse.** Nobody has to keep what they do not want to, or may not. The network then looks for someone else.

The limit is intended: if everyone gives up a work, it is gone. A library is what people want to keep.

### 3.4 As little agreement as possible

Works need no agreement: their fingerprint is their name. Catalogues and pledges are signed entries that can simply be
merged, in any order. Only a few things need an order that everyone sees, above all when a key is replaced or withdrawn. For
these there is a public log to which entries can only be added. Seven independent witnesses in different countries watch over
it, and five of them have to sign: two may fail or refuse, and the log goes on. The witnesses do not decide who is
right. They make sure that everyone sees the same.

This needs no coin and no mining. A blockchain is not ruled out as a technique, but so far no task has been found that needs
one. **OPEN:** who the witnesses are, and how they are replaced.

### 3.5 Text first

A scan shows how a book looked; the text is what most people want to read, search and have read aloud. Text is also far
smaller. The page images of one scanned edition of Goethe's *Faust* take 78.7 MB;[^faust-scan] another edition as an EPUB
takes 0.19 MB.[^faust-epub] At about 0.7 MB per book, a million books of text would fit on a disk of one terabyte. Picture
books, maps and sheet music save much less.

Three formats are enough for the written word:

- **EPUB for books**, an open format, in a strict form: no scripts, and nothing loaded from elsewhere. A PDF for printing can be made
  from it on the reader's own device.
- **Plain text for everything that is text already:** notes, articles, documentation, data, source code, whether it is written as
  Markdown, HTML, JSON or TOML. It is kept as it is. The reader sets only Markdown as a formatted page and shows all others as they
  are written. So an HTML file can be kept, but it is not run like a web page and loads nothing.
- **PDF/A where the layout matters,** as in journals, formulas and scores. It is a form of PDF made for keeping.

Everything else is converted beforehand.

Text is kept on as many nodes as possible. The scan is not thrown away. It is
the evidence and the text a copy of it, so fewer nodes keep the scan as well. Every text shows how far it can be trusted:
recognised by a machine, corrected, or checked twice.

**Other media are part of the plan.** What makes a work here – a package that never changes, a fingerprint, a record of its
rights, an entry in a catalogue – does not depend on what is inside. A recording of a dying language, a photograph or a
film can be kept like a book. What changes is the size: such works need at least three copies instead of five, with
operators who have the space. neforgeso stays a library that preserves works; it is not meant to become a streaming service.
**OPEN:** the formats for sound, images and film, and when they follow.

### 3.6 No state decides what may be read

What is allowed differs from country to country, and what is banned today may be taught in schools tomorrow. A ban is
therefore no reason for the library to give up a work. If it is forbidden in one country, operators there may have to do
without it; those elsewhere keep it, and the catalogues go on listing it. No government can have it removed for everyone.

**Authors matter more to us than nations.** neforgeso begins with works in the public domain, open access and free licences, and
asks for consent where a work is still protected. A banned author who wants to be read is welcome. Consent has to cover the
whole: turning a book into text, spreading it world-wide and keeping it for good, since hardly anything can be called back
from such a network. Copyright, too, differs between countries, so rights are recorded per country.

We can ask this only of the **official operators**: falkOSS, later the foundation, and the institutions that keep
works and catalogues in the name of neforgeso. They commit themselves to it. We cannot enforce it on everyone who uses the
protocol, and we do not want to. A protocol that could check permission would need someone who grants it, and whoever holds
that switch can be put under pressure. We stand for a free internet: the protocol is open to all, and shows what rights a
work is recorded with, but does not decide.

**Two things official catalogues never list,** whatever the law of a country says: depictions of the sexual abuse of children, and private data that
expose people against their will. Nothing else is on this list. A refusal goes into the public log with its reason, but without a word on
the content. No state's ban is such a reason.

With this freedom comes responsibility. All operators choose what they keep and answer for it themselves; no catalogue
and no operator decides for all. **OPEN:** what operators of nodes, and those who publish the software, are liable for in
Germany, the EU and the countries of a pilot; this needs legal advice before the first node runs.

### 3.7 Readers are not nodes

Whoever reads should not have to serve files to others, because that would reveal the reader's network address. The reader only reads,
unless someone decides otherwise. Search runs on the reader's own device, in a catalogue loaded as a whole, so that no server
is asked for a title.

This lowers a risk and does not remove it. It does not help if a device is seized or watched, nor against a complete shutdown
of the internet, when only the copies already in the country remain. Until the software has been reviewed independently,
neforgeso **promises no protection** to people in danger.

### 3.8 Nobody in danger has to carry the library

Copies can only be counted if it is known who keeps them. But a list that says who keeps which book is a danger wherever books are
forbidden. neforgeso answers this in two ways.

**Shelves instead of titles.** Operators pledge a whole shelf of at least 250 works. What stands on it is mixed by fingerprint, not
by content, so a pledge names no book. It can still be seen which catalogue they support. Where a catalogue has only a few works of a kind, such as
films, a shelf cannot hide them, and the software says so beforehand.

**Silent nodes.** Whoever cannot or does not want to be seen keeps works without saying so. A silent node publishes nothing and answers
no stranger, and every new node is silent until its operator decides otherwise. Its copies do not count towards the minimum: that is
carried by those who can stand up for it in the open. If they are lost one day, the library can come back from the
silent ones.

**What a silent node does show.** Whoever delivers works to it sees which shelf it fetches, and a state can run such a server itself.
So a silent node asks through Tor, a network that hides who is asking, or takes its works from a disk or a stick. A direct connection has to be chosen on
purpose.

This does not make anyone invisible. In some countries using Tor already draws attention, someone who watches enough of the network
can compare times and amounts, and a seized device can be searched. For people in serious danger, a stick passed from hand to hand is the
safest way.

### 3.9 What exists already

neforgeso would not be the first, and has much to learn from others:

- **LOCKSS** – libraries keep copies, compare them regularly and repair them from one another.[^lockss]
- **CLOCKSS** builds on it: an archive of scholarly publications with twelve nodes at academic institutions, which opens
  a work after a trigger event.[^clockss]
- **Kiwix** brings Wikipedia, books from Project Gutenberg and more to places without internet.[^kiwix]
- **Freenet** runs applications without servers. Its own whitepaper names lasting storage as an open problem: what nobody
  asks for can disappear.[^freenet]

Each solves a part. We have not found a system that joins verifiable works, catalogues to choose from, counted copies and
use without internet, though our search was not complete. **OPEN:** whether LOCKSS suits small nodes run by volunteers, and
whether these projects would like to work together. That is why talking comes before building.

### 3.10 Nobody owns it

At first falkOSS looks after protocol and software; later a foundation is to do so (**OPEN:** which one, and when). The
library must be able to go on without either. Specification and source code are open, and anyone may carry them on, also
against our opinion. Whom readers and operators follow is their choice, not a setting we control.

## 4. How it works

This section says how the principles of section 3 are to be built. Nothing of it exists as software yet.

### 4.1 The parts

| Part | What it does | Who runs it |
|---|---|---|
| **Work** | one package: the files and a list of them, named by a fingerprint | – |
| **Catalogue** | signed entries: title, author, language, rights, and the fingerprint of the work | libraries, groups, anyone |
| **Node** | open: keeps shelves, signs pledges, checks others and is checked; silent: keeps works and publishes nothing | volunteers, institutions |
| **Log** | a public list to which entries can only be added | falkOSS at first; anyone can keep a copy |
| **Witness** | confirms that the log was only added to | seven independent bodies |
| **Reader** | finds and shows works on the reader's own device | everyone |

What describes a work is kept apart from the work. A wrong date in a catalogue can be corrected without changing the book. If
the text itself is corrected, the result is a new package that names the one before it; the old one stays.

### 4.2 The life of a work

1. **Preparing.** A sponsor makes a package of the work: a book as EPUB,[^epub] a plain text as it is, a scan as a package of its
   own that belongs to the text.
2. **Listing.** The sponsor adds it to a signed catalogue, with the rights per country, and keeps the first copy. The sponsor
   confirms this in public, so nobody becomes one without agreeing.
3. **Spreading.** Other nodes see that copies are missing, fetch the shelf on which the work stands, check the fingerprints and sign a pledge – until
   there are seven, or five for a large work.
4. **Checking.** Nodes test each other at regular intervals. Damaged copies are replaced from a good one.
5. **Leaving.** Whoever wants to give up a work gives notice. The copy still counts until the notice ends, while others
   already look for a replacement.

### 4.3 Nobody hands out the work

There is no central office that tells nodes what to keep. Catalogues and pledges are public signed entries, so every node
can see for itself which works have too few copies. Its operator sets how much space to give, which catalogues to support and
what to refuse. Within these limits the node picks shelves that are
short of copies, first those that lack another country or
another operator.

Two nodes may pick the same shelf at the same time. Then there is one copy too many for a while. If it stays that way, one of them may
leave early, so that the disks do not fill up with what is not needed.

**Who is known.** Two known operators vouch for a new one, and falkOSS talks to them in person; the first operators falkOSS takes in itself. Private
people agree that their name and country are on the list. The log, from which nothing can be removed, carries only an id. Nobody
can prove from afar that somebody really keeps what they pledge, so this care protects more than any test.

Whoever is in danger and wants to suggest a work does it through a person of trust in a safe place, who becomes the sponsor.

### 4.4 Checking and repairing

A node that says it keeps a work has to show it. Another node asks for parts chosen at random, so that a list of
fingerprints is not enough to answer. A copy that is damaged, incomplete or missing no longer counts, and the
search for a replacement begins. Nodes also check shelves they do not keep themselves; otherwise those who have room to help would
never learn of a loss. Some checks come from nodes that do not say who they are, so that nobody can pass every test and still refuse
the book to readers. Each work has its turn at least once a year.

This has a limit. A node could fetch the requested part from somewhere else, and nobody can prove from afar where a disk stands or
whom it belongs to. That is why only operators who are known count towards the minimum.

### 4.5 The log and its witnesses

Into the log goes only what everyone has to see in the same order: the current state of each catalogue, new and withdrawn
keys, new versions of the protocol, and every removal by an official operator, with its reason. Works and personal data of
readers never go into it.

A witness signs a new state only if it continues the last one that this witness signed. The technique is known from other public
logs, and an open specification exists.[^witness] A state is valid with five of seven signatures, so the log goes on when two
witnesses fail or refuse.

For two contradicting states to be signed, a dishonest operator of the log would need **three** dishonest witnesses. And this could not be undone
quietly: both states carry the signatures of these three, and whoever sees both holds the proof. Readers and nodes therefore compare the
states they have seen.

### 4.6 Finding and reading

The reader loads a catalogue as a whole and searches it on the device. At an estimated 1 KB per entry, a catalogue of a million
works takes about 1 GB, so it has to be available in parts as well, by language or field. **OPEN:** measured sizes, and whether
the search is fast enough on a phone.

Works can be loaded as whole shelves instead of one by one. That reveals less about what someone reads, but does not hide it
completely.

### 4.7 The node and the ways of delivery

neforgeso writes **a node of its own, in Rust**: one program that keeps works, signs pledges, checks other nodes, repairs
copies and hands works on. It is not a layer on top of a file-sharing program, because counting, checking and replacing
copies is the heart of the library and has to work as one. The protocol between nodes is published, so that others can write
a node as well; a first draft is in the documentation of the software.

**One language, several roads.** What nodes say to each other is always the same: show me your catalogues and pledges, give me
this part of that work, prove that you still have it. How the messages travel can differ. If one road is blocked, the node takes
another, and since every package can be checked by its fingerprint, it does not matter which one it was.

| Road | What it is for | When |
|---|---|---|
| **HTTPS** | nodes that can be reached, and readers with nothing but a browser; looks like any other website, but is easy to block by name | pilot |
| **Peer-to-peer, direct** | node to node without a web server or a domain; the nodes know each other by their keys | pilot |
| **Through a gateway** | nodes behind a home router: they call out, and nothing has to be opened there; the gateway passes on what it cannot read | pilot |
| **Direct through routers** | two nodes behind home routers find a direct way, so that the gateway is relieved | pilot |
| **In a private network** | nodes that share a network such as Tailscale, Headscale or WireGuard reach each other directly | pilot |
| **Tor** | readers and silent nodes who must not be seen, and nodes without a domain | pilot |
| **A disk or a stick** | no network at all; one is enough to begin a new library | pilot |

Any node that can be reached may serve as a gateway, so that no single one becomes indispensable. Direct ways through routers will
not always work: in a large measurement of the technique in the IPFS network, about 70 % of the attempts succeeded once the
preparations had.[^nat] The gateway therefore stays as the way that always works.

Tor is not written anew, because people's safety rests on it: Arti, the implementation of the Tor Project in Rust, can be built into the node.[^arti] **OPEN:** whether it is ready
to offer nodes an address inside the Tor network; if not, they use the established Tor program for that.

Private networks are entered by hand, and neforgeso never needs one. Their addresses are never published.

A direct connection shows both sides the network address of the other. Nodes behind home routers therefore offer it only to operators they know. Operators should know this; readers are not nodes and take
no part in it (section 3.7).

The direct way through routers is written by us. Plain TCP is enough for it; in the measurement it worked as often as newer
techniques. The same rule holds for the whole node: what kernoid does not have, we write ourselves. Only what security rests on –
cryptography, TLS and Tor – comes from established libraries.

### 4.8 What it is built on

neforgeso uses kernoid, the common foundation of the falkOSS projects,[^kernoid] and adds what is missing there.

| Task | Building block | State |
|---|---|---|
| Keeping files under their fingerprint, checked on every read | `kernoid-blob` | exists |
| Signatures, also safe against future quantum computers | `kernoid-crypt` | exists |
| Time stamps and proofs that can be checked offline | `kernoid-proof` | exists |
| Peer-to-peer connections with a key exchange safe against future quantum computers | `kernoid-spaces` | a draft for closed groups, not reviewed yet; has to be opened for a public library |
| Connections through Tor | Arti, of the Tor Project | exists for asking; for being reachable **OPEN** |
| Search on the device | `kernoid-search` | exists; not tried with millions of entries |
| The node: one program in Rust | neforgeso | missing |
| A machine that is a node from the first start | omaflake | foundation exists, recipe missing |
| Catalogues, pledges, checking and repairing, witnesses | neforgeso | missing |

### 4.9 What happens if …

| … | then |
|---|---|
| a node disappears | its copies no longer count, and others replace them |
| a copy is damaged or forged | its fingerprint does not match, and it is replaced |
| a state bans a work | nodes in that country may drop it; others take over |
| the website and the domain are lost | nodes, catalogues and sticks go on working; new addresses are spread through them |
| falkOSS disappears | anyone can carry on with a copy of the log, the source code and the works |
| someone looks for the keepers of a banned book | they find the open nodes whose shelves it stands on, but no silent ones |
| someone runs a thousand false nodes | unknown nodes do not count towards the minimum |
| the internet is shut down | only what is already in the country can be read |
| every operator gives up a work | it is lost |

## 5. Licences and governance

neforgeso is free software under AGPL-3.0-or-later, published by falkOSS – everything included, no telemetry.

## 6. The name

```
forgesi    Esperanto   → to forget
forgeso    Esperanto   → forgetting
ne + forgeso           → neforgeso
```

*neforgeso* is Esperanto. *Forgesi* is to forget, *forgeso* is forgetting, and *ne* is not: neforgeso is not
forgetting – what a library is for. The forget-me-not is called *neforgesumino*,[^forgesi] which is why one blooms in the crown of
the tree in the logo. Say *ne-for-GE-so*, with a hard g as in *get*.[^fundamento]

## 7. Roadmap

There are no dates. Each step begins only when the one before it has shown what it was meant to show.

1. **Ask first.** Talk to LOCKSS, Kiwix and Freenet: what have they learned, and where can the systems work together? Get legal
   advice on what operators and publishers are liable for.
2. **One box.** The first version of the node, a hundred books in the public domain, a catalogue and the reader on a single machine and on a stick – without
   the internet. A school or a village library could already use it.
3. **The pilot.** Ten nodes, as described below.
4. **The first rebuild.** The yearly test from section 3.1, with the works of the pilot, carried out by people who did not
   build it.
5. **Opening.** Further catalogues and operators, the agreement for official operators.
6. **Independent review.** Before it, neforgeso is not recommended to people in danger.
7. **Other media.** Sound, images and film, once there are operators with enough space.
8. **On more than one pair of shoulders.** A second, independent implementation of the protocol, and the foundation.

### 7.1 The pilot

| Part | In the pilot |
|---|---|
| **Works** | 1,000 books in the public domain as text, 100 of them also as a scan |
| **Nodes** | 10, each with a different operator, in 5 countries |
| **Copies** | 7 of every text, 5 at least; 5 of every scan, 3 at least |
| **Log** | seven witnesses, five signatures needed |
| **Delivery** | HTTPS, peer-to-peer, through a gateway, directly through routers, in a private network, Tor, and a stick |

It needs little space. At 0.7 MB per text and 79 MB per scan (one measured book each) all copies together take about 44 GB, less
than 5 GB per node. The pilot does not test size, but whether the network looks after itself.

It has passed when all of this has been shown:

1. After any four nodes fail at once, every text can still be read; after any two, every scan. Then the missing copies are
   made again without anyone assigning them.
2. Copies damaged on purpose are found and repaired.
3. One operator gives notice, another refuses a work: in both cases a replacement is in place, after a notice before it ends.
4. Search and reading go on after the domain and the first server of the catalogue are lost.
5. The same collection works from a stick, without the internet. With HTTPS blocked, the nodes go on peer-to-peer, and the other way
   round; nodes behind home routers take part in both cases. Two of them find a direct way,
   and two others work in a private network. A silent node gets its shelves through Tor alone and never connects
   directly by itself.
6. The log goes on while two witnesses are missing, and a forged second state is noticed.

If a point fails, the result is published and the design is changed before the network grows. **OPEN:** who the ten operators and
the seven witnesses are. Finding them is likely to be harder than the software.

## Sources

The sources are in the footnotes, each with the day on which it was checked.

[^vanished]: M. Laakso, L. Matthias, N. Jahn, "Open is not forever: a study of vanished open access journals", 2021, doi:10.1002/asi.24460; abstract checked 2026-12-28: <https://arxiv.org/abs/2008.11933>
[^eve]: M. P. Eve, "Digital Scholarly Journals Are Poorly Preserved: A Study of 7 Million Articles", 2024 (27.64 % of 7,438,037 works), abstract checked 2026-12-28: <https://doi.org/10.31274/jlsc.16288>
[^turkey]: NetBlocks, "Turkey restores access to Wikipedia after 991 days", 15 January 2020, checked 2026-12-28: <https://netblocks.org/reports/turkey-restores-wikipedia-access-QyKp568D>
[^ia]: Internet Archive, "Internet Archive Services Update: 2024-10-21", checked 2026-12-28: <https://blog.archive.org/2024/10/21/internet-archive-services-update-2024-10-21/>
[^faust-scan]: Internet Archive, scan with 234 pages, page images (JP2), size checked 2026-12-27: <https://archive.org/details/gri_33125008693323>
[^faust-epub]: Project Gutenberg, EPUB, size checked 2026-12-27: <https://www.gutenberg.org/ebooks/2229>
[^epub]: W3C, "EPUB 3.3", Recommendation of 13 January 2026, checked 2026-12-28: <https://www.w3.org/TR/epub-33/>
[^witness]: C2SP, "Transparency Log Cosignatures", checked 2026-12-28: <https://c2sp.org/tlog-cosignature>
[^nat]: D. Trautwein, C. Ihle, M. Schubotz, B. Gipp, "Challenging Tribal Knowledge – Large Scale Measurement Campaign on Decentralized NAT Traversal", 2025 (70 % ± 7.1 %, given a working relay and a known public address), checked 2026-12-28: <https://arxiv.org/abs/2510.27500>
[^arti]: The Tor Project, Arti 2.9.0 of 1 December 2026, checked 2026-12-28: <https://gitlab.torproject.org/tpo/core/arti>
[^kernoid]: kernoid, version 0.12, checked 2026-12-28: <https://github.com/kernoid/kernoid>
[^lockss]: LOCKSS, "How LOCKSS Works", checked 2026-12-28: <https://www.lockss.org/use-lockss/how-lockss-works>
[^clockss]: CLOCKSS, "How CLOCKSS Works", checked 2026-12-28: <https://clockss.org/how-clockss-works/>
[^kiwix]: Kiwix, "About", checked 2026-12-28: <https://kiwix.org/en/about/>
[^freenet]: Freenet whitepaper, 9 November 2026, "Durable storage of cold state", checked 2026-12-28: <https://freenet.org/pdf/freenet-whitepaper.pdf>
[^forgesi]: Reta Vortaro, "forgesi" (with *forgeso* and *neforgesumino*), checked 2026-12-28: <https://www.reta-vortaro.de/revo/art/forges.html>
[^fundamento]: Fundamento de Esperanto, grammar, English edition (alphabet; rule 10, the accent), checked 2026-12-28: <https://www.akademio-de-esperanto.org/fundamento/gramatiko_angla.html>

---

## Open points

- OPEN: size of the yearly sample.
- OPEN: from what size a work counts as large (the draft of the protocol says 64 MiB).
- OPEN: the strict profile for EPUB, and which level of PDF/A.
- OPEN: liability of node operators (Germany, EU, countries of the pilot) – legal advice.
- OPEN: personal data in works and requests for erasure (GDPR) in a network without a command to delete.
- OPEN: talks with LOCKSS and Kiwix; licence, membership and suitability for small nodes.
- OPEN: what official operators sign, and what follows if they break it.
- OPEN: number and size of the works in the public domain or under a free licence.
- OPEN: "a million books on one terabyte" rests on one book of 0.7 MB (Moby Dick as EPUB) – measure a larger sample.
- OPEN: other media – decided that they are to follow (maintainer); formats and order are not.
- OPEN: decision of the falkOSS shareholders to take neforgeso on as a project; the foundation.
- OPEN: whether it helps or harms an operator before the law that nobody picks the single works on a shelf – legal advice.
- OPEN: whether Arti can offer onion services safely enough; its own guide still warned of serious problems when checked.
