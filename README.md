# campus-facility-booking-system

Static frontend prototype of a university campus facility booking and scheduling system, built
with HTML, CSS, and JavaScript.

## Project identity

- Project title: Campus Facility Booking and Scheduling System
- Interface name: CampusReserve
- Context: university Internet Programming course prototype

`CampusReserve` is the public-facing website name and is used in every page's browser tab title
and site header. The repository, folder, and Git remote stay named
`campus-facility-booking-system`.

## Purpose

CampusReserve helps students and university staff browse a sample campus catalogue, compare
spaces by category, location, capacity and equipment, review illustrative availability, and
prepare a booking request. The site is a frontend prototype only: booking forms and schedules are
illustrative, and no real booking is created.

## Current scope

The six-page static frontend includes:

- 20 sample spaces across seven sample buildings and six facility categories
- A homepage overview, a facility catalogue, a booking request form, a fictional academic
  timetable with room-level availability tables, a January 2027 reservation history, and an
  about page
- Three visual themes: Lime Afterdark (default), Midnight Professional, and Coastal Classic
- A working theme switcher implemented in `theme.js` and stored in `localStorage`
- A local campus facilities video and an external Brunel University of London tour on
  `facilities.html`
- A local audio recording on `about.html`, clearly labelled as an external MIT reference that
  does not describe CampusReserve
- Shared media styling in `css/shared/media.css`

All facilities, buildings, rooms, capacities, schedules and reservation records are fictional
demonstration data. They are not actual AASTU assignments and must not be treated as a live
campus directory.

## Sample catalogue

### Seven sample buildings

1. Academic Block A (ABA) — four sample spaces
2. Academic Block B (ABB) — two sample spaces
3. Central Academic Building (CAB) — five sample spaces
4. Engineering Building (ENG) — four sample spaces
5. Central Library (LIB) — three sample spaces
6. Student Centre (STC) — one sample space
7. Administration Building (ADM) — one sample space

### Six facility categories

1. Computer and engineering laboratories — five sample spaces
2. Lecture halls — two sample spaces
3. Classrooms and seminar rooms — six sample spaces
4. Science laboratories — one sample space
5. Study and meeting spaces — four sample spaces
6. Auditorium, event, and examination spaces — two sample spaces

The original seven sample facilities are LAB-101, LAB-102, LTH-201, LTH-202, STU-003, STU-004,
and MTR-005. The catalogue adds 13 further sample spaces to bring the total to 20. Each space is
accounted for exactly once across the six categories, listed once in `facilities.html`, and
available once in the booking form's facility selector.

## Sample academic timetable and availability

`availability.html` presents a fixed, fictional three-day teaching period, Monday 18 to
Wednesday 20 January 2027:

- 19 sample academic sessions, each with day and date, time, course code and name, department,
  academic section, building, floor, room ID, and class type
- Three daily room-availability tables covering all 20 catalogue spaces across the
  09:00–10:30, 11:00–12:30, and 14:00–15:30 sample slots
- Available, Reserved, and Unavailable statuses; a timetabled academic class is always
  Unavailable and names its course code
- Sessions and statuses are written directly as static HTML; there is no runtime application
  JavaScript or automatic synchronization
- Page-specific styling in `css/pages/availability.css`

The timetable is sample content only. It is not an official AASTU timetable, and the page does
not provide live availability, automatic timetable synchronisation, automatic conflict
detection, or booking confirmation.

## Sample reservation history

`reservations.html` presents a selected fictional sample ledger of 12 reservation records for
January 2027. It is not a complete booking database.

- References use the `CR-2027-NNNN` series, starting at `CR-2027-0001`
- Each record lists the reservation reference, facility name and ID, requester, purpose,
  reservation date, time, attendee count, requested-on date, sample status, and reviewer note
- Statuses are **Pending**, **Approved**, and **Rejected**; all are fictional sample values,
  not live reservation states or proof of a confirmed booking
- Approved records dated 18–20 January 2027 use slots that the timetable and availability
  tables show as available or otherwise unoccupied
- Rejected records include an academic-priority conflict with a named course code and a
  capacity-related rejection
- Pending requests do not block availability and are not shown as Reserved in the availability
  tables
- Requested-on dates are always earlier than the matching reservation date
- Records dated after 20 January 2027 stay within the January 2027 sample period and are not
  represented in the three-day availability snapshot
- Page-specific styling in `css/pages/reservations.css`

The ledger is static HTML. There is no backend, database, storage, automatic approval,
automatic conflict detection, or automatic booking confirmation.

## Static frontend architecture

- The project is plain HTML, CSS, and JavaScript. It does not use frameworks, libraries, build
  tools, package installations, or external CSS dependencies.
- All six pages sit at the repository root and link to each other with relative paths, so the
  prototype works when opened directly from the file system with no server.
- Each page loads `styles.css` first, followed by its shared/page-specific stylesheets and then
  the deferred `theme.js`.
- `styles.css` contains the design tokens, all three theme definitions, typography,
  accessibility rules, header and navigation styling, the theme selector, reusable components,
  the footer, and global responsive and reduced-motion rules.
- Shared component styles live in `css/shared/`; page-specific refinements live in
  `css/pages/`.
- The only JavaScript is `theme.js`, which handles theme selection. There is no application
  JavaScript for booking submission, validation, filtering, persistence, or conflict detection.

## Not implemented

The prototype does not include:

- A backend, API, server-side application, or database
- Login or user accounts
- Live room availability
- Automatic booking confirmation
- Real-time timetable or booking conflict detection
- Automatic timetable synchronisation with any external scheduling system
- Booking submission, validation, or persistence logic
- Sorting, filtering, or new booking functionality

Submitting the booking form does not send, save, or process a reservation.

## Project structure

```
/
├── index.html          Homepage: overview, six facility categories, booking process
├── facilities.html     20-space catalogue, seven-building summary, media sections
├── booking.html        Booking request form with a grouped 20-space selector
├── availability.html   Fictional academic timetable and room-level availability tables
├── reservations.html   Static January 2027 reservation history
├── about.html          What CampusReserve is, categories, users, and media
├── styles.css          Shared CSS foundation: tokens, themes, typography, layout, components
├── theme.js            Existing theme switcher using localStorage
├── css/
│   ├── pages/
│   │   ├── availability.css    Availability timetable and room-level tables
│   │   ├── booking.css         Booking form page
│   │   ├── facilities.css      Facilities page refinements
│   │   ├── home-hero.css       Homepage hero section
│   │   ├── home-sections.css   Homepage categories, booking process, and spaces sections
│   │   └── reservations.css    Reservation history table
│   └── shared/
│       ├── cards.css           Card grids and article cards
│       ├── lists.css           Ordered, unordered, and definition lists
│       ├── media.css           Responsive video, audio, captions, and embeds
│       └── tables.css          Availability and reservation table/status styles
├── images/             Campus photographs (WebP) used on the homepage
├── media/
│   ├── audio/          Local audio recording used on about.html
│   └── video/          Local campus facilities video used on facilities.html
├── .gitignore
└── README.md
```

`images/.gitkeep` is retained so the directory stays tracked by Git; it is not an image and is
not displayed anywhere.

## Accessibility and content conventions

- One `<h1>` per page, with a logical heading hierarchy below it.
- A skip link as the first element in `<body>`, targeting `#main-content` on `<main>`.
- Every page repeats the same six navigation links and marks the current page with
  `aria-current="page"`.
- Every data table has a `<caption>`, `scope="col"` column headers, and `scope="row"` row headers.
- Sample data is labelled as sample data on each page that uses it.
- Images appear only where a matching file exists in `images/`. Each `<img>` has alternative text
  describing what the photograph actually shows, and a `<figcaption>` beside it.
- The local video and audio have no caption or transcript files on this site. The pages state
  this rather than inventing captions.
- The external audio recording on `about.html` is described honestly as an MIT-focused reference,
  not as a CampusReserve introduction.
- Existing HTML content, form fields, IDs, names, actions, methods, navigation destinations,
  tables, and statuses are preserved when styling changes.

## Group members

| Full Name | Student ID | GitHub Username |
|---|---|---|
| Sofoneyas Arega | ETS1351/17 | Woboniaz |
| Surafel Betre | ETS1376/17 | Surabetre |
| Solomon Mehabew | ETS1362/17 | Solo-moon12 |
| Teklehaymanot Gashaw | ETS1391/17 | sep-tek |
| Bereket Bitew | ETS1851/17 | bereketmekonen27-del |

## Git

This is a group project, so work is committed in small, reviewable steps. Branches, remotes, and
existing commit history should not be rewritten.
