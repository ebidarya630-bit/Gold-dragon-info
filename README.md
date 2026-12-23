# GOLD DRAGON INFO

**GOLD DRAGON INFO** is the official information and company-presentation website for **GOLD DRAGON**. It is not an online store or marketplace.

The site introduces the organization's identity, founder, stated history, areas of interest, brands, projects and long-term vision. Project descriptions and statuses should remain limited to information that has been confirmed.

## Website structure

- `index.html` contains the public site, responsive layout, navigation, language selector, SEO metadata, Organization structured data and administrator interface.
- The public interface is a static HTML/CSS/JavaScript front end and is designed for GitHub Pages.
- The site currently initializes in English. Persian and other languages are offered through its language selector; the translation integration loads Google Translate externally.
- The administrator workflow uses Supabase for authenticated content operations. The page reads published homepage content from the `site_content` table and sends administrator actions to the `gid-admin` Edge Function. Media uploads use the `gold-info-media` storage bucket.
- The page loads Supabase JS and DOMPurify from external CDNs. A working public site therefore depends on those external services as well as GitHub Pages.

## Editing and publishing

The public site can be opened directly from `index.html`; no local build or package installation is required for the static front end.

The administrator interface is separate from ordinary visitor navigation and uses a privately registered administrator file for verification. Do not publish, commit or share that private file. The backend must have the expected Edge Function, database table and storage bucket configured for administrator editing and publishing to work.

## GitHub Pages deployment

1. Open repository **Settings → Pages**.
2. Choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**.
4. Save and wait for the Pages deployment to complete.

Expected project URL:

`https://ebidarya630-bit.github.io/Gold-dragon-info/`

The canonical URL, sitemap and robots configuration should be kept aligned if the project URL or custom domain changes.

## Accuracy and maintenance

- Keep GOLD DRAGON INFO positioned as an informational company website, not a commerce platform.
- Describe GOLD SHARE, AXT and other initiatives only to the extent supported by verified project information.
- Do not claim that a project, product, service, registration, partnership or commercial launch is complete unless confirmed.
- The presence of SEO metadata and structured data does not guarantee search indexing or AI-system recognition.
- If the translation provider, Supabase project, Edge Function, table or bucket changes, update and test the corresponding integration in `index.html`.

## Contact

The contact details displayed on the public website are maintained in `index.html`.
