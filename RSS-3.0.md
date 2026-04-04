## RSS 3.0 Mechanisms
### Voting Mechanism
```
Content-Type: multipart/mixed; boundary="VOTE-1"

--VOTE-1
Content-Type: text/plain
X-RSS3-Item: vote
X-IP-Block: 10.42.0.0/16
X-Proposal-ID: 2026-04-04-17
X-Vote: approve

I support this change.

--VOTE-1--
```

### Upload Manifest Mechanism
```
manifest.rss3
file1.png
file2.txt
draft.md
```

### Upload Payload Mechanism
```
Content-Type: multipart/mixed; boundary="MANIFEST"

--MANIFEST
Content-Type: text/plain
X-RSS3-Item: bulk-upload
X-IP-Block: 2600:1700:abcd::/48
X-File: file1.png
X-Target: images/flowers

This file is a chrysanthemum photo.

--MANIFEST
Content-Type: text/plain
X-File: draft.md
X-Target: drafts/poetry

Draft of the new page.

--MANIFEST--
```

### Architecture
```
All edits, uploads, proposals, votes, and governance actions must be encoded as RSS 3.0 MIME messages.

Reference:  
Aaron Swartz, RSS 3.0 Draft Specification (2002)  
https://web.archive.org/web/20021202054843/http://www.aaronsw.com/2002/rss30

All SSH-submitted edits must be RSS 3.0 MIME messages.  
Required headers include:

X-RSS-Item: edit  
X-IP-Block: <subnet>  
X-Page: <target page>  
X-Action: create | modify | delete

The body contains the new content.  
Attachments are additional MIME parts.

## SMTP-Based Governance

All votes, proposals, and disputes must be RSS 3.0 MIME messages.

Example headers:

X-RSS-Item: vote  
X-Proposal-ID: <id>  
X-IP-Block: <subnet>  
X-Vote: approve | reject

All ballots are archived as RSS 3.0 feed items.

## SFTP-Based Bulk Uploads

All SFTP uploads must include a manifest.rss3 file encoded as a multipart MIME document.

Required headers include:

X-RSS-Item: bulk-upload  
X-IP-Block: <subnet>  
X-File: <filename>  
X-Target: <wiki path>

The manifest describes all files in the upload directory.

All content must use RSS 3.0 as defined in the Aaron Swartz RSS 3.0 Draft Specification (2002).  
No XML, JSON, plaintext, or HTTP forms are permitted.
```

### Wiki
Use IP-address neighborhoods, non-HTTP mechanisms for all operations, and RSS 3.0 MIME-based payloads for all content.

#### RSS 3.0 Draft Specification (Aaron Swartz, 2002)  
https://web.archive.org/web/20021202054843/http://www.aaronsw.com/2002/rss30

* The association operates entirely online.  
* Membership is determined by IP-address neighborhoods (CIDR blocks).  
* All content is stored in a wiki.  
* All edits, uploads, proposals, and governance actions must be transmitted using non-HTTP mechanisms.  
* All payloads must be encoded as RSS 3.0 MIME messages.
* Membership is implicit and based on IP-address blocks.
* Each CIDR block functions as a micro-chapter.
* No accounts, usernames, or profiles.
* Identity is determined by the source IP and RSS 3.0 headers.

All operations must use one of the following:
* SSH
* SMTP
* SFTP

HTTP is not permitted for any write operations.

All payloads must be encoded as RSS 3.0 MIME messages as defined in the RSS 3.0 Draft Specification.

#### RSS 3.0 characteristics:
* Feeds are multipart MIME documents.
* Each item is a MIME part.
* Metadata is stored in MIME headers.
* Content is stored in MIME bodies.
* Attachments are additional MIME parts.

Edits to wiki pages are submitted through SSH.

#### Requirements:
* The SSH gateway accepts only RSS 3.0 MIME messages.
* Required headers:
  * X-RSS-Item: edit
  * X-IP-Block: <subnet>
  * X-Page: <target page>
  * X-Action: create | modify | delete
* The body contains the new content.
* Attachments are additional MIME parts.
* The incoming IP must match the X-IP-Block header.

Proposals, votes, and disputes are transmitted via email.

#### Requirements:
* All governance actions must be RSS 3.0 MIME messages.
* Required headers:
  * X-RSS-Item: vote | proposal | dispute
  * X-IP-Block: <subnet>
  * X-Proposal-ID: <id>
  * X-Vote: approve | reject (for votes)
* The body contains the justification or commentary.
* All ballots are archived as RSS 3.0 feed items.

Bulk content is uploaded through SFTP.

#### Requirements:
* Each upload directory must contain a manifest.rss3 file.
* The manifest must be a multipart MIME document.
* Required headers:
  * X-RSS-Item: bulk-upload
  * X-IP-Block: <subnet>
  * X-File: <filename>
  * X-Target: <wiki path>
* Each file referenced in the manifest must be present in the directory.

The system enforces subnet-level responsibility.

#### Mechanisms:
* SSH keyrings are shared per subnet.
* SMTP ballots require multiple confirmations from distinct IPs within the same block.
* SFTP uploads are throttled or quarantined if a subnet misbehaves.
* All actions are logged as RSS 3.0 feed items for auditability.

#### The system maintains multiple RSS 3.0 feeds:
* subnet-activity.feed
* governance.feed
* uploads.feed
* disputes.feed
* policy-changes.feed

#### All feeds are MIME-based and append-only.

* All operations must use SSH, SMTP, or SFTP.
* All payloads must be encoded as RSS 3.0 MIME messages.
* All identity and governance is based on IP-address neighborhoods.
* All content is stored in a wiki.
* No HTTP write operations are permitted.


## RSS 3.0 Spec
<pre>
RSS 3.0
Introduction (you should probably read it first). This spec is not yet finalized. Feedback appreciated.

Format
An item consists of a series of lines separated by "\n".

Each line is a series of letters, numbers, "-", "." or "_" (called the name) followed by ": " followed by a series of characters (called the value). No two lines should start with the same name. If a line starts with a space or tab character, then it is a continuation of the value on the previous line. The newline in between is preserved. UTF-8 encoding is always used.

An item ends at the first blank line (that is, a line with no characters).

Document
An RSS 3.0 document consists of one head item followed by zero or more body items.

Head
The head is an item. Names for the lines are globally assigned. Names are case-insensitive. The assigned names are:

title
description
link
generator
errorsto
creator
created
last-modified
language
rights
license
guid
uri
subject

Most properties refer to the whole feed in adddition to the item. i.e. last-modified is the last-modified date of the feed.

Body
The body is a series of zero or more items. Names for the lines are globally-assigned and case-insensitive. The assigned names are:

title
description
link
generator
creator
created
last-modified
language
rights
license
guid
uri
subject
Tokens
title
The title of the item.
description
A short description of the item.
link
A link to the item.
generator
The person or program that generated the item.
errorsto
An email address, optionally followed by a space and a name, of the person to send error reports about the feed to.
creator
An email address, optionally followed by a space and a name, of the person who created the item.
created
The date (in W3CDTF format) the item was created.
last-modified
The date (in W3CDTF format) the item was modified.
language
The language of the item, using the language tag format specified in RFC 3066.
rights
The copyright statement for the item.
license
A URI for the copyright license of the item.
guid
A globally unique identifier for the item.
uri
A globally unique identifier in the form of a URI for the item.
subject
The topic of the item.
Example
title: RSS 3.0 News
description: Latest updates on RSS 3.0.
link: http://www.aaronsw.com/2002/rss30
creator: me@aaronsw.com Aaron Swartz
errorsTo: me@aaronsw.com Aaron Swartz
language: en-US

title: Spec Introduced
created: 2002-09-06
guid: 00795648-C1E0-11D6-9AA6-003065F376B6
description: 
 The spec was introduced to the world.
 
 A few people noticed.

Title: Zooko Likes It
Created: 2002-09-06
GUID: 0894CB2F-C1E0-11D6-9649-003065F376B6
Description: Zooko says he likes the spec.
</pre>

https://rssgizmos.com/feedage.html