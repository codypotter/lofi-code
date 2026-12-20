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

## Publishing

Publishing a GitHub release runs the [deployment workflow](.github/workflows/deploy.yml). The [Makefile](Makefile) handles the production build and deployment. Running `make deploy` manually also changes the deployed site and requires AWS access.
