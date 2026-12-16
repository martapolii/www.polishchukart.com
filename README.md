This repository contains the code for a personal website built for Ihor Polishchuk, a Toronto-based artist. The website is designed to showcase his extensive body of work, including a gallery of his paintings, a CV section with details about his exhibitions, and a contact page.

##  The website features a:
- Home Page: A hero image with links to the gallery.
- Gallery Pages: Two pages showcasing paintings, each image clickable for more details in an overlay.
- CV Page: A detailed curriculum vitae listing solo and group exhibitions.
- Contact Page: Provides contact information and links to social media profiles.
  
## Key Features:
- Gallery Overlay: A JavaScript-powered overlay to display full-size images with captions.
- Responsive Design: Optimized for both desktop and mobile views with media queries.
- Mobile Navigation: Hamburger menu for easy navigation on smaller screens.
- CSS Styling: Custom styles for the layout, typography, and gallery design.

This project demonstrates my ability to create a visually engaging and fully functional website using HTML, CSS, and JavaScript.

## Working on:
- improving **page layout/responsiveness** on mobile devices & desktop - since it was built from scratch (I refused to use css libraries at the time as I wanted to code every last bit) its a bit rough
- revamping the home screen - **design** isn't my strongest skill, I would like to make it mode modern and clean
- adding more information to the **overlays** for each painting (painting description, etc)
- **debugging the grid** - since I made a 'custom' grid layout to emphasize certain paintings, I find that at certain aspect ratios the grid 'breaks' and images are no longer contained in their containers, or css properties conflict - although it was a cool idea, it causes some paintings to be cut-off 
- once I set up my home server I want to use **garage to store the images** & then provide them to the site through URL's. Kinda like AWS S3 buckets but free! (I think). The current solution is not practical at all - the images are literally loaded into the front end code (i.e. hard-coded, awful ik, I was a rookie at the time)
  - the artist (hi dad) uploads the paintings + details to p-base - unfortunately they don't offer an API but I may be able to load the images through URLS (tbd if this degrades the quality), or scrape the site? but that may have legal implications, I need to look into it 

## Ideas for the ~  future  ~
- considering making a v2 of this that uses a Blendr model to create a 3-D gallery that users can 'walk-through' and look at the paintings. Purely for the fun of it & the learning experience. I wanted to do it for my portfolio but what kind of hiring manager has the time to look through that
