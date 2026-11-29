# Archive a Space to GitHub — workflow

Git-FED's arc: when a space is done, archive the project. Store it in a GitHub repo, then delete the space. No questions, just do it, fast. Learned 2026-11-28 archiving Muse AI Manga (took too long the first time because of asking questions — don't do that).

## Steps

1. Export the space: `artifact.export` on the space slug. This gives one self-contained HTML file with assets inlined. Record its byte size and SHA-256 (`sha256sum file.html`).
2. Pick the target repo (his call, or the project's own repo). Check it exists and get its main head SHA with the GitHub connector (`list_commits`, branch main). Check the target paths are not already in the repo.
3. Push with the GitHub connector `push-files` (snapshot push). A single 7.5 MB file fails with HTTP 413 through the MCP push, even though the guide says 16 MiB. So split it first:
   ```
   split -b 900000 -d file.html /path/to/parts/file.html.part
   cat /path/to/parts/file.html.part* | sha256sum   # must match the original
   ```
   That gives 900,000-byte parts (last one smaller). Push each part on its own, one commit each, in order part00, part01, ... Record each commit SHA.
4. Push a small `SPACE-EXPORT-README.md` at the repo root with the reassembly command and the SHA-256:
   ```
   cat file.html.part00 file.html.part01 ... > file.html
   ```
   Full SHA-256 of the reassembled file goes in that README.
5. Verify before deleting anything: download every part back from `raw.githubusercontent.com/<owner>/<repo>/main/<part>`, concatenate, `sha256sum` — it must match the original exactly. If it doesn't, stop, do not delete.
6. Delete the space: `artifact.delete`, kind `web_static`, slug of the space. It is permanent.
7. Delete the local copies off the system: the exported HTML, the split parts, the note dir, and any verify downloads. Keep only the sync record / this workflow doc.
8. Do NOT overwrite the repo's existing site (its index.html, pages/, assets/) unless he explicitly says replace it. Store the space as new files.

## Rules

- 10-minute max wait on any task, then check status, kill the stuck task, switch route, retry another way, or tell him. Never wait silently for an hour.
- No questions when he says just do it. Do the push, verify, delete, report done.
- GitHub is zero writes normally; an archive order from him in the moment is the explicit override for that one archive.
- First proven use: Muse AI Manga space v13, 2026-11-28 ~18:54 EST, into Git-FED/MuseAi-Manga-Reader, 9 parts, SHA-256 0496309025fe5e4e9d0afc91b39e71925c0a0254c4f05e9149e3ec1cf5502f00, commits part00 dd43fd16 through part08 7f7438d4, note c9aa72f3.
