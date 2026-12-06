# The vibe-coded launch checklist

You built your site or app with an AI tool, and it works. This list covers what AI tools most often leave out. It has 20 checks, grouped by topic.

Each item has the same four parts:

- **Why.** What goes wrong if you skip it.
- **Check.** How to see whether you have the problem. Most checks take a few minutes and need no coding.
- **Fix.** What to change.
- **Ask your AI tool.** A request you can paste into the assistant you built the project with.

Start with the Secrets and Access sections. Problems there cost money or leak customer data.

This checklist catches the common problems. It is not a security guarantee.

Web version with copy buttons for the requests: [The Vibe-Coded Launch Checklist](https://24gen.space/blog/vibe-coded-launch-checklist/).

---

## Secrets

### 1. No keys in the code

**Why.** A key written into a file is included in every copy of the project: the repository, a zip you send to a freelancer, a screenshot.

**Check.** Search the whole project for `sk-`, `api_key`, `secret`, `password` and `token`. Look at each hit. Is a real value written there?

**Fix.** Move every real value into environment variables. Locally that is a `.env` file listed in `.gitignore`. On the hosting it is the "Environment variables" section of the dashboard. The code should only read the variable by name.

**Ask your AI tool.** "Find every hard-coded key, password or token in this project and move it to environment variables. Add .env to .gitignore and give me a list of the variables I must set on the hosting."

### 2. No secret keys in the browser

**Why.** Anything the browser receives, every visitor can read. A secret key in the page lets a stranger use your paid services or your database as you.

**Check.** Open the site, right-click, choose "View page source" and search for the same words as in item 1. Then open the browser's developer tools, the Network tab, reload the page and look through the requests for keys.

Some keys are meant to be public: a Stripe key starting with `pk_`, the Supabase "anon" key, the Firebase config. They are safe only together with item 4. Keys starting with `sk_` and the Supabase `service_role` key must never reach the browser. The build sends every variable whose name starts with `NEXT_PUBLIC_` or `VITE_` to the browser.

**Fix.** Move every call that needs a secret key to the server: an API route or a server function. Then the browser calls your server, and your server calls the paid service.

**Ask your AI tool.** "List every environment variable and key that ends up in the browser bundle. For each secret one, move the call to a server-side route."

### 3. No keys in the repository history

**Why.** Deleting a line does not delete it from the history. If the repository is or was public, automated scanners have probably copied the key already.

**Check.** On GitHub, open the repository's Security tab and look at the secret scanning alerts. For a deeper check, run a free scanner such as [gitleaks](https://github.com/gitleaks/gitleaks) over the repository.

**Fix.** Revoke the key at the provider and issue a new one, because nothing else makes a leaked key safe. Making the repository private afterwards does not help with a key that was already exposed.

**Ask your AI tool.** "Search the full git history of this repository for committed keys, tokens and passwords, and list every one with the commit where it appeared."

---

## Access

### 4. Database rules are on

**Why.** With Supabase or Firebase the browser talks to the database directly. As a result, without rules anyone with the public key can read or change every row.

**Check.** In Supabase, open the table list and look for tables marked as unrestricted or with Row Level Security disabled. In Firebase, open the security rules and look for `allow read, write: if true`.

**Fix.** Enable Row Level Security on every table and add policies, for example "a user can read and change only rows where `user_id` is their own ID". Enabling it without policies blocks all access through the public key, so the app may stop showing data until the policies exist. So test right after the change.

**Ask your AI tool.** "Enable Row Level Security on every table and write policies so that each user can access only their own rows. Show me which tables stay public and why."

### 5. Private pages check the login on the server

**Why.** Hiding a menu item does not protect a page. If only the browser checks the login, the server still sends the data to anyone who asks for the address.

**Check.** Copy the address of a private page, open an incognito window and paste it. As a result, you should land on the login page and see no private data, not even for a moment.

**Fix.** Every private page and every API route must verify the session on the server before it returns anything.

**Ask your AI tool.** "List every page and API route in this project. For each one tell me whether it checks the user's session on the server. Add the check where it is missing."

### 6. Users cannot see each other's data

**Why.** This is the most common leak in new apps. The login works, but any logged-in user can open any record by changing a number in the address.

**Check.** Log in, find an address with an ID in it, such as `/orders/123`, and change the number. Then repeat it with two test accounts. Open a record of the first account while logged in as the second. Each time you should get an error instead of the record.

**Fix.** Every query on the server must filter by the current user, not only by the ID from the address.

**Ask your AI tool.** "Find every place where a record is loaded, changed or deleted by an ID that comes from the request. Make sure each one also checks that the record belongs to the current user."

### 7. Your own accounts are protected

**Why.** Whoever gets into your hosting, domain or GitHub account controls the product, however good the code is.

**Check.** Go through the accounts for hosting, the domain registrar, GitHub, the database and the payment provider. Is two-factor login on in each one? Is the password unique?

**Fix.** Turn on two-factor login everywhere, save the recovery codes outside the computer, and remove access for people and tools that no longer need it.

---

## Forms and input

### 8. The server validates everything

**Why.** Checks in the browser help honest users fill in the form. However, anyone can send a request to your server directly and skip them.

**Check.** Ask the assistant the question below. A manual check needs developer tools, so this is the practical way.

**Fix.** Validate type, length and allowed values on the server for every field. In addition, use parameterised database queries, never queries assembled from pieces of user input.

**Ask your AI tool.** "For every form and API route, show me where the input is validated on the server. Add validation where it is missing, and confirm that no database query is built by joining strings."

### 9. Forms resist spam

**Why.** Bots find open forms. As a result, you get a full inbox, or your server sends spam in your name.

**Check.** Look at how the form is protected. Then submit it ten times in a row. Does anything stop you?

**Fix.** Add a hidden trap field, called a honeypot, that people do not see and bots fill in. A captcha also works. Also limit how many submissions one visitor can make per hour.

**Ask your AI tool.** "Add a honeypot field and a per-IP rate limit to every public form."

### 10. File uploads are restricted

**Why.** An upload field without limits lets a stranger fill your storage, or upload a file that the server then runs as code.

**Check.** Try to upload a very large file, and a file of a type you do not expect, such as `.html` or `.php`.

**Fix.** Allow only the file types you need, set a size limit, give stored files random names, and keep them in object storage, not next to the application code.

**Ask your AI tool.** "Restrict every upload to an allow-list of file types and a size limit, validate both on the server, and store files under random names in object storage."

### 11. Paid services have a spending limit

**Why.** AI, e-mail and SMS providers bill per request. For example, a bot that finds your endpoint can send thousands of requests overnight, and you pay for each one.

**Check.** Open the billing page of each paid provider. Is there a monthly limit or at least a budget alert? In your app, can one user send unlimited requests?

**Fix.** Set a monthly limit where the provider offers one. However, some providers offer only alerts. Set those, and rely on limits in your own app. Add a limit per user and per IP address to every route that calls a paid service, and require a login for it where you can.

**Ask your AI tool.** "List every route that calls a paid external service. Add a per-user and per-IP rate limit to each one."

---

## Data and errors

### 12. Backups exist, and you have restored one

**Why.** A backup you never restored may turn out to be empty or broken. Also, free plans of database services often include no backups at all.

**Check.** Find out where the backups are, how often they are made and how long they are kept. Then restore one into a test project.

**Fix.** Turn on automatic backups, or schedule a regular export of the database to a place outside the hosting. After that, repeat the restore test every few months.

### 13. Debug mode is off

**Why.** Debug pages show code, file paths and sometimes keys. An attacker uses them to plan the next step.

**Check.** Open an address that does not exist, and submit a form with wrong data. In both cases you should see a plain error page instead of code or a stack trace.

**Fix.** Switch the project to production mode. The setting depends on the tool, for example `DEBUG=False` in Django, `APP_DEBUG=false` in Laravel and `WP_DEBUG` off in WordPress. A JavaScript project must run a production build, not the development server.

**Ask your AI tool.** "Is this project running in production mode on the hosting? Show me the setting, and make sure error pages reveal no internal details."

### 14. HTTPS works everywhere

**Why.** Without HTTPS, logins and form data travel unencrypted, and browsers mark the site as not secure.

**Check.** Type your address with `http://` in front. It should then switch to `https://` by itself. Try it with and without `www`.

**Fix.** Turn on "force HTTPS" in the hosting dashboard. Then choose one main version of the address, with or without `www`, and redirect the other one to it.

---

## Search and visibility

### 15. The live site can be indexed, the test site cannot

**Why.** A leftover "do not index" setting hides the live site from Google. In contrast, a test copy without it shows up in search as a duplicate.

**Check.** On the live site, view the page source and search for `noindex`. It must be absent. Open `/robots.txt`. It must not contain `Disallow: /`. On test copies, however, it is the other way round.

**Fix.** Remove the setting on the live site. Protect test copies with a password, which is more reliable than a "do not index" tag.

### 16. The text is in the page source

**Why.** Many AI-built apps build the whole page with JavaScript in the browser. Search engines and AI assistants may then see an almost empty page.

**Check.** View the page source, not the developer tools, and search for a sentence from your page. If it is not there, JavaScript adds the text later.

**Fix.** Render public pages on the server or generate them at build time. Most frameworks support this.

**Ask your AI tool.** "Are the public pages of this project rendered on the server or only in the browser? Switch the public pages to server-side rendering or static generation."

### 17. Every page has its own title and description

**Why.** The title and description are what people see in search results. However, AI tools often leave the same default on every page.

**Check.** Open three different pages and look at the browser tab title. View the source and find `<meta name="description"`. Are they different and meaningful?

**Fix.** Write a title and a description for each public page, add a sitemap, and submit it in Google Search Console.

---

## After launch

### 18. Someone gets an alert when the site goes down

**Why.** Without monitoring you learn about downtime from a customer, or not at all.

**Check.** If the site stopped right now, who would know, and how soon?

**Fix.** Set up a free uptime monitor that checks the site every few minutes and sends an e-mail or a message when it fails.

### 19. Dependencies get updates

**Why.** Your project uses dozens of libraries written by other people. Meanwhile, people keep finding security holes in them.

**Check.** On GitHub, open the repository's settings and see whether Dependabot alerts are on.

**Fix.** Turn on the alerts and apply security updates when they arrive. Then test the site after each update.

### 20. Privacy basics are in place

**Why.** If you collect e-mails or use analytics, you process personal data. Therefore, many countries require you to tell visitors about it.

**Check.** Is there a privacy policy that says what you collect and why? Do analytics and advertising scripts wait for consent where the law requires it?

**Fix.** Publish a privacy policy that matches what the site really does, and add a cookie consent banner if your visitors' countries require one. For anything beyond the basics, ask a lawyer.

---

## When to ask a person

Ask a developer to review the project if a check fails and the fix is not obvious, or if the product handles payments or personal data. 24Gen does this review as a service: [Code Audit by 24Gen](https://24gen.space/custom-software-development-services/code-audit/).

## License

Text by [24Gen](https://24gen.space/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may copy and adapt it if you credit 24Gen and link to this repository.
