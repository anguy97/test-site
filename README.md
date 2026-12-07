# Andrew Nguy — Academic Website

A responsive, static Jekyll site for an academic researcher in the humanities. The content is based on the supplied CV.

## Preview locally

1. Install Ruby and Bundler.
2. In this folder, run:

   ```sh
   bundle install
   bundle exec jekyll serve
   ```
3. Open the local address printed by Jekyll (usually http://127.0.0.1:4000).

## Publish with GitHub Pages

1. Create a GitHub repository. For a user site, name it `YOUR-USERNAME.github.io`; for a project site, use any repository name.
2. Upload the contents of this folder to the repository root.
3. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. For a project site, set `baseurl` in `_config.yml` to `"/REPOSITORY-NAME"`. For a user site or custom domain, keep it empty.
5. If using a custom domain, add it in GitHub Pages settings and configure the DNS records with your domain provider. Add a `CNAME` file containing the domain only after you have selected the domain.

GitHub Pages will build the site using its supported Jekyll environment. No Node.js build step is required.

## Editing content

- Home page: `index.md`
- Research, translations, presentations, teaching/service, CV: `_pages/`
- Navigation and footer: `_layouts/default.html`
- Colors, typography, responsive layout: `assets/css/style.css`
- Site title, description, URL and base URL: `_config.yml`
- Public contact email has deliberately been omitted to reduce harvesting and spam.

The public site intentionally omits the phone number and street address shown on the source CV. The original source text is retained in `files/` for your private reference and excluded from the published site. Add a separately prepared, privacy-reviewed PDF if you want a downloadable CV.
