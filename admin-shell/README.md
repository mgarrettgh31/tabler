# Standalone Tabler admin shell

Open `index.html` directly in a modern browser with internet access. No build step, Node.js, or local demo assets are required. To serve it over HTTP, run `python3 -m http.server 8000` from this directory and open `http://localhost:8000`.

## Source

The fork's `dev` branch generates `preview/dist/layout-vertical.html` using Astro; the generated file is not tracked. Its source is `preview/pages/layout-vertical.astro`, which composes `shared/layouts/DefaultLayout.astro`, `shared/components/navbar/Sidebar.astro`, and `shared/components/navbar/Navbar.astro`.

This standalone file keeps the `.page`, responsive `aside.navbar-vertical`, `header.navbar`, `.page-wrapper`, and empty `.page-body` structure. Tabler 1.8.4 supports `data-bs-navbar-position="combined"`, allowing the requested top user and appearance controls to remain visible with the sidebar. Only the official, version-pinned `@tabler/core` CSS and JavaScript bundles are loaded, with the SHA-384 values from `shared/data/sri.json`. No demo CSS, chart libraries, maps, sample content, third-party photos, or other demo navigation assets are loaded.

## Next steps

- Add page content inside `<div class="page-body"></div>`. Tabler's `.container-xl` can be added within it when a page needs a conventional content container.
- Replace the hash destinations with your application's routes. For now, the nine primary navigation links update the selected state without loading nonexistent pages; browser back and forward also work.
- Replace "Admin Dashboard" with your brand and the "Admin" avatar with the signed-in user's information. Profile and Settings are placeholder destinations; Sign out is disabled until authentication is implemented.
- The color-mode button switches the entire shell and remembers the choice in local storage when available. The first visit follows the system preference. The mobile sidebar and profile dropdown are powered by Tabler.
- For offline deployment, download the two pinned CDN files into your application's assets, then replace the two URLs. Do not use demo bundles.

Tabler is MIT-licensed. See the repository's root `LICENSE` for its copyright and permission notice.
