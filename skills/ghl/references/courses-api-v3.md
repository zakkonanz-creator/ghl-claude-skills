# Courses API v3 (memberships)

Verified 2026-11-25 on a sub-account with a Private Integration token (PIT) that has the courses scopes.

Headers: `Authorization: Bearer <PIT>`, `Version: v3`, `Accept: application/json`. Every call takes `?locationId=<loc>`. Scopes `courses.readonly` / `courses.write`. Python urllib needs a `User-Agent` header.

## Proven
| Call | Result |
|---|---|
| `GET /courses/products?limit=50` | `{products:[{id,title,description,customJs,libraryOrder,…}], nextCursor}` |
| `GET /courses/products/{productId}` | One course (title, description, customJs/Css, posterImage) |
| `GET /courses/products/{productId}/categories` | Modules: `id, title, visibility, sequenceNo, parentCategory` |
| `GET /courses/products/{productId}/lessons?limit=100` | Lessons: `id, title, description (HTML), categoryId, visibility (published/draft), sequenceNo, contentType, metaData` |
| `PUT /courses/products/{productId}/lessons/{lessonId}` body `{"description": "<html>"}` | 200. Only the description changes; title, visibility, sequence etc. untouched. The edit is visible to members right away (no publish step). |
| `PUT /courses/products/{productId}` body `{"customCss": "<css>"}` | 200, returns the course. Partial update: only `customCss` changes, every other field (title, customizations, lesson settings, library order) is the same on re-read. `{"customCss": null}` clears it. Verified 2026-12-04 (set, then restored). The same route probably takes `customJs` / `customHeader` / `customFooter` (not tested). |

## How to edit safely
1. `GET` all lessons and save the JSON as a backup before writing.
2. Re-`GET` each lesson right before you change it (work from the live copy, not the backup), do exact string replaces, `PUT`, then re-`GET` and compare.
3. Links: match the house style `<a target="_blank" rel="noopener noreferrer nofollow" href="…">`.
4. Bulk find-and-replace (e.g. filling `[VAR: …]` placeholders) works well this way: one value, every lesson, verified per write.

## Not tested / browser only
- Create/delete lessons or modules, quizzes, enrollments, progress (listed in HighLevel's docs, not exercised).
- Course hero image, video upload, lesson **file attachments** (members see them in an "Attached Files" box; not in the lesson JSON).
- **Community Learning tab order and course visibility (Private / All members)**: set in the community (card ⋮ → Edit; "Move card"). Card "Delete" deletes the whole course.
- Member lesson URL needs the module: `<your-portal-domain>/courses/products/<id>/modules/<categoryId>/lessons/<lessonId>?groupSlug=<slug>`; without `/modules/…` it 404s.
