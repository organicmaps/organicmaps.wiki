- [Program](#program)
- [Participating](#participating)
- [Ideas](#ideas)
  - [Website update](#website-update)
  - [Improve GTFS OSM public transport matcher](#improve-gtfs-osm-public-transport-matcher)
  - [Run Organic Maps on Wear OS](#run-organic-maps-on-wear-os)
  - [Improve OpenStreetMap Editor](#improve-openstreetmap-editor)
  - [Map styles for driving, hiking, cycling, public transport](#map-styles-for-driving-hiking-cycling-public-transport)
  - [Satellite imagery support (1) - Prepare imagery data](#satellite-imagery-support-1---prepare-imagery-data)
  - [Satellite imagery support (2) - Render satellite imagery layer](#satellite-imagery-support-2---render-satellite-imagery-layer)
  - [Navigate/follow a saved/imported/recorded track](#navigatefollow-a-savedimportedrecorded-track)
  - [Waterways Navigation and Routing (rivers, lakes, seas)](#waterways-navigation-and-routing-rivers-lakes-seas)
  - [Alternative Routes](#alternative-routes)
  - [Bookmarks Backup to Google Drive on Android](#bookmarks-backup-to-google-drive-on-android)
  - [Opening Hours Parser Revamp](#opening-hours-parser-revamp)
  - [CarPlay Improvements](#carplay-improvements)
  - [Photos from Wikipedia and Wikidata](#photos-from-wikipedia-and-wikidata)
  - [OpenStreetMap Editor Improvements](#openstreetmap-editor-improvements)
  - [Consolidate and normalize Planet's elevation data](#consolidate-and-normalize-planets-elevation-data)
  - [3D terrain and hillshades support in the core](#3d-terrain-and-hillshades-support-in-the-core)
  - [Desktop and mobile friendly UI for Linux and Windows](#desktop-and-mobile-friendly-ui-for-linux-and-windows)

Learn more about the GSoC program, stipends, and terms on the [official website](https://summerofcode.withgoogle.com/). Don't forget to send your proposals before the deadline.

# Program

- **2022** – [Organic Maps GSoC 2022](https://summerofcode.withgoogle.com/archive/2022/organizations/organic-maps)
- **2023** – [Organic Maps GSoC 2023](https://summerofcode.withgoogle.com/archive/2023/organizations/organic-maps)
- **2024** – [Organic Maps GSoC 2024](https://summerofcode.withgoogle.com/archive/2024/organizations/organic-maps)
- **2025** – [Organic Maps GSoC 2025](https://summerofcode.withgoogle.com/archive/2025/organizations/organic-maps)

# Participating

To participate in Google Summer of Code (GSoC), first ensure you meet the [eligibility criteria](https://summerofcode.withgoogle.com/rules), including being at least 18 years old and either enrolled in a degree program or a self-taught developer. Explore the list of project ideas below, choose one that aligns with your interests, and start contributing early by engaging with the community, understanding the codebase, and fixing small issues. Getting involved before the application process increases your chances of being selected and helps you build a strong foundation for your proposal. Please also read all [project's documentation](https://github.com/organicmaps/organicmaps/tree/master/docs).

## Proposals

- We expect students to deeply understand the task and all related issues.
- We're working on Organic Maps in our free time. We expect that you can work and do your own research independently, and we are ready to provide help and feedback on any uncertainties or discovered issues. 
- Your proposal should have as much information about you, as possible. Please send us your CV, link to your LinkedIn, or other portfolios.
- The proposal should show us that you understood the task correctly, and estimated/mentioned all related subtasks and issues.
- When preparing your proposal, clearly define the project scope, demonstrate your understanding of the problem, outline potential challenges, and provide a structured timeline. 
- The proposal should show us that you can finish the task in the given time. We favor those who can get things done.
- Any contributions outside of the GSoC scope are welcome. We plan to grow and build the best maps in the world, together.

# Ideas

Explore the [GitHub Issues](https://github.com/organicmaps/organicmaps/issues) for inspiration. Below are some ideas from the team, but you are welcome to suggest your own!

## Website update

The existing Organic Maps website needs a fresh and unique look, while keeping the structure and links/sections operational (or properly redirected).

Estimation and complexity may vary.

**Required skills**: Zola/Hugo static generators, Tera template, HTML, CSS, and a bit of JS may be helpful.

**Mentors**: [@biodranik](https://github.com/biodranik/), [@strump](https://github.com/strump/)

**References**:

- https://github.com/organicmaps/website
- https://www.getzola.org/
- https://keats.github.io/tera/

## Improve GTFS OSM public transport matcher

Organic Maps is developing Public Transport static and live GTFS schedules in the app, intending to provide reliable Public Transport routing later. [GTFS OSM Matcher](https://github.com/organicmaps/gtfs-osm-matcher) is a web tool that helps to connect bus stops in OSM with bus stops in GTFS feeds, by adding missing stops, correcting existing stops, fixing IDs, etc.

What's needed:
- Better, simpler UX. Any ideas welcome!
- Revise the list of supported regions, add the ability to view on a map, add real-time availability, add parts of the world (make regions hierarchical)
- Add map search / stop search
- Auto-complete in the tag editor
- Add loading and displaying related notes from OSM
- Mobile-friendly version (at least for viewing and basic reporting)

**Required Skills**: TypeScript, HTML, CSS

**Mentors**: [@kiselev-dv](https://github.com/kiselev-dv/)

**References:**

- https://github.com/organicmaps/gtfs-osm-matcher/


## Run Organic Maps on Wear OS

Some users prefer to use their watches for navigation or to control the map when on the go. And want to use Organic Maps instead of Google Maps that consumes too much battery.

**Required Skills**: Android Java, Wear OS device

**Mentors**: [@biodranik](https://github.com/biodranik/), [@AndrewShkrob](https://github.com/AndrewShkrob/)

**References:**

- https://github.com/organicmaps/organicmaps/issues/12030


## Improve OpenStreetMap Editor

There are [many open issues](https://github.com/organicmaps/organicmaps/issues?q=is%3Aissue%20state%3Aopen%20label%3AEditor) that can improve the OpenStreetMap.org quality and reduce the burden from volunteers.

While the priority is on the most complex ones, any improvements are welcome!

**Required Skills**: Android, or iOS, or C++

**Mentors**: [@biodranik](https://github.com/biodranik/), [@vng](https://github.com/vng/), [@AndrewShkrob](https://github.com/AndrewShkrob/), [@kirylkaveryn](https://github.com/kirylkaveryn/)

**References:**

- https://github.com/organicmaps/organicmaps/issues?q=is%3Aissue%20state%3Aopen%20label%3AEditor


## Map styles for driving, hiking, cycling, public transport

There are different scenarios for different users, we want to optimize our map styles (displayed places, roads, forests, etc.) to fit their needs.

**Mentors**: [@biodranik](https://github.com/biodranik/), [@dvdmrtnz](https://github.com/dvdmrtnz/), [@vng](https://github.com/vng/)

**References:**

- https://github.com/organicmaps/organicmaps/blob/master/docs/STYLES.md

## Satellite imagery support (1) - Prepare imagery data

There are many sources of satellite imagery data of different quality with different licenses. This task is about researching these sources, documenting them, creating necessary tools/toolchains to get/update the data, and normalizing/preparing the data to be served to our worldwide users.

**Estimation:** intermediate complexity, 175 hours

**Required skills**: Large data processing

**Mentors**: [@biodranik](https://github.com/biodranik/)

**References:**

- https://github.com/organicmaps/organicmaps/issues/618
- https://www.esri.com/en-us/arcgis/products/imagery-remote-sensing/capabilities/content
- https://gisgeography.com/free-satellite-imagery-data-list/
- https://eos.com/blog/free-satellite-imagery-sources/


## Satellite imagery support (2) - Render satellite imagery layer

This task is about downloading, caching, and rendering existing satellite imagery tiles in Organic Maps iOS/Android application. As a result, a user can optionally enable or disable the satellite imagery layer in Organic Maps while seeing other map objects on top of it.

**Estimation:** hard complexity, 175 hours

**Required skills**: C++

**Mentors**: [@biodranik](https://github.com/biodranik/) [@vng](https://github.com/vng/)

**References:**

- https://github.com/organicmaps/organicmaps/issues/618
- https://www.esri.com/en-us/arcgis/products/imagery-remote-sensing/capabilities/content
- https://gisgeography.com/free-satellite-imagery-data-list/
- https://eos.com/blog/free-satellite-imagery-sources/


## Navigate/follow a saved/imported/recorded track

This feature is useful when a journey is planned in advance, or in external services. Directions should be properly calculated in all cases, including the case when there is only partial (or no) map data available. This feature requires a lot of testing (but it should be fun, right? :)

**Estimation:** hard complexity, 175 hours

**Required skills**: C++

**Mentors**: [@biodranik](https://github.com/biodranik/) [@vng](https://github.com/vng/)

**References:**

- https://github.com/organicmaps/organicmaps/issues/1360
- Check how it is implemented in other apps


## Waterways Navigation and Routing (rivers, lakes, seas)

According to publicly available information, there are more than 2 million kilometers of waterways. Seas, rivers, and lakes are used by kayakers, fishermen, and locals.
Before a trip, especially a multi-day trip, it is important to plan a route, taking into account stops for rest and meals, overnight stays, refilling drinking water, refueling a motorboat, etc.

There is an idea to build routes and navigate waterways for the app. There is already an offline routing engine implemented in Organic Maps. It should be extended or carefully updated to support navigation over waterways.

**The definition of done:**

- It is possible to build a route on the water by setting start, end, and optional intermediate points
- It is possible to navigate on the water and see the current position and the remaining time/distance

Note: A production-ready UI requires Android and/or iOS development skills. It is possible to implement only the core features in C++ and leave all app/UI integration for other contributors.

**Estimate:** hard complexity, 350 hours

**Required Skills:** C++, algorithms, OpenStreetMap data structures

**Optional skills:** Android, iOS

**Mentors:** [@vng](https://github.com/vng/)

**References:**

- https://github.com/organicmaps/organicmaps/discussions/664
- https://wiki.openstreetmap.org/wiki/OpenSeaMap


## Alternative Routes

Organic Maps has turn-by-turn walking, cycling, and car navigation with voice guidance. The primary limitation is that only one route variant is provided by the planner. This project is about adding support for alternate routes.

Organic Maps uses a custom two-side A* algo for offline routing that should be improved by building more than one route using different criteria/weights.

**The definition of done:**

- A user can choose from more than one alternative route while planning the trip by selecting a route on the map.
- Each route uses different criteria: the fastest one, the shortest one, with fewer (left) turns, etc.

**Estimate:** hard complexity, 350 hours

**Required skills:** C++, algorithms, OpenStreetMap data structures

**Mentors:** [@vng](https://github.com/vng/), [@biodranik](https://github.com/biodranik/)

**References:**

- https://github.com/organicmaps/organicmaps/issues/1183
- https://github.com/organicmaps/organicmaps/issues/2153



## Bookmarks Backup to Google Drive on Android

Implement a bookmarks backup feature for Google Drive on Android, similar to the iCloud sync available on iOS and following WhatsApp's approach to Google Drive/iCloud backups. This functionality should enable users to securely store their bookmarks in Google Drive and restore them when needed, such as after reinstalling the app or switching to a new device. The implementation should integrate with the Google Drive API, ensuring secure authentication, proper permission management, and seamless multi-device support.

**Scope of Work:**

- Develop a feature to allow both automatic and manual backups of bookmarks to Google Drive.
- Ensure effortless restoration when migrating to a new device or reinstalling the app.
- Integrate Google API to handle secure authentication and data access.
- Provide multi-device support to sync and restore bookmarks across different devices.

**Estimate:**

Medium complexity, 175 hours

**Required Skills:**

- Android/Java
- JNI

**Mentors:**

- @biodranik
- @AndrewShkrob

**References:**

- [Google Drive Backup Issue](https://github.com/organicmaps/organicmaps/issues/7408)

## Opening Hours Parser Revamp

This project aims to redesign and enhance the "opening hours" parser in Organic Maps, improving accuracy, compatibility, and robustness when interpreting OSM-based business hours. Organic Maps relies on OpenStreetMap (OSM) data to display place information, including operating hours. However, parsing these hours correctly is complex due to varying formats, regional differences, and nuanced rules embedded in OSM data.

**Scope of Work:**

- Improve parsing logic to **handle different time formats and regional variations**.
- Fix known parsing errors and discrepancies.
- Optimize **performance and efficiency** of the parser.
- Ensure compatibility with the latest **OSM opening hours format**.
- Implement automated tests to maintain long-term accuracy.

**Estimate:**

Medium complexity, 175 hours

**Required Skills:**

- C++

**Mentors:**

- @biodranik
- @vng
- @AndrewShkrob

**References:**

- [Opening Hours Issues](https://github.com/organicmaps/organicmaps/issues?q=is%3Aissue+is%3Aopen+label%3A%22Opening+Hours%22)
- [Issue #7974](https://github.com/organicmaps/organicmaps/issues/7974)

## CarPlay Improvements

Enhance the CarPlay experience in Organic Maps by addressing user-reported issues and implementing improvements based on feedback. The goal is to optimize usability, responsiveness, and overall integration for a smoother in-car navigation experience.

**Scope of Work:**

- Review and prioritize user-reported CarPlay issues.
- Fix known bugs affecting CarPlay functionality.
- Improve UI/UX for better readability and interaction.
- Enhance performance and responsiveness.
- Ensure compatibility with the latest CarPlay updates.

A standalone CarPlay-enabled device will be provided for testing and development purposes.

**Estimate:**

Medium (175 hours) to High (350 hours) - depending on the specific tasks chosen.

**Required Skills:**

- iOS development (Swift, Objective-C, CarPlay framework)

**Mentors:**

- @kirylkaveryn
- @biodranik

**References:**

- [CarPlay Issues](https://github.com/organicmaps/organicmaps/labels/CarPlay)

## Photos from Wikipedia and Wikidata

Enable the app to dynamically fetch and display **photos from Wikidata (Wikipedia)** when users open a specific point on the map. This feature will enhance the user experience by providing **real-time images** of places, improving navigation and discovery.

Other photo sources may also be considered.

**Scope of Work:**

- Enhance the map generator to include links to Wikidata.
- Fetch photos dynamically from Wikidata when users select a place.
- Implement caching to optimize performance and reduce API requests.
- Create a consistent and intuitive UI/UX for displaying images.

**Estimate:**

High complexity, 350 hours

**Required Skills:**

- Android (Kotlin/Java) and/or iOS (Swift) development
- C++ for generator

**Mentors:**

- @vng
- @biodranik
- @AndrewShkrob
- @kirylkaveryn

**References:**

- [Wikidata API Documentation](https://www.wikidata.org/wiki/Wikidata:Data_access)
- [Wikidata Photos Issue](https://github.com/organicmaps/organicmaps/issues/3252)


## OpenStreetMap Editor Improvements

Organic Maps allows adding or editing POIs on the map even offline, and uploading all edits directly into OpenStreetMap when the connection is available again. The Editor is designed to be easy-to-use, so that anyone (even your granny) can improve the map data for everyone. Improving and expanding the editing tool is crucial for improving the map data as it allow our users to fill gaps and keeping information up to date.

There are [several issues and features](https://github.com/organicmaps/organicmaps/issues?q=is%3Aissue+is%3Aopen+label%3AEditor+) related to the Organic Maps Editor. For an overview over the most important ones, take a look at the [Collection of Editor issues](https://github.com/organicmaps/organicmaps/issues/6364) as well as the [Editor UX issues](https://github.com/organicmaps/organicmaps/issues/9385).

The scope of the project includes both fixing bugs as well as expanding the functionality. Some possible tasks to work on:
- [Enable business change when editing a POI  #3491](https://github.com/organicmaps/organicmaps/issues/3491)
- [Allow adding and editing of more complex OSM types #4523](https://github.com/organicmaps/organicmaps/issues/4523)
- [Add category icons to the editor category list #9357](https://github.com/organicmaps/organicmaps/issues/9357)
- [Make it possible to add OSM note to the specific location #266](https://github.com/organicmaps/organicmaps/issues/266)
- Upload recorded tracks to OpenStreetMap to draw missing roads later, or directly draw roads using the recorded data
- [List recently used categories when adding objects to openstreetmap #8033](https://github.com/organicmaps/organicmaps/issues/8033)

**Scope of Work:**

TBD

**Estimate:**

TBD

**Required Skills:**

- C++
- iOS/Android for the UI-related tasks

**References:**

- https://www.openstreetmap.org/
- https://wiki.openstreetmap.org/wiki/Editors
- https://github.com/organicmaps/organicmaps/issues?q=is%3Aissue+is%3Aopen+label%3AEditor+


## Consolidate and normalize Planet's elevation data

This task is a prerequisite to the refactoring of the elevation data in Organic Maps that will allow moving forward with the 3D terrain model. Detailed elevation data is required to implement hillshades and better-quality isolines for hiking and cycling.

There are many sources of elevation data of different quality: SRTM (which is used now in OM), some countries have published their data, and there are also many points and tracks with precise elevation from GPS in OpenStreetMap.org and in other sources. 

This project aims to consolidate and normalize the elevation data, to create a quality and detailed enough base for the next steps. The expected results are: 
- Appropriately chosen base/normalized format for the data with fast-read access
- A number of scripts/tools/binaries to extract and normalize elevation data from different sources (see references below)
- Appropriate documentation

**Estimation:** intermediate complexity, 175 hours

**Required skills**: Large data processing

**Mentors**: [@biodranik](https://github.com/biodranik/), [@vng](https://github.com/vng/)

**References:**

- https://github.com/organicmaps/organicmaps/issues/4163
- https://github.com/tilezen/joerd/blob/master/docs/data-sources.md
- https://www.usgs.gov/centers/eros/science/usgs-eros-archive-digital-elevation-shuttle-radar-topography-mission-srtm-1


## 3D terrain and hillshades support in the core

Currently, isolines are stored as linear features. It limits their usage and takes up a lot of disk space. Some regions do not have isolines because of their significant file size overhead. After implementing a function to get an altitude at any point, it should be possible to draw a beautiful 3D terrain with hillshades, generate dynamic isolines when necessary, and generate an elevation profile for any route in the World.

One of the possible implementations is to store a [surface triangulation](https://en.wikipedia.org/wiki/Surface_triangulation) in mwm map files in a compact format. It can be created from [SRTM](https://en.wikipedia.org/wiki/Shuttle_Radar_Topography_Mission) and other open elevation data (we already have it downloaded).

It may also be worth taking a look at other app implementations if they have a compact storage format for isolines.

**The definition of done:**

- Elevation data is stored in a compact format, compared in size or less than the current isolines data.
- The new format is either embedded inside mwm files instead of the isolines section or downloaded in parallel as a separate file for easier map updates.
- It should be possible to instantly get an altitude at almost any coordinate in the World.
- Ideally, an updated dynamic isolines generation/displaying is also implemented.
- Ideally, a hillshades algorithm is also implemented.
- OSMand has already implemented that feature, some ideas can be checked in their open-source implementation.

**Estimate:** hard complexity, 350 hours

**Required skills:** C++, algorithms

**Mentors:** [@vng](https://github.com/vng/), [@biodranik](https://github.com/biodranik/)

**References:**

- https://en.wikipedia.org/wiki/Surface_triangulation
- https://www.researchgate.net/figure/Example-of-satellite-DTM-SRTM-with-triangulation-network_fig3_306291869
- https://www2.jpl.nasa.gov/srtm/
- https://wiki.openstreetmap.org/wiki/Hillshading


## Desktop and mobile friendly UI for Linux and Windows

There is a desktop version of OM, used for development. With the desktop version of basic Qt6-based UI. It has many possible improvements. At the same time, the development version of the UI should also work/be supported, as we're using it actively to improve and test OM (C++ core is the same on desktops and mobiles).

There are mobile versions of Linux (and there are some touch-based Windows computers) that may benefit from the UI that is more similar to iOS and Android one.

There are different options on how to proceed with the UI and which framework to choose. Bring and discuss your thoughtfully thought ideas:
- For desktop UI improvements: https://github.com/organicmaps/organicmaps/issues/6624
- For mobile UI improvements: https://github.com/organicmaps/organicmaps/issues/2619

**Estimate:** hard complexity, 350 hours

**Required skills:** C++ to build the core, Qt if plan to use it, <offer your better idea if you have it>

**Mentors:** [@vng](https://github.com/vng/), [@biodranik](https://github.com/biodranik/)
