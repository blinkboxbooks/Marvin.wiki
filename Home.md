# Marvin

Marvin is blinkbox Books' book ingestion system. It collects epubs, covers and ONIX files (industry standard book metadata XML documents) and creates editable, auditable records for books and contributors (authors, editors etc) such that any individual asset can be reprocessed in any order idempotently any number of times, with the minimum of storage.

![Service Overview](wiki/img/service-overview.png)

## Quick overview

1. Sources (publishers and publisher aggregators) deliver their assets by (S)FTP, each publisher has their own jailrooted folder on a filesystem shared with a [watcher](https://github.com/blinkboxbooks/watcher).
2. The [watcher](https://github.com/blinkboxbooks/watcher) detects the type of file delivered, stores them using the [storage service](https://github.com/blinkboxbooks/storage-service), and publishes a message to the _Marvin_ exchange with headers suitable for the various processors to collect them.
3. The various processors ([onix2 processor](https://github.com/blinkboxbooks/onix2-processor), epub verifier, epub generator, sherlock, [cover processor](https://github.com/blinkboxbooks/image-service) etc) process relevant messages and emit book metadata messages.
4. The [ingestion metada service](https://github.com/blinkboxbooks/magrathea) aggregates all book metadata grouping by ISBN and source, enables editing of records by content managers, and ultimately emits complete book and contributor records to the shop on the _Shop_ exchange.

### More detail

The watcher waits for files to be delivered from the sources (publishers/aggregators) by (S)FTP and emits a _file.pending_ [message](Messaging.md) with an appropriate _referenced-content-type_ header depending on the file delivered.

The processors accept these messages (as routed by content type) and process the file, if necessary storing publicly accessible assets using the storage service. In particular the epub-generator gathers a key and a key id from the [key service](https://github.com/blinkboxbooks/key-service), and stores the now encrypted inbound ePub.

Each of these processor services then emit [messages](Messaging.md); _file.rejected_ when the inbound file is deemed to be partially or totally invalid, _book.metadata_ containing tokens referencing stored assets or _book.metadata_ and _contributor.metadata_ if details about book (eg. title, author, genres etc) have been extracted. (The [schema definitions](https://github.com/blinkboxbooks/schemas) for those messages may be useful in understanding their content)

These messages are collected by the ingestion metadata service, stored, and merged into a single metadata resource per ISBN/source grouping. Individual metadata documents are prioritised primarily by preference then secondarily by timestamp so that information our content managers enter overrides that delivered by a source, which in turn would override information delivered by a source at an earlier time.

When a book or a contributor has new information merged into its record, a message is sent to the shop(s) with the full details now considered to be current. Book records are slightly amended to include a distributionStatus element, which includes information about reasons why a book should be considered unsellable (eg. missing ePub, missing cover, no usable price etc.)

Books are delivered to the shop(s) even when they are deemed unsellable as customers who have bought a book while it was sellable still have the right to download it and retrieve data about it even after it is no longer sellable.
