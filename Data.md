## General concepts
`ColabEntity` is a simple interface which depicts persisted object that may be exchanged with clients.

All entities have
* an identifier
* tracking data (by who and when it was created, updated, erased)
* a deletion status (is it in bin or ready to be permanently deleted)
* permission data (can the current user read, update, create, delete)
* a json discriminator (to serialise / deserialise data between the client and the server)

Some entities have 
* an index (for sorting)
* channels definition (to propagate through websocket)


## User and account

A `User` (the human using the platform) can have several `Account` for authentication. For the moment, there exists only `LocalAccount`. It was designed so that we can easily add Switch EDU-ID accounts, GitHub accounts or Wegas accounts authentication.

`HttpSession` store session data so that people do not need to authenticate too often.

We designed a `NotificationChannel` concept so that people are notified of changes via email, Telegram, ... This is not implemented.


## Project and card
The main concepts are `Project` and `Card`. `Project` is the entry point. A project has cards, which structure the data.

A `Card` has a `CardContent` and related `Resource`. The content is the left part of the screen. It can contain text, url links, images, tables. It is the important part of the data. On the right part of the screen, there are the resources that can help to fulfil the content.

We designed a `CardType` concept, so that each card has a source of knowledge that can be shared between projects. It is implemented, but hidden because too complex.


## Resource and document

The real knowledge is stored in `Document`. `CardContent` and `Resource` contain `Document`. The document content itself is stored in YJS and mongo DB. 


## Link

The cards can be linked by an `ActivityFlowLink`, defining that a card must be processed before another.

`StickyNoteLink` were designed to add cross references from cards, card contents, resources and documents to a card. It is implemented on the back-end side, but not on the front-end side.


## Team

A user has access to a project through a `TeamMember` or an `InstanceMaker` (has access to a model so that he can create a project copying / referencing the model).

`TeamMember` can be 
* `owner` of the project (all rights)
* `internal` (read + write access on cards and resources)
* `guest` (read access only)

`Assignment` defines the duty of a `TeamMember` on a `Card`.


## Token

A `Token` grants access to a specific action : 
* invitation to a project
* sharing of a model
* sharing of a project or a specific card

* verify local account mail
* reset local account password

A token is sent by e-mail or given with a URL.


## Cron job

For monitoring purpose, `CronJobLog` hold the last runtime of the scheduled jobs :
* save activities timestamp
* drop expired http sessions
* clean url metadata cache
* (database backup not implemented)