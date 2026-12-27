# zaydvlach.github.io

## Adding a post
Create a file in `_posts/` named `YYYY-MM-DD-any-title.md`:

    ---
    images:
      - src: "images/example.jpg"
        alt: "What the picture shows"
        caption: "Optional caption"
    ---
    Write here. A blank line starts a new paragraph.
    A single line break stays a line break.

The `---` lines are required, even with no images (leave the `images` part out).
Commit, and the date heading and nav link appear on their own.
Use one post per date. A post dated in the future stays hidden until the site is rebuilt after that date.
