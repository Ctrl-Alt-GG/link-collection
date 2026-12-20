# Ctrl-Alt-GG Spawn

[Spawn](https://spawn.ctrl-alt-gg.hu/) is the English link page for the
Ctrl-Alt-GG LAN. Some services, including the game server list and file
host, are only available on the event network.

## Run locally

Use standard Hugo at the version in `config.toml` under
`[module.hugoVersion]`. The dev container installs Hugo and Node for you.
If you use nvm, run the following from the repository root.

```sh
nvm use
npm ci
npm run dev
```

Open <http://localhost:1313/>. Tailwind watches the templates and Hugo
reloads the page as you edit.

## Update the page

- Edit the title, description and `params.wifiPassword` in
  [content/_index.md](content/_index.md). Omit the password to hide the
  Wi-Fi line. Anything you put here is public. The Markdown body appears
  above the links.
- Edit `params.author.links` in [config.toml](config.toml) to change the
  destinations or their order. Leave planned services commented out.
- For a new link, use an outline SVG from [Tabler Icons](https://tabler.io/icons)
  in `assets/icons/` and an English label in [i18n/en.yaml](i18n/en.yaml).
  Include its `.link-<type>` selector in [assets/css/main.css](assets/css/main.css) to use the shared row
  style. Unstyled types use the purple fallback.

The icons come from the `icons/outline` directory of `@tabler/icons`.
The original icon name is in each SVG's class. The site includes the
[Tabler Icons license](static/tabler-icons-LICENSE.txt).

For example, the first entry below uses `assets/icons/care.svg` and
`link.care`. The second shows the optional overrides.

```toml
links = [
  { care = "https://care.ctrl-alt-gg.hu" },
  { servers = { href = "https://servers.ctrl-alt-gg.hu", icon = "servers", text = "Game servers", target = "_blank", title = "Find a server" } },
]
```

## Build and publish

Run `npm run build` to produce the static site in `public/`. The build
compiles Tailwind before Hugo and fails on warnings, missing icons or
incomplete links. Check the page on a phone and with the keyboard before
publishing.

The [shared build action](.github/actions/build-site/action.yml) runs the
same build for Azure Static Web Apps, GitHub Releases and GHCR. A push to
`main` deploys the site and publishes the `latest` image. A tag publishes
a versioned image and a release with `site.zip` for local hosting.
