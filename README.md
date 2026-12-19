# Saudi MET 2024 — conference website

The website for the Saudi Mechanical Engineering Technology Conference and Exhibition 2024, built for the ASME Saudi Section. I did the front-end as contract work in 2023: the pages, the styling, the bilingual layout and the conference content.

**The code is private.** It belongs to the client, so the repository is not public. If you would like to see it, ask me and I will give you access: [LinkedIn](https://www.linkedin.com/in/yousefrashad06/).

## What I built

A multi-page conference site: home, about, speakers, programme, registration, sponsors, abstract submission, gallery, team and contact. Ten pages, Arabic and English where the conference needed both, right-to-left layout, and a contact form handler.

The design started from a Bootstrap template and was reworked for the conference: a hero carrying the conference identity and the ASME Saudi Section banner, a speaker grid, a programme table, sponsor tiers, and an abstract submission page for authors.

## The pages

Every page of the site, in site order. Each image is a full-length render of the page as it runs locally.

### 1. Home — `index.html`

The landing page: the conference identity, the 2022 edition in numbers, the chairman's message, the technical programme at a glance, and both teams.

![Home page](screenshots/01-home.png)

### 2. About — `About.html`

"From Discovery to Sustainability", the conference brief, and what the event sets out to do for the sector.

![About page](screenshots/02-about.png)

### 3. Programme — `Program.html`

The three-day technical programme: pre-conference workshops, keynote and technical sessions, the cultural programme and the gala dinner.

![Programme page](screenshots/03-program.png)

### 4. Speakers — `OurSpeakers.html`

The speaker line-up, each with their field of expertise.

![Speakers page](screenshots/04-speakers.png)

### 5. Registration — `Registration.html`

The registration form, the venue, and the important dates for authors and attendees.

![Registration page](screenshots/05-registration.png)

### 6. The team — `team.html`

The organising team and the technical team.

![Team page](screenshots/06-team.png)

### 7. Abstract submission — `Abstract.html`

The abstract submission form, the technical programme by track, the cultural programme, and the skills the exhibition covers.

![Abstract submission page](screenshots/07-abstract.png)

### 8. Gallery — `gallery.html`

The photo gallery. Tiles without a photo fall back to a neutral placeholder, so the grid always reads as a gallery.

![Gallery page](screenshots/08-gallery.png)

### 9. Sponsors — `Sponsors.html`

The sponsor tiers, plus the sponsorship and exhibition enquiry forms.

![Sponsors page](screenshots/09-sponsors.png)

### 10. Contact — `contact.html`

The contact form, the address, and the opening hours.

![Contact page](screenshots/10-contact.png)

## Stack

- **HTML5** and Bootstrap 5 markup, RTL
- **CSS**: compiled stylesheet plus the SCSS sources, so the theme can be rebuilt
- **JavaScript**: jQuery, Owl Carousel, Lightbox, Isotope, Tempus Dominus
- **PHP**: one small handler for the contact form
- **Fonts**: Readex Pro, self-hosted
- No framework, no build step, no database

## Notes

- This is client work from 2023, delivered and handed over. The screenshots are of the pages as delivered.
- The site is static: any web server serves it, and the only server-side piece is the contact form.
- The gallery's photo set was not in the copy I had, so its tiles show the placeholder they fall back to when a photo is missing. Real photos replace the placeholders as soon as they are back in img/BGs.
- Several sponsor logo files were not in that copy either, so the sponsor cards show their alt text.
