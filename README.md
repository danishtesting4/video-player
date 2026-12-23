# Video Player

A simple static video player site you can host on GitHub Pages.

## What it does

- Play a local video file (drag-and-drop or file picker)
- Load a video from a URL
- Runs entirely in the browser (local files are not uploaded)

## Use it

1. Open `index.html` in a browser, or visit the GitHub Pages URL after deploying.
2. Click **Choose video** or drop a video file onto the player.
3. (Optional) Paste a video URL and click **Load URL**.

You can also link to a hosted video with a query parameter:

```
https://<your-username>.github.io/<repo-name>/?src=https://example.com/video.mp4
```

## Deploy to GitHub Pages

1. Create a new GitHub repository (for example, `video-player`).
2. Add `index.html` to the repository (this folder's contents).
3. Push to GitHub.
4. In the repository, go to **Settings > Pages**.
5. Under **Build and deployment**, set **Source** to "Deploy from a branch".
6. Select the `main` branch and `/ (root)` folder, then save.
7. Your site will be available at `https://<your-username>.github.io/<repo-name>/`.

## Notes

- Supported formats depend on the browser (MP4/H.264 is the most widely supported).
- To host a video file in the repo itself, add the video file to the repository and use its relative path as the URL (for example, `?src=my-video.mp4`). Keep in mind GitHub has file size limits (100 MB per file; GitHub Pages sites also have size limits).
