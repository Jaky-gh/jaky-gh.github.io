# Anthony Truong

Source for [jaky-gh.github.io](https://jaky-gh.github.io), a personal portfolio built with Jekyll and the [al-folio](https://github.com/alshedivat/al-folio) theme.

## Editing the site

- `_pages/about.md`: biography and profile settings.
- `_data/cv.yml`: CV content, displayed using RenderCV format.
- `_pages/`: navigation pages, including the CV, projects, and repositories.
- `_data/repositories.yml`: repositories displayed on the site.
- `_data/socials.yml`: social and contact links.
- `_config.yml`: site settings and feature flags.
- `assets/img/prof_pic.jpg`: profile image.

Template demo posts, projects, news, books, courses, and their media have been removed. Add project entries under `_projects/` or blog posts under `_posts/` when needed. News and latest posts are disabled on the home page until personal content is added. External blog imports are empty.

## Local preview

With Docker installed:

```bash
docker compose pull
docker compose up
```

Open [localhost:8080](http://localhost:8080). See [INSTALL.md](INSTALL.md) for setup details and [CUSTOMIZE.md](CUSTOMIZE.md) for content and theme options.

## Deployment

The [deployment workflow](.github/workflows/deploy.yml) builds the site when site files change on `main` and publishes the result to `gh-pages`.

Formatting checks, site link checks, accessibility checks, security checks, and CV generation workflows are retained. Workflows for publishing the upstream theme's Docker images and benchmarking its demo site have been removed.

## License

Based on al-folio, distributed under the [MIT license](LICENSE).
