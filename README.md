# The Map Ventures website

The official website of The Map Ventures (themapventures.com). It is a plain static site with no build step, so anyone on the team can edit it.

## Files

- `index.html` holds all the page content, styles and scripts.
- `vercel.json` redirects the old page addresses (/about, /services, /projects, /workflow, /contact) to the matching sections, so old links keep working.

## Editing content

Open `index.html` in any text editor. To edit:

- **Services, sectors, projects and team:** search for `const svcs`, `const sectors`, `const projs` and `const team` near the bottom. Each is a simple list.
- **Contact details:** search for `themapventures@gmail.com` and `+92 333 7726190`.

Save the file, commit it to GitHub, and Vercel republishes the site automatically within about a minute.

## Deploying (one-time setup)

1. **GitHub:** create a repository under the organization's own account (for example `themapventures/website`) and upload these files.
2. **Vercel:** sign in at vercel.com with that GitHub account, choose **Add New → Project**, import the repository, leave every setting at its default ("Other" framework), and click **Deploy**.
3. **Domain:** in the Vercel project, open **Settings → Domains** and add `themapventures.com` and `www.themapventures.com`. Vercel shows the DNS records it needs. They are usually:
   - an `A` record for `@` pointing to `76.76.21.21`
   - a `CNAME` record for `www` pointing to `cname.vercel-dns.com`

   Use the exact values Vercel shows you, not these examples. Add them at your domain registrar and delete the old records that point to the previous host.
4. Wait for Vercel to show the domain as **Valid**. This can take from a few minutes to a few hours.

## Blog

- `blog.html` is the listing page, `posts/` holds one file per article and `blog.css` holds the blog styles.
- To add an article: copy a file in `posts/`, rename it (lowercase words joined by hyphens), and change its title, description, date, image and text. Then open `blog.html`, copy one `<a class="pc">` block, and point it to the new file.
