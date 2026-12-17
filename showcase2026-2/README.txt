ECE 425/525 Final Project Showcase website (Fall 2026)

To add it to jyotikrd.github.io:
1. Copy this whole "showcase2026" folder into the root of your jyotikrd.github.io repository.
2. Commit and push. The page will be at https://jyotikrd.github.io/showcase2026/
3. Add a link to it from teaching.html, e.g.
   <a href="showcase2026/index.html">ECE 425/525 Final Project Showcase (Fall 2026)</a>

To add a team's 5-minute demo video:
Open index.html, search for "const PROJECTS=", find the team (e.g. "id": "P03"),
and put the video in its "demo" field:
  - a file you upload next to the page:  "demo": "media/P03-demo.mp4"
  - or an embed link:  "demo": "https://www.youtube.com/embed/VIDEO_ID"
                       "demo": "https://arizona.hosted.panopto.com/Panopto/Pages/Embed.aspx?id=..."
Cards with an empty "demo" keep showing the "Coming soon" placeholder.

GitHub's file limit is 100 MB per file; the two highlight videos are about 10 MB each.
For fifteen 5-minute demos, YouTube or Panopto embeds are the better choice.
