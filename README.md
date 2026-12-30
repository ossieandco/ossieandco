I'm George, a software engineer in London. I build and run products end to end: iOS apps in Swift, web front ends in TypeScript, and backends in Python on PostgreSQL.

Most of my work is commercial and private, so what is public here is mainly fixes to other people's projects.

### Some of the things I've built

- [Littleways](https://apps.apple.com/app/id6825083879), a walking app for iPhone. It keeps a map of the streets you have covered and plans loops over ground you have not. SwiftUI, SwiftData, CloudKit, MapKit and StoreKit 2.
- A church automation platform, in production at a group of parishes in Kent. Next.js and TypeScript front end; FastAPI, SQLAlchemy and PostgreSQL behind it, with Celery workers on Redis.

### Recent open source

**[Samae #52](https://github.com/Mikasa-san/Samae/pull/52)** (merged)

A feature was failing with a permission error on recent iOS versions even though every visible permission looked right. I traced it to a sandbox rule that the app's access token did not cover, fixed the grant, and wrote up the cause.

**[lara-f2 #238](https://github.com/Ping-2o/lara-f2/pull/238)** (open)

Got a core feature working on a new device where it had never run. It turned out to be five separate faults stacked on top of each other, found one at a time from crash logs. The same pull request adds home screen page animations that follow the scroll position, an approach since credited by [Cyanide](https://github.com/kolbicz/Cyanide-terminus/blob/ca12b95db111858c7dea52c29d280b87c8a2276a/README.md?plain=1#L447).
