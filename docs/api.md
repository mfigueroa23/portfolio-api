# API reference
Endpoints of the [Portfolio API](../README.md). The production base URL is `https://api.figueroa-sanchez.com`.

## Endpoints
Routes marked with 🔒 require `Authorization: Bearer <accessToken>`. Public reads accept `?lang=en|es`. Errors always have the shape `{ error, fields? }`.

| Method & route | Description |
|---|---|
| `GET /` | Health check |
| `POST /auth/google` | Exchange a Google ID token for an access token |
| `POST /contact` | Send the contact form |
| `POST /testimonials` | Submit a testimonial for review |
| `GET /content/<collection>` | List a collection |
| `GET /content/<collection>/all` 🔒 | Owner list, including drafts and Spanish fields (not in `social-links` or `technologies`) |
| `POST /content/<collection>` 🔒 | Create an item |
| `PUT /content/<collection>/:id` 🔒 | Replace an item |
| `DELETE /content/<collection>/:id` 🔒 | Delete an item |
| `GET /content/{projects,posts}/:slug` | A published project or post |
| `POST /content/{projects,posts}/:id/{publish,unpublish}` 🔒 | Publish or return to draft |
| `GET /content/posts/feed` | The 20 most recent posts |
| `GET /content/testimonials/pending-count` 🔒 | Testimonials waiting for review |
| `POST /content/testimonials/:id/approve` 🔒 | Approve a testimonial |
| `POST /markdown/render` 🔒 | Render Markdown to HTML |
| `POST /files?name=<name>` 🔒 | Upload an image or PDF |
| `GET /files` 🔒 | File library |
| `GET /files/:id` | Serve a file |
| `GET /files/:id/references` 🔒 | Items that use a file |
| `DELETE /files/:id` 🔒 | Delete a file |
| `GET /resume` | The current resume PDF |
| `GET /resume/assignments` 🔒 | Resume assigned to each language |
| `PUT /resume/assignments/:lang` 🔒 | Assign a resume |
| `DELETE /resume/assignments/:lang` 🔒 | Clear a resume |

`<collection>` is one of `experiences`, `projects`, `posts`, `certifications`, `testimonials`, `highlights`, `social-links`, `technologies` and `contact-info`.

## Examples
Health check:
```bash
curl http://localhost:3000/
# {"status":"ok"}
```

Published projects in Spanish:
```bash
curl "http://localhost:3000/content/projects?lang=es&limit=5"
```

Second page of posts with a tag:
```bash
curl "http://localhost:3000/content/posts?page=2&tag=nestjs"
```

Send the contact form:
```bash
curl -X POST http://localhost:3000/contact \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane","email":"jane@example.com","message":"Hello!"}'
```

Sign in and create a draft post:
```bash
TOKEN=$(curl -s -X POST http://localhost:3000/auth/google \
  -H "Content-Type: application/json" \
  -d '{"credential":"<Google ID token>"}' | jq -r .accessToken)

curl -X POST http://localhost:3000/content/posts \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"My first post","slug":"my-first-post"}'
```

Upload an image:
```bash
curl -X POST "http://localhost:3000/files?name=cover.png" \
  -H "Authorization: Bearer $TOKEN" \
  --data-binary @cover.png
```
