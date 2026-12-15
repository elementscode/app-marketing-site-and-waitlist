![Marketing Site and Waitlist: The home page with the waitlist form, the number of people already in line and a sample invoice.](.github/marketing-site-and-waitlist.png)

# Marketing Site and Waitlist

An open source marketing site with a waitlist for a company that is about to launch, with a home page, pricing plans, a blog and a referral waitlist. Use the marketing site as it is, or ask an AI agent such as Claude Code for each change your business needs.

**[Run the marketing site with a waitlist on your machine](https://elements.dev/apps/marketing-site-and-waitlist)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Home page.** A visitor reads what the product does, its pricing plans and its questions and answers, then joins the waitlist from the same page.
- **Referral waitlist.** Each person who joins gets a status page with a personal link. Every friend who joins through that link moves the person ahead of everyone with fewer referrals.
- **Live place in line.** The status page shows the person's place and the people ahead and behind. The number changes on the page when a friend joins.
- **Blog.** A visitor reads published posts on a blog page with a cover image for each post.
- **Blog editor.** An admin writes a post in markdown, previews it, uploads a cover image and publishes it.
- **Plans, questions and export.** An admin edits the pricing plans and the questions and answers on the home page, and downloads the waitlist as a CSV file.

## Elements

You continue building the marketing site with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This marketing site is built with these parts of Elements:

- **Live tables.** The status page shows each person's place and referral count, and the page changes when a friend joins.
- **Channels.** The home page and the status page show the total number of people on the waitlist as it grows.
- **Sign-in and sessions.** An admin signs in to edit the waitlist, the blog posts, the pricing plans and the questions and answers.
- **RPC functions.** The browser calls server functions directly, such as the function that adds an email address to the waitlist.
- **File uploads.** An admin uploads a cover image with a blog post, and the blog serves the image.
- **Migrations.** SQL files define the tables and the sample data, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
