# Slushie mixer

Works out how much spirit and mixer to use for a frozen cocktail in the smaller Ninja Slushi (FS301), and suggests recipes to try. It's one file, `index.html`, with nothing to install.

Unofficial, and not connected with Ninja. Check the amounts against your machine's own guide. The recipes fit the alcohol, sugar and fill limits, but they haven't all been taste tested.

The bigger Ninja Slushi has different fill limits, so the amounts here won't suit it.

## Use it in a browser

Open `index.html`, or the website link if this project has one.

## Use it in Home Assistant

1. Download `index.html` and rename it `slushie.html`.
2. Put it in the `www` folder inside your Home Assistant config folder. If you had to create `www`, restart Home Assistant.
3. Go to Settings > Dashboards > Add dashboard and choose Webpage.
4. Enter `/local/slushie.html` as the address.

Files in `www` can be opened without signing in by anyone who can reach your Home Assistant.
