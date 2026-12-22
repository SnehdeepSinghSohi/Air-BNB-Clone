# StayNest (Airbnb clone)

This is a front-end clone of the Airbnb home page that I made as a practice project. It uses only HTML, CSS and a bit of JavaScript. There is no backend, so nothing is actually booked and all the listings are made-up.

It is not connected to Airbnb in any way.

## Files

- `index.html` - the page
- `style.css` - all the styling
- `README.md` - this file

Keep `index.html` and `style.css` in the same folder, otherwise the styles will not load.

## How to run

Open `index.html` in a browser. Nothing needs to be installed.

## What is on the page

- A sticky header with the logo, a search bar and a menu button
- A search form (where, check in, check out, guests)
- A row of categories to filter the listings
- 8 listing cards with a rating, dates and price per night
- A footer with some links

## What works

- Clicking a category shows only the listings of that type. "All" shows everything.
- The heart button on each card can be clicked to save or unsave it. It resets when the page is refreshed.
- The check in and check out dates are filled in automatically (today and 2 days later).

## What does not work

- The search button and the search bar at the top do nothing yet.
- The links in the header and footer do not go anywhere.
- The photos are just colour gradients, not real images.

## Things I used

- CSS Grid for the listings and the search form
- Flexbox for the header and the category row
- `position: sticky` for the header
- CSS variables for the colours (at the top of `style.css`)
- Media queries so it works on tablets and phones
- `data-` attributes and a small script for the category filter
- AI's help has been used to make the documentation.

## Changing things

- To change the name, edit the logo and the `<title>` in `index.html`.
- To change the main colour, change `--coral` at the top of `style.css`.
- To use real photos, replace a gradient in `style.css`, for example:

  `.p1 { background: url("images/goa.jpg") center/cover; }`

- To add a listing, copy one `<article class="card">` block, change the text and `data-type`, and pick one of the gradient classes (`p1` to `p8`).

## Ideas for later

- A page for a single listing with more details
- Search by place name
- Saving hearts with localStorage
- Login and signup pages
