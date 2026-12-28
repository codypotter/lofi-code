# loficode

[Read the blog](https://loficode.com) · [Why I rebuilt it in Go](https://loficode.com/posts/go-htmx-blog.html)

Most visits to my blog are reads. I moved the work of rendering posts to publish time so opening an article only requires a static file.

## How a post reaches the reader

1. The [generator](cmd/generate) renders [Markdown posts](cms/_posts) with Go and templ. The output goes into `public/`.
2. S3 stores the generated files. CloudFront serves them to readers.
3. For interactive features, htmx makes requests through API Gateway to Lambda. The article itself can load independently.

![Infrastructure diagram for loficode](infra.png)

## Local development

Use Go 1.25 or newer, Node.js with npm, Make, and `entr`. Run `npm ci` once. For features that use DynamoDB, start the local instance with `make up` using Docker Compose.

Run `npm run watch` in one terminal to build the frontend assets. In another, run `make dev` to generate pages and serve them locally. Use `make down` to stop the local database.

## Publishing a new post

1. Add a Markdown file to [cms/_posts](cms/_posts). Copy the frontmatter from an existing post and update the title, slug, summary, date, tags, and `openGraphImage`.
2. In Figma, duplicate a previous post's frame. Keep the black loficode bar, replace the photo, and update the bold italic headline on the translucent panel. See [Layered Architecture in Go](https://loficode.com/media/go-layered-architecture-16-9.png) for a visual reference.
3. Export a **1200 × 630 px PNG**. The `-16-9` suffix in existing filenames is a naming convention. The actual aspect ratio is about 1.91:1.
4. Upload the PNG to the `media/` folder in the [media bucket](infra.yaml). The site deployment syncs a separate bucket. For example, from the directory containing the export, run

   ```sh
   aws s3 cp 256-gb-mac-mini-16-9.png s3://loficode-media/media/256-gb-mac-mini-16-9.png
   ```

5. Set the full public URL in the post's frontmatter and open it to verify the upload.

   ```yaml
   openGraphImage: https://loficode.com/media/256-gb-mac-mini-16-9.png
   ```

6. Preview the post locally. The same image appears at the top of the article, in post previews and search results, and on social media.

## Deploying the site

Publishing a GitHub release runs the [deployment workflow](.github/workflows/deploy.yml). The [Makefile](Makefile) handles the production build and deployment. Running `make deploy` manually also changes the deployed site and requires AWS access.
