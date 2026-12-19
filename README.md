# Saudi MET 2024 — conference website

The website for the Saudi Mechanical Engineering Technology Conference and Exhibition 2024, built for the ASME Saudi Section. I did the front-end as contract work in 2023: the pages, the styling, the bilingual layout and the conference content.

**The code is private.** It belongs to the client, so the repository is not public. If you would like to see it, ask me and I will give you access: [LinkedIn](https://www.linkedin.com/in/yousefrashad06/).

![Home page](met-home.png)

## What I built

A multi-page conference site: home, about, speakers, programme, registration, sponsors, abstract submission, gallery, team, contact, plus news and confirmation pages. Thirteen pages in total, Arabic and English where the conference needed both, right-to-left layout, and a contact form handler.

The design started from a Bootstrap template and was reworked for the conference: a hero carrying the conference identity and the ASME Saudi Section banner, a speaker grid, a programme table, sponsor tiers, and an abstract submission page for authors.

![Programme page](met-program.png)

![Sponsors page](met-sponsors.png)

## Stack

- **HTML5** and Bootstrap 5 markup, RTL
- **CSS**: compiled stylesheet plus the SCSS sources, so the theme can be rebuilt
- **JavaScript**: jQuery, Owl Carousel, Lightbox, Isotope, Tempus Dominus
- **PHP**: one small handler for the contact form
- **Fonts**: Readex Pro, self-hosted
- No framework, no build step, no database

## Notes

- This is client work from 2023, delivered and handed over. The screenshots above are of the pages as delivered.
- The site is static: any web server serves it, and the only server-side piece is the contact form.
