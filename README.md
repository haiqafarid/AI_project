# Paws & Whiskers – Pet Care Planner

A single-page website that helps pet owners plan daily, monthly and yearly care for their pets. Choose an animal, then a breed, to see its care plan.

**Supported animals:** Cats, Dogs, Hamsters, Horses, Birds and Fish.

## Features

- **Animal list:** the home page shows Cats, Dogs, Hamsters, Horses, Birds and Fish.
- **Breeds:** tapping an animal shows only its breeds, for example Persian, Siamese and Maine Coon for cats, or Parrot, Budgerigar and Sparrow for birds.
- **Breed page:** each breed has its own tabs: Daily care, Monthly care, Yearly care, Care guide and AI tools. Only one tab is shown at a time.
- **Daily care:** a tick-list with a progress bar that starts again every day.
- **Monthly care:** jobs with fixed dates, Due and Overdue labels, shop buttons and a countdown to the next vet visit.
- **Yearly care:** every yearly job opens its own page with what to do and a history of the dates it was done. For vaccination this shows each vaccine, its last date and when the next one is due. You can add or remove dates.
- **Care guide:** essentials, foods to avoid, and signs that need a vet.
- **AI tools:** ask a question, make a weekly plan, get a feeding guide, or describe a symptom (see the note below).
- **Vet contact:** a call button with the vet number on every breed page.
- Works on phones and computers, with light and dark mode.
- Ticks and dates are saved in the browser, on the device only. Records marked Example show how the page works and can be removed.

## How to use

1. Open `index.html` in any browser. No installation is needed.
2. Tap an animal, then a breed.
3. Use the tabs for daily, monthly and yearly care, and tap a yearly job to see its dates.

## AI tools

The tools send your question and the selected breed to an AI model and show a short answer in English or Urdu. It works on the version of the page opened through claude.ai. On a plain GitHub Pages copy the tools are shown but reply with a message that they are not available, because a website needs its own server to call an AI service safely.

## Built with AI

I made this project for the Introduction to AI course. I described what I wanted in my own words, and Claude, an AI assistant by Anthropic, wrote the code. I kept asking for changes until it matched my idea.

## Technology

HTML, CSS and JavaScript in one file. No frameworks, no build step and no external fonts.

## Publish with GitHub Pages

1. Upload the file as `index.html` (lowercase).
2. Go to **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. Your site appears at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Disclaimer

This planner is a general guide. Check food amounts, vaccines and medicines with your own vet. For illness or emergencies, call the vet.

## Author

Haiqa Farid · Roll No. 70177899 · University of Lahore
