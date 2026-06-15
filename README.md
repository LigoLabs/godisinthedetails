# God is in the Details

An interactive showcase website for the project **"God is in the Details"**.

🔗 **Live demo:** [https://ligolabs.github.io/godisinthedetails/](https://ligolabs.github.io/godisinthedetails/)

## About

Single-page experience built around video and animated (GIF) content. Visitors
can launch the intro movie, browse the artwork randomly, read more information
about each piece, and discover the artist.

- **Designer / Client:** Hugo Daunois
- **Developer:** Steven Dieu

## Tech Stack

- HTML5
- CSS3 (custom *Bebas Neue* font)
- JavaScript (jQuery 3.2.1)

## Project Structure

```
.
├── index.html          # Main page
├── css/                # Stylesheets and fonts
├── js/                 # Scripts (common.js, jQuery)
├── img/                # Images, icons and random GIFs
├── json/               # Content data
└── media/              # Videos and audio
```

## Run Locally

This is a static site — no build step required.

Simply open `index.html` in your favorite browser, or serve the folder with a
local web server (recommended, so media files load correctly):

```bash
# Python 3
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Deployment

The site is automatically deployed to **GitHub Pages** via GitHub Actions.
Every push to the `master` branch triggers the
[`Deploy to GitHub Pages`](.github/workflows/deploy.yml) workflow, which
publishes the site to:

[https://ligolabs.github.io/godisinthedetails/](https://ligolabs.github.io/godisinthedetails/)

> **Note:** Make sure GitHub Pages is configured to use **GitHub Actions** as
> its source (Settings → Pages → Build and deployment → Source: *GitHub Actions*).

## License

All rights reserved to the respective authors and the client.
