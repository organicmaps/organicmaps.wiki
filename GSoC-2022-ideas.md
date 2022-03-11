# Google Summer of Code 2022 Ideas

Please find below the preliminary list of ideas we would like to explore during this season of Google Summer of Code. The list is not comprehensive. Please feel free to suggest any new ideas and features. GitHub issues with ["Enhancement" label](https://github.com/organicmaps/organicmaps/issues?q=is%3Aopen+is%3Aissue+label%3AEnhancement) can be used for inspiration. Please join [the community](https://github.com/organicmaps/organicmaps#feedback) to ask questions and discuss ideas.

You can apply to the program [here](https://summerofcode.withgoogle.com/programs/2022/organizations/organic-maps).

## Android Auto support

Android Auto is a system that integrates an Android device into a car entertainment system. The project is about adding Android Auto support for the Organic Maps app. At the moment, only CarPlay for iOS is supported.

**The definition of done:**

- Users can use Organic Maps in Android Auto mode in a car for navigation.

**Estimate**: hard, 350 hours

**Required skills**: Java (Android)

**Mentors**: [@rtsisyk](https://github.com/rtsisyk/), [@biodranik](https://github.com/biodranik/)

**References:**

- https://www.android.com/auto/
- https://github.com/organicmaps/organicmaps/issues/679
- https://support.google.com/androidauto/answer/6348019?hl=en

## The Track Recorder for Android

The ability to records tracks is the one of most asked features from our community. Previous versions of the app had a background track recorder activated in the Settings menu. This recorder has stopped working on Android 8+ due to new background restrictions introduced in the system. This project is about creating a new, full-featured track recorder that can work in the background and save recorded tracks to Bookmarks.

**The definition of done:**

- A user can start and stop the recording of his movements.
- A track is recorded in the background even when a device is locked.
- A user can see that the track is recording, and can always pause/resume/stop it.
- The battery is not drained quickly, so users can finish their journey.
- A recorded track is displayed on the map and added to the bookmarks.

**Estimate:** medium, 175 hours

**Required skills:** a bit of C++ for the core part, Java (Android) and Swift/Objective C (iOS) for the UI part

**Mentors:** [@rtsisyk](https://github.com/rtsisyk/), [@biodranik](https://github.com/biodranik/)

**References:**

- https://github.com/organicmaps/organicmaps/issues/2147
- https://github.com/organicmaps/organicmaps/issues/512

## GPX Format Support

Organic Maps already has good interoperability with KML/KMZ formats. Users can export their bookmarks to use in other applications. Bookmarks and tracks created by other applications, such as Google Maps, can be imported into Organic Maps as well. This project is about adding support for another popular format, GPX. GPX is widely used by GPS trackers and the track recording software on Android/iOS.

**The definition of done:**

- Users can import and export bookmarks and tracks in GPX format
- Imported bookmarks and tracks are properly displayed on the map and in the Bookmarks dialog

**Estimation:** medium, 175 hours

**Required skills:** C++

**Mentors:** [@vng](https://github.com/vng/), [@biodranik](https://github.com/biodranik/)

**References:**

- https://github.com/organicmaps/organicmaps/issues/624
- https://en.wikipedia.org/wiki/GPS_Exchange_Format
- https://en.wikipedia.org/wiki/GeoJSON
- https://en.wikipedia.org/wiki/Keyhole_Markup_Language

## Alternative Routes

Organic Maps has turn-by-turn walking, cycling, and car navigation with voice guidance. The primary limitation is that only one route variant is provided by the planner. This project is about adding support for alternate routes.

**The definition of done:**

- A user can choose from up to 5 alternative routes during planning the trip by selecting them on the map.
- Each route uses different criteria: the fastest one, the shortest one, with fewer (left) turns, etc.

**Estimate:** hard, 350 hours

**Required skills:** C++

**Mentors:** [@vng](https://github.com/vng/), [@biodranik](https://github.com/biodranik/)

**References:**

- https://github.com/organicmaps/organicmaps/issues/1183

## Public Transport Support

Currently, the app only supports subways in major cities. You can finish implementing the experimental feature of GTFS public transport and use it inside the Organic Maps app. It includes all transit types defined by [GTFS](https://developers.google.com/transit/gtfs/reference) specification: bus, train, ferry, aerial lifts of different kinds, trolleybus, and much more. This project is about getting a general-available version of the app with the support of all GTFS public transport types.

**The definition of done:**

- New kinds of public transport (bus, train, ferry, aerial lifts, etc.) are available at least in one city or region.
- The public database for that city is constantly updated in an automated manner by using a script.
- The same approach/architecture can be scaled and used for any other worldwide region or city.

**Estimate:** hard, 350 hours

**Required skills:** Python, C++, GTFS

**Mentors:** [@vng](https://github.com/vng/), [@biodranik](https://github.com/biodranik/)

**References:**

- https://github.com/organicmaps/organicmaps/blob/master/docs/EXPERIMENTAL_PUBLIC_TRANSPORT_SUPPORT.md
- https://developers.google.com/transit/gtfs
- https://cdn.organicmaps.app/subway/index.html
- https://github.com/organicmaps/organicmaps/issues/790
- https://github.com/organicmaps/organicmaps/issues/837

## Other Ideas

Please check [GitHub Issues with "Enhancement" label](https://github.com/organicmaps/organicmaps/issues?q=is%3Aopen+is%3Aissue+label%3AEnhancement).

