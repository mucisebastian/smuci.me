# smuci.me

Hi, I'm Sebastian. I'm based in Miami, and I've spent the last 5+ years behind the scenes for CEOs, founders and artists: running operations across four offices as EA to the CEO at Volt Solar Energy, running a recording studio where Grammy winners worked, keeping 20+ touring artists on schedule, and working as executive coordinator to one of Ethereum's co-founders.

This repo is my personal site, **[smuci.me](https://smuci.me)**. I'm looking for my next seat beside a founder or exec in Miami, and I'm building this in the meantime, one character at a time. Almost everything on it is drawn in ASCII.

## What's on it

### The swallow
A barn swallow made of ASCII characters, with the rust-colored face of a real one, guides you through the page.
- It flies in from off-screen when the page opens, then follows you down the page as you scroll.
- In the timeline it perches on whichever year you're reading.
- It shies away from your cursor. Reach for it while it's perched and it hops off, circles, and comes back.
- Standing, it flicks its tail now and then.
- At the bottom it lands on a branch next to my email. After sunset in Miami, it falls asleep there, with a few z's drifting up.

### The Miami sky
- The top of the page shows the time in Miami and the live weather, like "5:48 pm in Miami, 76° and cloudy".
- The sky behind the page follows that weather. ASCII clouds drift by when it's cloudy, rain falls when it's raining, and storms bring lightning. A clear day shows nothing.

### The years so far
A dotted timeline of where I've been: Atlantic Records, Ethereum, Rezort Miami, Range Media Music and Volt Solar Energy, ending with "Now: what's next".

### Projects, in orbit
My side projects are six planets orbiting a small spinning Earth labeled "Me":

| Planet | What it is |
| --- | --- |
| **Inner Circle** (Saturn, with its ring) | My newsletter on Substack, about whatever's caught my attention |
| **Seeking Sonics** | An A&R page I ran to find new artists |
| **Zealots** | My streetwear brand |
| **Read** | Books I've read |
| **Watched** | Films I've watched |
| **Listening** | What I'm playing on Spotify, live |

- Every planet has its own texture: rings, sound waves, stitching, pages, film grain and record grooves.
- Point at a planet and its name in the list lights up, and the other way around.
- Click either one to open its room, each with its own ASCII art: rippling rings, a moving sound wave, a ZEALOTS wordmark with light sweeping across it.

### Read
- 32 books with my ratings and my own reviews, favorites first, as a shelf of covers to flip through.
- The book I'm reading now leads the shelf, marked **Currently reading** with a rust bookmark ribbon on its cover (right now *Greenlights* by Matthew McConaughey). My rating and review go up when I finish it.
- My top pick, *A Gentleman in Moscow*, comes right after it.
- **Hand me a book** picks a random favorite (or anything I gave 4.5 stars or more) and slides it into view.

### Watched
- "An attempt at becoming cultured": 126 films logged on Letterboxd.
- My four favorites appear as posters. Under **Lately**, each recent film shows its poster, my stars, and a heart if I liked it.
- **Hand me a movie** hands you a poster card for one of my favorites or top-rated films, with its year and director.

### Listening
- The last song I played on Spotify and the three before it, pulled live from Last.fm the moment someone opens the page, then every 10 seconds while it's open. Nobody needs to refresh.
- When I'm playing something right now, a little green dotted equalizer bounces next to "Listening" on the planet, in the list and in the room.
- Inside the room, the swallow sits on a branch of its own and sings, with ASCII notes floating up from its bill. It sings a bit livelier while I'm listening.
- The pink and brown noise I fall asleep to is skipped, so it always shows a real song.
- Every song gets its cover. If Last.fm's image doesn't load, it tries a backup copy, then Apple's and Deezer's music search (only taking a cover when the artist and song match), and a small ASCII record holds the spot in the meantime.

### Say hi
- My email opens a new Gmail draft with the subject "Saw your website" already filled in.
- A **Copy** button sits next to it.

### Small things
- The favicon is a porcelain tile with the swallow on it.
- Sharing the link shows a preview card.
- It works on phones, and if your device asks for reduced motion, everything holds still.

## Try the weather

To see the sky in any weather, add one of these to the address:

- `?wx=partly`, `?wx=cloudy`, `?wx=fog`, `?wx=drizzle`, `?wx=rain`, `?wx=storm` or `?wx=clear`
- `?sky=night` to put the swallow to sleep, or `?sky=day` to wake it

For example: [smuci.me/?wx=storm](https://smuci.me/?wx=storm)

## How it's built

- One HTML file with no frameworks and no build step. The ASCII art is drawn live in the browser.
- **Weather:** [Open-Meteo](https://open-meteo.com).
- **Music:** [Last.fm](https://www.last.fm/user/mxci). The key in the page can only read listening data, and Last.fm needs Pro on the account for it to work.
- **Fonts:** Mona Sans and JetBrains Mono.
- I built it with Claude.

```
index.html          the whole site
covers/             book covers for Read
posters/            film posters for Watched
thumb.jpg           the link preview image
favicon-32.png, apple-touch-icon.png, icon-512.png
```

Netlify serves this repo as it is. Every push to `main` goes live on smuci.me within about a minute.

## Say hi

Open to Executive Assistant roles in Miami: **smuci9@gmail.com**
