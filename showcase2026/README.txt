ECE 425/525 Final Project Showcase website (Fall 2026)

To add it to jyotikrd.github.io:
1. Copy this whole "showcase2026" folder into the root of your jyotikrd.github.io repository
   (next to teaching.html).
2. Commit and push. The page will be at https://jyotikrd.github.io/showcase2026/

Team demo videos:
All 15 captioned demos are already in media/demos/ (P01.mp4 ... P15.mp4, each under 25 MB,
with a poster image P01.jpg ... P15.jpg) and play directly on the page.

To swap one for a Panopto or YouTube link later:
Open index.html, search for "const PROJECTS=", find the team (e.g. "id": "P03") and change its
"demo" field, for example
  "demo": "https://www.youtube.com/embed/VIDEO_ID"
  "demo": "https://arizona.hosted.panopto.com/Panopto/Pages/Embed.aspx?id=..."
then delete that team's .mp4 from media/demos/ to save space.

Size: this folder is about 300 MB. GitHub Pages recommends keeping the whole repository
under 1 GB, so for future years consider Panopto/YouTube for the demo videos.
Uploading through github.com's web page is limited to 25 MB per file and 100 files per upload;
using git or GitHub Desktop avoids that.
