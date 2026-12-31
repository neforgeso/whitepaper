---
title: neforgeso
subtitle: "The library that does not forget"  # quoted: a tagline may contain a colon; new-project refuses " and \
version: "0.14"
status: Draft
---

> [!NOTE]
> Written anew on 2026-12-30 after the whitepaper rule of falkoss/starterpack (docs/practices.md, "The whitepaper"): why
> and where to, not how far. The former version (0.12) is in this repository's history; its principles in full, how the
> library is to work, the pilot and the steps are now in the main repository (`docs/design.md`, `docs/roadmap.md`). Decided
> by the maintainer on 2026-12-27 and 2026-12-28: no cryptocurrency; what many nodes or strong ones want to keep cannot be
> deleted; falkOSS first, a foundation later, forks welcome; no state decides; consent of authors for official operators.
> Notes like this one and the section "Open points" stay in the Markdown only – the PDF leaves them out. Statements that
> are not verified yet are marked **OPEN**.

*This paper says why neforgeso exists and what it wants to become. What it can do today is in the
[main repository](https://github.com/neforgeso/neforgeso).*

## 1. The problem

Most of us have looked for something that used to be there. An article one wanted to read again. The page of a village
history society whose chairman has died. A journal in which one's own work once appeared. The address is still right, and
behind it there is nothing.

**Knowledge does not need an enemy to be lost.** It lies on one server, and one day nobody pays for it any more. Researchers
who went looking found 174 open access journals that had vanished from the web between 2000 and 2019, from all fields and
regions [1]. Everyone had been free to read them. To see to it that they last was, it seems, nobody's task. In a sample of
more than seven million scholarly works, about 28 % appeared to be kept in none of the archives examined [2].

**Sometimes it does have an enemy.** From April 2017 to January 2020, for 991 days, Wikipedia could not be reached in
Turkey in the usual way [3]. The encyclopaedia was unharmed; it had been cut off, and one address was enough for that.
Where reading itself is watched, it is worse still: there, whoever asks a server for a certain title has to reckon
with someone taking note of it.

**And sometimes it is only bad luck.** On 9 October 2024 the Internet Archive was attacked. Four days passed until its memory of
the web was back, and twelve until archive.org could at least be read again [4]. That is no reproach. The Internet Archive is one
of the great libraries of our time, and the search for the vanished journals relied on it [1]. But if so much
hangs on one house, its bad day is everybody's bad day.

**And sometimes the copy was never one's own.** In July 2009 people who had bought two novels by George Orwell for
their Kindle found them gone. The seller had not had the rights to these editions, so Amazon deleted them from the
devices and refunded the price [5]. One of the two was *Nineteen Eighty-Four*. Nobody could have taken a printed book
from the shelf that way.

The obvious answer is: make copies. It is only half an answer. Copies that nobody checks decay without anyone noticing.
Copies that nobody counts are missed only when the last one is gone. And a heap of files without a catalogue is not a library:
nobody finds the book in it, or can say whether it is the right edition.

What is missing is not storage. It is somebody who notices.

## 2. How it came to this

For centuries books survived because there were many of them. In February 1791 Thomas Jefferson wrote to a collector of old
documents that one should save what remains "not by vaults and locks", but by multiplying the copies until no accident could reach
them all [6]. Nobody had to organise that. Every library that bought a book was, without intending it, a further safe place for it.

In May 1933 students in Germany burned tens of thousands of books [7]. A year later exiles in Paris opened a library
that collected what had been banned and burned [8]. It could be done because the fires had reached one country, and
the books stood in others, too.

Where the state did not want a book, its readers took over. In the Soviet Union people typed forbidden texts through several
layers of carbon paper and gave the copies to friends, who typed them again. If the police found such pages, they could mean
arrest [9]. It was slow, full of typing errors, and could hardly be stopped: there was no place where one could have switched it
off.

Then came the net, and with it an old dream seemed fulfilled. In 1971 Michael Hart typed the American Declaration of Independence into
a mainframe in Illinois and founded Project Gutenberg on a simple thought: what has once been entered into a computer can be copied
without limit, so everybody can have a copy [10].

It turned out otherwise. Just because everyone *can* have a copy, hardly anyone does. Why keep a book if it is a click
away? In place of a thousand shelves came one address. We gained that a book can be read everywhere at once, and lost,
almost unnoticed, **the thousand other places where it used to stand**.

Libraries were the first to see it. LOCKSS, begun at Stanford, brought the old principle into the new world: libraries keep copies of
their own, compare them with each other regularly and repair the damaged ones [11]. That thought is right. It has only not yet
reached those who have no library behind them.

## 3. What there is today

**LOCKSS and CLOCKSS** are the great model. In CLOCKSS twelve storage nodes at academic institutions around the world audit each other,
and if a publication is no longer to be had, the archive can open it to all under a free licence [12]. This is careful, proven work for
scholarly publications, carried by publishers and institutions. A novel, a village chronicle or a banned poem is not
what it was made for.

**The Internet Archive** collects with a breadth nobody else achieves. It is one organisation, and must be able to do
everything that one organisation has to: pay, defend itself in court, repel attacks. neforgeso does not want to
replace it. It wants such houses to have neighbours.

**Kiwix** takes the opposite way and brings Wikipedia, the books of Project Gutenberg and much more to where there is no internet: to
remote villages, refugee camps, ships [13]. Whoever has such a copy has it, whatever happens to the net. But no copy knows of the
others, and nobody counts them.

**Networks without a centre** have solved the finding, but not the keeping. The documentation of IPFS says plainly that nothing in it is
guaranteed to stay available for good; what nobody holds on to is cleared away [14]. Freenet's own whitepaper likewise names it as an
unsolved problem that what nobody asks for can vanish from every device [15]. That is exactly backwards for a library. The book
that no one has asked for in ten years is the one that needs it.

**Arweave** promises to keep what others clear away: pay once, store forever. The fee goes into a common fund in the
network's own currency, and those who store are paid from it over time [16]. It is a serious answer to the right
question. But it rests on the hope that the currency keeps its worth and storage keeps getting cheaper. And whoever
has nothing to pay with cannot have anything kept.

Each of these projects solves a part, and neforgeso wants to learn from all of them and, where possible, work with them. What we have not
found is the whole: works that everyone can check, catalogues among which one can choose, copies that are counted and replaced, and a
library that still works without the internet.

## 4. The idea

neforgeso does not ask how to build something that never fails. Machines break, people lose interest, addresses are
blocked. It asks: **can the library be rebuilt from what is left?** From a disk in a school, a computer in another country, a
stick in a drawer.

Many people each keep a part of it, and the whole takes care that no part becomes rare. These are its principles:

- **A work is what it is.** Every book is named by its own fingerprint, computed from its content. Whether a copy is genuine
  can be seen from the copy itself, no matter who hands it over. Nobody has to be trusted for that.
- **Keeping and choosing are two things.** Storage is spread over many. What belongs in a collection, and what is said about it, is decided
  by libraries and groups who sign their catalogue with their name. There may be many catalogues, and they may disagree. Readers
  choose whom they trust.
- **Somebody notices.** Whoever keeps works promises it in public, for a whole shelf. The others check and count, and if there are too few
  copies, someone steps in. Copies stand with people independent of each other and in several countries, because a law can reach all
  the shelves of one country at once.
- **Keeping is the vote.** Everyone may give up their own copy; nobody can delete that of another. There is no switch for all. A work
  lasts as long as somebody wants it to, and one sponsor is enough to begin with. Otherwise only what is popular would remain.
- **No state decides what may be read.** What is forbidden in one country today is taught in the schools of another. A ban can cost a work its
  places in one country; it does not remove it from the library.
- **Authors matter more than nations.** The library begins with what is free to share, and asks for consent where a
  work is protected. A banned author who wants to be read is welcome. This binds everyone who runs a catalogue or a
  node in the name of neforgeso. The protocol itself cannot check permission: it would need someone who grants it, and
  whoever holds that switch can be put under pressure. So all who keep something answer for it themselves.
- **Nobody has to be a hero.** The copies that count are kept by those who can stand up for it openly. Promises name shelves, not titles,
  and whoever reads is not made into a distributor. Whoever keeps something in silence is not asked about it.

There are limits, too. Two things no official catalogue of neforgeso lists, whatever a country's law may say: depictions of the
sexual abuse of children, and private data that exposes people against their will. And neforgeso promises nobody safety that it
cannot give: as long as it has not been examined independently, no one in danger should rely on it.

A library that does not forget owes something to people who want to be forgotten. It keeps what was published for
everyone, not what was dragged out about someone. If such a thing gets in by mistake, the official catalogues drop it,
say publicly that they removed something and why, without a word on what it was, and ask those who keep a copy to let
it go. They cannot force anyone. That is the price of a library without a switch, and it is better to say so than to
promise otherwise.

There is no currency in it, and nothing to be earned by keeping a book. A library that lives on rewards ends with them.

neforgeso does not start from nothing. Keys, signatures and the storing of files under their fingerprint come from
[kernoid](https://github.com/kernoid/kernoid), the common foundation of the falkOSS projects. What neforgeso adds is
what a library needs: catalogues, promises, and the counting of copies.

## 5. The vision

In a village school there is a small box on a shelf, no bigger than a dictionary. It holds more books than the county library ever had,
the catalogue with them and the program to read them. The internet has been down for three days. In the school nobody has noticed.

A woman in Portugal gives a corner of her disk to it. She has no idea which books are there, only that they are two shelves of a
catalogue whose makers she trusts. One night a computer in Norway falls silent. Within weeks others have taken over what it kept.
She learns of it from a short line: *all copies complete*.

A linguist has recorded the last eleven speakers of a language. Their archive has funding for three more years. Now it no longer
hangs on that. It is enough that somebody, somewhere, thinks these voices ought to remain.

An author's first book has been out of print for twenty years. The publisher is gone, the rights are theirs again, and
no shop sells it any more. They give it to the library, with one sentence of consent. The next morning it stands in
three countries.

A novel is banned. It disappears from the shops, the libraries, the websites of the country. In the library it is
noted that some copies have dropped out, and others elsewhere have taken their place. In the catalogue nothing changes. And a girl reads it
at night, from a stick that a friend gave her, as others before her once read pale carbon copies.

Once a year the attempt is made in public: people who did not build it try to raise the library again from what is left. If it fails,
that is published, too. It is the only honest proof there is.

It begins with the written word, because it is so small: the text of a novel often takes less space than a single
photo from a phone. Sounds, pictures and films can follow; for them, too, it holds that somebody has to keep them.

At some point it should no longer matter who began it. The rules are published, others write programs of their own for them, a
foundation looks after what is common, and if it goes astray, people carry on without it. **That is the aim: a library
that belongs to no one, that no one can switch off, and that nobody has to keep alone.**

Whether it succeeds depends less on software than on people: on a few dozen who begin, and many who each keep a little. If all of them give up a
work, it is gone. That is intended. A library is not what a machine stores. It is what people want to keep.

## 6. Why free and open

A library that no one can switch off must not have an owner who could be made to do it. That goes for those who write the program, too.
Rules and source code are therefore open, and anyone may carry them on, even against our opinion.

It is also a question of trust. A program that asks people in difficult countries to entrust it with something has to show what it does. Not
once, on a poster, but in every line, to anybody who wants to check.

And it is a question of time. Books outlast companies, and mostly also the programs with which they were once read. What is to be opened in
a hundred years must not depend on a secret of today.

neforgeso is therefore free software. It is published by [falkOSS](https://falkoss.org), which is being founded to
work for the common good and measures itself against its [manifesto](https://github.com/falkoss/manifesto). falkOSS
begins it and does not own the library. Later a foundation is to look after what is common.

The program and its protocol library are under AGPL-3.0-or-later, so that improvements stay free for all. The
description of the protocol is under CC BY 4.0, so that others can write a program of their own. The works keep the
rights they have. To be kept here does not make a book free, and every catalogue says what may be done with it. One
edition, everything included, no telemetry. A library does not report on its readers.

## 7. The name

```
forgesi    Esperanto   → to forget
forgeso    Esperanto   → forgetting
ne + forgeso           → neforgeso
```

*neforgeso* is Esperanto. *Forgesi* is to forget, *forgeso* is forgetting, and *ne* is not: neforgeso is not
forgetting – what a library is for. The forget-me-not is called *neforgesumino* [17], which is why one blooms in the crown of
the tree in the logo. Say *ne-for-GE-so*, with a hard g as in *get* [18].

The mark is a tree whose crown is a cloud: knowledge kept in many places, and rooted all the same. Its trunk is made
of three books. The outer two grow into branches and roots, the blue one in the middle is the stem of the
forget-me-not. Around the crown a ring joins four smaller flowers, the people who keep the copies. None of them holds
the tree alone.

## Sources

Web pages retrieved on 2026-12-30 unless noted otherwise.

[1] M. Laakso, L. Matthias, N. Jahn, *Open is not forever: a study of vanished open access journals*, 2021; abstract.
<https://arxiv.org/abs/2008.11933>

[2] M. P. Eve, *Digital Scholarly Journals Are Poorly Preserved: A Study of 7 Million Articles*, 2024; abstract (27.64 % of 7,438,037
works; not every archive was examined, and the repositories of universities are left out). <https://doi.org/10.31274/jlsc.16288>
(retrieved 2026-12-28)

[3] NetBlocks, *Turkey restores access to Wikipedia after 991 days*, 15 January 2020.
<https://netblocks.org/reports/turkey-restores-wikipedia-access-QyKp568D>

[4] Internet Archive, *Internet Archive Services Update: 2024-10-21*.
<https://blog.archive.org/2024/10/21/internet-archive-services-update-2024-10-21/>

[5] D. Pogue, *Some E-Books Are More Equal Than Others*, The New York Times, 17 July 2009, with the editor's note on the
unauthorized editions.
<https://archive.nytimes.com/pogue.blogs.nytimes.com/2009/07/17/some-e-books-are-more-equal-than-others/>

[6] Thomas Jefferson to Ebenezer Hazard, 18 February 1791, quoted in *Thomas Jefferson Describes Printing as a Way to Preserve
Information*, History of Information. <https://historyofinformation.com/detail.php?id=432>

[7] United States Holocaust Memorial Museum, *Book Burning*, Holocaust Encyclopedia.
<https://encyclopedia.ushmm.org/content/en/article/book-burning>

[8] N. von Merveldt, *Books Cannot Be Killed by Fire*, Library Trends, 2007; abstract, on the German Freedom Library in Paris,
founded in 1934. <https://doi.org/10.1353/lib.2007.0026>

[9] *Samizdat*, Encyclopedia.com, with articles by B. Nathans (Encyclopedia of Modern Europe) and N. Lupinin (Encyclopedia of Russian
History).
<https://www.encyclopedia.com/history/modern-europe/russian-soviet-and-cis-history/samizdat>

[10] Project Gutenberg, *History and Philosophy*. <https://www.gutenberg.org/about/background/history_and_philosophy.html>

[11] LOCKSS, *How LOCKSS Works* and *About*. <https://www.lockss.org/use-lockss/how-lockss-works>, <https://www.lockss.org/about>

[12] CLOCKSS, *How CLOCKSS Works*. <https://clockss.org/how-clockss-works/>

[13] Kiwix, *About*. <https://kiwix.org/en/about/>

[14] IPFS, documentation, *Persistence, permanence, and pinning*. <https://docs.ipfs.tech/concepts/persistence/>

[15] *Freenet*, whitepaper of 9 November 2026, "Durable storage of cold state" and "Open Problems".
<https://freenet.org/pdf/freenet-whitepaper.pdf>

[16] Arweave, documentation, *Motivation* and *Overview*. <https://docs.arweave.org/developers/development/motivation>,
<https://docs.arweave.org/developers/development/overview>

[17] Reta Vortaro, article *forges/i* (with *forgeso* and *neforgesumino*).
<https://www.reta-vortaro.de/revo/art/forges.html>

[18] Fundamento de Esperanto, grammar, English edition (alphabet; rule 10, the accent).
<https://www.akademio-de-esperanto.org/fundamento/gramatiko_angla.html> (retrieved 2026-12-28)

---

## Open points

- OPEN: liability of those who keep works and of those who publish the software, and personal data in works (GDPR) – legal advice.
- OPEN: talks with LOCKSS, Kiwix and Freenet: whether the systems can work together, and whether LOCKSS suits small nodes run by
  volunteers.
- OPEN: "what we have not found is the whole" – the search was not complete.
- OPEN: Jefferson's letter is quoted from a secondary page; the edition of his papers (Founders Online) could not be read automatically.
- OPEN: how small the written word is (section 5) – sixty books taken at random from Project Gutenberg have 0.43 MB
  on average (measured 2026-12-28), books from publishers have not been measured; how large a share of all literature fits on how many disks is not known.
- OPEN: decision of the falkOSS shareholders to take neforgeso on as a project; which foundation, and when.
- OPEN: asking those who keep a copy to let private data go (section 4) is new here; the protocol does not describe it
  yet, and whether it is enough under the GDPR needs legal advice.
