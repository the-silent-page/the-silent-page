# The Silent Page

An anonymous space to share thoughts, feelings and stories. No names, no accounts.

- Anyone can read. Before someone writes for the first time, they sign in with their **country, state, country code + phone number and profession**. The page remembers this on their device.
- They write a post (up to 1000 characters) and tag it as a *thought*, *feeling*, *story* or *confession*.
- Everyone sees the same feed, newest first, and new posts appear live. Posts are shown **without** any of the writer's details.
- Readers can tap **♡ felt this** on a post.
- Writer details go into a private table (`poster_details`). Visitors can never read it. Only you can, from the Supabase dashboard.

It's one static `index.html` (hosted free on GitHub Pages) plus a free Supabase database that holds the posts.

## Setup (about 10 minutes)

### 1. Create the database
1. Sign up at <https://supabase.com> and create a new project (free tier is fine).
2. Open **SQL Editor → New query**, paste everything from `setup.sql`, and press **Run**.
3. Open **Project Settings → API** and copy:
   - **Project URL** (looks like `https://abcd1234.supabase.co`)
   - **anon public** key

### 2. Connect the page
Open `index.html`, find `window.SILENT_CONFIG` near the top, and paste the two values:

```js
window.SILENT_CONFIG = {
  SUPABASE_URL: "https://abcd1234.supabase.co",
  SUPABASE_ANON_KEY: "eyJhbGciOi..."
};
```

The anon key is safe to publish. The rules in `setup.sql` only let visitors read posts, add posts and add a "felt this". They can't edit or delete anything.

Until these values are set, the page runs in **demo mode**: posts are saved only in your own browser.

### 3. Publish on GitHub Pages
1. Upload `index.html` (and this README) to the `the-silent-page/the-silent-page` repository.
2. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, pick `main` and `/ (root)`, then save.
3. After a minute the site is live at `https://the-silent-page.github.io/the-silent-page/`.

## Seeing who wrote what
In Supabase, open **Table Editor → posts_with_details**. It lists every post next to its writer's country, state, phone and profession. Use **Export → CSV** to download it.

## Moderation
To remove a post, open Supabase → **Table Editor → posts**, select the row and delete it. Its private details are deleted with it.

## A note on personal data
Phone numbers are personal data. The page tells writers that only you see their details. Keep that promise: don't share the export, and delete details you no longer need. If you collect data from people in India, the Digital Personal Data Protection Act 2023 applies. It's worth adding a short privacy notice that says why you collect the data and how people can ask for it to be deleted.
