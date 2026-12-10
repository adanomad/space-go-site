# Space GO! static mirror: MANIFEST

Local static copy of https://space-go.ca, built 2026-12-09 from the public WordPress REST API.
Draft for review. Not published anywhere.

## How it was built

- Content: WordPress REST API via the public mirror `public-api.wordpress.com/wp/v2/sites/space-go.ca` (pages, posts, team, events). The site's own `/wp-json/` returned 429 rate limits for a browser user agent during the build.
- Theme look: rendered HTML of each page fetched once from space-go.ca (theme: Cultivate block theme). Colours, fonts (Rubik body, Baloo 2 headings) and spacing taken from its global styles.
- `/wp-json/wp/v2/media` returned 401 (needs auth), so images were collected from the content and rendered pages instead.
- Images downloaded through the WordPress image CDN, capped at 1600px wide, into `assets/img/`. Two homepage `.webp` backgrounds came back as JPEG and are saved as `.jpg`.
- Fonts self-hosted in `assets/fonts/` (Rubik 400/500/700 + italics, Baloo 2 400/500).
- No JavaScript. Dropdown nav and accordions are CSS / `<details>` only.
- Links are relative directory links (`../about-spacego/`), so serve the folder over HTTP to browse it, for example `python3 -m http.server -d site 8000`.

## Pages

### /

- Source: https://space-go.ca/
- Local path: `index.html`
- Type: front page
- Last modified (WordPress): n/a (theme template)
- Images in page body (excluding header logo): 7
- Note: Live front page is the 'latest posts' (blog) setting rendered by the theme's home template, not a static page. Reproduced from the rendered HTML.
- Note: Hero 'Donate' button has no link on the live site; here it points to the GoFundMe page like the header button.
- Note: Recent Events list is a query block; reproduced statically with the 2 current events.
- Note: Hero and newsletter background images were .webp on live; saved as JPEG (served that way by the CDN).
- Note: Jetpack floating 'Subscribe' button (bottom right on live) was dropped.
- Form `data-collection="newsletter"`: `email` (email, required); submit "Subscribe"

### /about-spacego/

- Source: https://space-go.ca/about-spacego/
- Local path: `about-spacego/index.html`
- Type: page (template: default)
- Last modified (WordPress): 2026-09-04T15:59:25
- Images in page body (excluding header logo): 4
- Note: Team grid is a WordPress query block; reproduced as static cards linking to /team/<slug>/.

### /get-involved/

- Source: https://space-go.ca/get-involved/
- Local path: `get-involved/index.html`
- Type: page (template: default)
- Last modified (WordPress): 2026-11-04T09:31:47
- Images in page body (excluding header logo): 2
- Note: Budget accordion reproduced with <details> (no JavaScript).

### /work-with-us/

- Source: https://space-go.ca/work-with-us/
- Local path: `work-with-us/index.html`
- Type: page (template: default)
- Last modified (WordPress): 2026-11-04T10:02:29
- Images in page body (excluding header logo): 2
- Note: Jetpack form reproduced as a static form; the file upload field needs backend support.
- Form `data-collection="work-with-us"`:
    - `name` (text, required): Name
    - `organization` (text, required): Organization or Affiliation
    - `email` (email, required): Email
    - `message` (textarea, required): Message
    - `proposal_file` (file): Upload a proposal file
    - submit button: "Submit"

### /volunteer/

- Source: https://space-go.ca/volunteer/
- Local path: `volunteer/index.html`
- Type: page (template: default)
- Last modified (WordPress): 2026-05-09T20:36:14
- Images in page body (excluding header logo): 0
- Note: Jetpack form reproduced. Live phone field has a country-picker widget; replaced with a plain tel input.
- Form `data-collection="volunteer"`:
    - `name` (text, required): Name
    - `email` (email, required): Email
    - `phone` (tel): Phone
    - `heard_about_us` (select): How did you hear about us? [options: Google; Social media; SCORE Club; Friend or family]
    - `involvement` (checkboxes): Tell us how you’d like to get involved: [options: Completing surveys; Attending meetings; Joining focus groups; Helping with marketing; One-time event assistant; Interested in future advisory/board roles; Other]
    - `other_details` (textarea): Other details
    - submit button: "Submit"

### /news-and-events/

- Source: https://space-go.ca/news-and-events/
- Local path: `news-and-events/index.html`
- Type: page (template: default)
- Last modified (WordPress): 2026-05-09T20:36:13
- Images in page body (excluding header logo): 1
- Note: News list is a WordPress query block; reproduced statically with the 2 current posts.
- Note: Events section uses the Smart Post Show slider plugin, which renders empty on the live site; omitted.
- Note: Newsletter block reproduced as a static form (data-collection=newsletter).
- Form `data-collection="newsletter"`: `email` (email, required); submit "Subscribe"

### /contact-us/

- Source: https://space-go.ca/contact-us/
- Local path: `contact-us/index.html`
- Type: page (template: default)
- Last modified (WordPress): 2026-05-29T12:32:49
- Images in page body (excluding header logo): 0
- Note: The live page has NO contact form, only the newsletter subscribe block; reproduced as-is (data-collection=newsletter).
- Form `data-collection="newsletter"`: `email` (email, required); submit "Subscribe"

### /event-feedback/

- Source: https://space-go.ca/event-feedback/
- Local path: `event-feedback/index.html`
- Type: page (template: footer-only)
- Last modified (WordPress): 2026-05-29T13:12:27
- Images in page body (excluding header logo): 1
- Note: Uses the live 'footer-only' template (no header/nav).
- Note: Star-rating fields reproduced as 1 to 5 radio buttons.
- Note: Live markup also holds a hidden post-submit message; not copied.
- Form `data-collection="event-feedback"`:
    - `enjoyed_event` (radio, required): Did you enjoy the event? [options: Yes; No]
    - `rating_structure` (rating, required): Rate the event structure and flow (check‑in, instructions and overall organization) [options: 1/5 to 5/5]
    - `rating_communication` (rating, required): Rate the communication before and during the event [options: 1/5 to 5/5]
    - `would_recommend` (radio, required): Would you attend or recommend a similar event in the future? [options: Yes; No; I'm not sure]
    - `community_value` (radio, required): How much do you agree that this event was valuable to the community and supported children’s active living? [options: Strongly agree; Agree; Neutral; Disagree; Strongly disagree]
    - `future_events` (checkboxes): What types of events would you like us to host in the future? (Select all that apply) [options: Bike swaps and bike repair or maintenance workshops; Martial arts classes (e.g., karate, taekwondo, self‑defence); Sports clinics (e.g., soccer, basketball, cycling skills); Dance, art and musical activities (e.g., ballet, free dance, painting); Play events (e.g., park games, obstacle courses, Mini‑Olympics); Family fitness activities (e.g., movement games, family yoga); Group bike rides, hiking or walking trips; Social gatherings or fun fairs; Skills‑sharing or workshops]
    - `heard_about_event` (radio): How did you hear about this event? [options: Space GO website or social media; Cootes Home and School Facebook Group; Other social media pages / groups; Word of mouth (friends, family, neighbours); School or daycare newsletter; Flyer or poster; Google search; Other]
    - `anything_else` (textarea): Anything else you’d like to share?
    - submit button: "Send feedback"

### /welcome-fest-rsvp/

- Source: https://space-go.ca/welcome-fest-rsvp/
- Local path: `welcome-fest-rsvp/index.html`
- Type: page (template: blank)
- Last modified (WordPress): 2026-09-14T14:15:50
- Images in page body (excluding header logo): 0
- Note: Uses the live 'blank' template (no header, nav or footer).
- Note: Live markup also holds a hidden post-submit message; not copied.
- Form `data-collection="welcome-fest-rsvp"`:
    - `parent_name` (text, required): Parent/Guardian Name
    - `parent_email` (email, required): Parent/Guardian Email
    - `heard_about_event` (select): How did you hear about this event? [options: School Newsletter; Flyer or note in the agenda; Social Media; Email; Friend]
    - `supplies_donation` (radio, required): Would you like to participate in the school supplies donation? [options: Yes; No; Not sure yet]
    - `donation_items` (checkboxes): If you answered yes to the question above, what would you like to donate? (Check all that apply) [options: Used/new backpack(s) in clean and good condition; Used/new reusable water bottle(s) in clean and good condition; Crayons, pencils or markers; Art and craft materials; Box of tissues; Other/ I haven’t decided yet]
    - `photo_session` (radio, required): Would you be interested in a professional family photo session for $15? [options: Yes, I'm interested; No, thank you]
    - `consent` (checkboxes, required): Parent/Guardian Acknowledgement and Consent [options: By submitting this RSVP, I understand that I am responsible for supervising my child(ren) throughout the event.; I give permission for my child(ren) to be photographed or recorded during the event for school communications and promotional materials.; I’d like to receive updates about similar community events, programs or local news.]
    - submit button: "Submit form"

### /2026/05/10/bike-swap-story/

- Source: https://space-go.ca/2026/05/10/bike-swap-story/
- Local path: `2026/05/10/bike-swap-story/index.html`
- Type: post
- Last modified (WordPress): 2026-05-10T06:51:53
- Images in page body (excluding header logo): 3
- Note: Share buttons, likes and the comment form were dropped.

### /2026/03/23/the-story-behind-space-go/

- Source: https://space-go.ca/2026/03/23/the-story-behind-space-go/
- Local path: `2026/03/23/the-story-behind-space-go/index.html`
- Type: post
- Last modified (WordPress): 2026-03-23T16:59:23
- Images in page body (excluding header logo): 0
- Note: Share buttons, likes and the comment form were dropped.
- Note: Contains a YouTube embed (kept as a youtube-nocookie iframe; it loads from YouTube).

### /events/family-fun-day/

- Source: https://space-go.ca/events/family-fun-day/
- Local path: `events/family-fun-day/index.html`
- Type: event
- Last modified (WordPress): 2026-05-30T12:05:21
- Images in page body (excluding header logo): 1
- Note: Event (custom post type 'events'); linked from the homepage Recent Events list.
- Note: Registration closed: live page renders no form, so none is reproduced.

### /events/bike-active-gear-swap/

- Source: https://space-go.ca/events/bike-active-gear-swap/
- Local path: `events/bike-active-gear-swap/index.html`
- Type: event
- Last modified (WordPress): 2026-05-23T20:29:31
- Images in page body (excluding header logo): 1
- Note: Event (custom post type 'events'); linked from the homepage Recent Events list.
- Note: Accordions reproduced with <details>.
- Form `data-collection="bike-active-gear-swap"`:
    - `items_bringing` (checkboxes, required): Which items are you planning to bring? (Check all that apply) [options: Bike(s); Scooter(s); Skateboard(s); Roller skates / skating shoes; Helmet / protective gear; I'm not bringing items; I'm not sure yet]
    - `donation_details` (text): If applicable, what types or sizes of items will you be donating?
    - `items_wanted` (checkboxes, required): What items are you hoping to pick up for your child? (Check all that apply) [options: Bike(s); Scooter(s); Skateboard(s); Roller skates / skating shoes; Helmet / protective gear; I'm not interested in picking up; Open to whatever is available]
    - `sizes_wanted` (text): What sizes or types are you looking for?
    - `name` (text, required): Name
    - `email` (email, required): Email
    - `phone` (tel): Phone
    - `can_volunteer` (radio, required): Would you be willing to volunteer for a short time during the event? [options: Yes; No; Maybe]
    - `agree_rules` (checkbox, required): I have read and agree to the rules of the Community Bike & Active Gear Swap
    - `updates_opt_in` (checkbox): I’d like to receive updates about similar community events, programs, or local news.
    - submit button: "Submit"

### /team/jiangnan-xia/

- Source: https://space-go.ca/team/jiangnan-xia/
- Local path: `team/jiangnan-xia/index.html`
- Type: team profile
- Last modified (WordPress): 2026-09-03T21:15:03
- Images in page body (excluding header logo): 1
- Note: Team member (custom post type 'team'); linked from About.

### /team/afnan-abdelbaki/

- Source: https://space-go.ca/team/afnan-abdelbaki/
- Local path: `team/afnan-abdelbaki/index.html`
- Type: team profile
- Last modified (WordPress): 2026-09-04T16:06:07
- Images in page body (excluding header logo): 1
- Note: Team member (custom post type 'team'); linked from About.

### /team/sophie-yin/

- Source: https://space-go.ca/team/sophie-yin/
- Local path: `team/sophie-yin/index.html`
- Type: team profile
- Last modified (WordPress): 2026-09-04T16:05:40
- Images in page body (excluding header logo): 1
- Note: Team member (custom post type 'team'); linked from About.

### /robotics/

- Source: (new, not on live site)
- Local path: `robotics/index.html`
- Type: NEW DRAFT page
- Last modified (WordPress): 2026-12-09
- Images in page body (excluding header logo): 0
- Note: DRAFT, marked in HTML comments and noindex. Added to the main nav (every page that has the header; event-feedback and welcome-fest-rsvp have no header on live).
- Note: Venue still to be confirmed.
- Form `data-collection="robotics-signup"`:
    - `parent_name` (text, required): Parent name
    - `email` (email, required): Email
    - `phone` (tel, required): Phone
    - `child_first_name` (text, required): Child first name
    - `child_age` (number, required): Child age (8 to 12)
    - `notes` (textarea): Notes (allergies, needs or questions)
    - submit button: "Sign up"

## Did not copy cleanly / differences

- Jetpack contact forms: rebuilt as plain HTML forms with `action="#"` and a `data-collection` attribute. Not wired to any backend yet. Hidden fields, nonces and spam fields were not copied.
- Contact us: the live page has no contact form, only the newsletter block.
- Family Fun Day event: registration closed, live page shows no form.
- Star ratings (event feedback): shown as 1 to 5 radio buttons instead of star icons.
- File upload (Partner with us): kept as a file input; needs backend support.
- News and Events: the Events slider (Smart Post Show plugin) renders empty on live and is omitted.
- YouTube embed in 'The Story Behind Space GO!' still loads from YouTube (youtube-nocookie).
- Dropped: Jetpack share/like buttons, comment forms, floating Subscribe button, stats/tracking scripts, WooCommerce assets, WordPress emoji script.
- Taxonomy archive links (month, event year, category) are not reproduced; event dates and post categories show as plain text.
- /team/ and /events/ archive index pages were not created (the live site does not link to them).
- Mobile navigation wraps instead of using the live hamburger overlay (no JavaScript).
- Footer email is a mailto link here (plain text on live).
- Large photos are capped at 1600px; originals were larger.

## Assets

- `assets/style.css` (hand-written, shared by all pages)
- `assets/img/`: 22 images: AdobeStock_227398797.png, AdobeStock_416824279.jpeg, AdobeStock_557428939.png, AdobeStock_566983340.png, DSC08405_scaled-1-e1788551602600.jpg, DSC08405_scaled.jpg, GREEN-AND-CLEAN.jpg, Icon-small.png, Image-19-1.jpeg, J.jpeg, Logo-WEB.png, Screenshot-2025-01-08-142220-768x780-1.png, Screenshot-2026-11-04-at-9.38.34-AM.png, bikeswap2026_2.png, bikeswap2026_3.png, bikeswap2026_4.png, shared-image-8.jpeg, shared-image-9.jpeg, sophie-yin.jpeg, space-go-6a1240e7334e0.png, unnamed-2.jpg, unnamed.jpg
- `assets/fonts/`: Rubik and Baloo 2 woff2 files
