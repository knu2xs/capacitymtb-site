# Capital City MTB site

This site uses Hugo with the Blowfish theme.

## Post authors

Set `authors = ["joel-mccune"]` in a post's TOML front matter to display Joel's
author byline. Each author ID must match the filename in `data/authors/`,
including capitalization. In the author data, `image` is an asset path and
`profile` is the Hugo content path of the person's profile. If `profile` is
omitted, the theme's author archive link is used instead.

## Profile card photos

Set `photo_position` in a person's front matter to `top`, `center` (or `middle`),
or `bottom` to control the vertical crop on their profile card. It defaults to
`center` when omitted and does not affect the photo on the profile page.

```yaml
photo: "people/example.jpg"
photo_position: "top"
```

## Photos in page text

Put photos under `assets/` and insert a figure immediately before the text that
should wrap around it. For example, a photo at `assets/people/example.jpg` can
be floated to the right:

```markdown
{{< figure src="people/example.jpg" alt="Describe the photo" figureClass="bio-photo" >}}

Your paragraph goes here.
```

For a left float, use `figureClass="bio-photo bio-photo-left"` instead. Photos
are displayed above the text on small screens; on wider screens, text may wrap
around them across multiple paragraphs.

## Publishing

In the GitHub repository, open **Settings > Pages** and select **GitHub Actions**
as the build and deployment source.

The [deployment workflow](.github/workflows/hugo.yml) builds and publishes the
site to GitHub Pages on every push to `main`. To publish manually, open
**Actions > Deploy Hugo site to GitHub Pages > Run workflow** and select `main`.

The workflow checks out the theme submodule, builds with Hugo Extended, and uses
the GitHub Pages URL as the production base URL (including any repository path).
No deployment secrets are required; the workflow uses `GITHUB_TOKEN`.
