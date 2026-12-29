# Interactive Wedding Invitation

I built this interactive wedding invitation for Maria and Flaviu. Guests open a sealed envelope to see the wedding details and send their RSVP, with the whole site available in Romanian and English.

**Live site:** [https://flaviumariawedding.com/](https://flaviumariawedding.com/)

## Features

- **Opening animation:** Pressing the envelope opens the invitation with an animated transition.
- **Romanian and English:** The site starts in Romanian, and guests can switch languages at any time.
- **Wedding details:** A countdown, ceremony and dinner times, the venue with a Google Maps link, nearby accommodation information, and a suggested dress code palette.
- **RSVP form:** Guests can confirm attendance, add other guests and their dietary needs or allergies, and leave a message for the couple. Responses were sent to a Google Apps Script web app and stored in Google Sheets.
- **Responsive layout:** The page adapts to phones and larger screens.

## Built with

React 18, TypeScript, Vite, Tailwind CSS, Google Apps Script, and Google Sheets.

## Run locally

Requires **Node.js and npm**.

```bash
git clone https://github.com/anabindiu/maria-flaviu-s-wedding-pages.git
cd maria-flaviu-s-wedding-pages
npm install
```

Create or edit a local `.env` file in the project root and set:

```dotenv
VITE_RSVP_ENDPOINT=
```

Set `VITE_RSVP_ENDPOINT` to the URL of a Google Apps Script web app that accepts RSVP submissions as POST requests with a JSON body. To test the form, use a separate test endpoint. The site itself can be viewed without this variable, but the RSVP form needs it to send responses. Restart the development server after changing the file.

```bash
npm run dev
```

Open [http://localhost:8080](http://localhost:8080).

To build the site for production and preview the build locally, make sure `.env` is set before building, then run:

```bash
npm run build
npm run preview
```

## Where the content lives

| Content | Location |
| --- | --- |
| Romanian and English text | `src/contexts/LanguageContext.tsx` |
| Opening envelope | `src/components/Envelope.tsx` |
| Wedding details and other sections | `src/components/WeddingContent.tsx` |
| RSVP form | `src/components/RSVPForm.tsx` |
