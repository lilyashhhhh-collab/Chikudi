APOLOGY WEBSITE — QUICK SETUP

1. Open index.html in your browser to preview the website.
2. Add your photos:
   - Put six image files in the photos folder.
   - Name them photo1.jpg, photo2.jpg, ... photo6.jpg.
   - If your images are PNG, either convert them to JPG or update the matching
     image src values in index.html (for example photo1.png).
3. Edit the apology text, captions, and [Your name] directly in index.html.
4. Test on your phone and computer.

HOST FREE WITH GITHUB PAGES
1. Sign in to GitHub and create a new PUBLIC repository.
2. Upload index.html, README.txt, and the photos folder with your images.
   Keep the folder structure exactly as it is.
3. In the repository, open Settings -> Pages.
4. Under Build and deployment, choose "Deploy from a branch".
5. Select branch "main" and folder "/ (root)", then Save.
6. Wait for GitHub Pages to publish. Your public URL will look like:
   https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/

This is a plain HTML/CSS/JavaScript website. You do NOT need Node.js or npm.
Anyone with the published link can open it. Do not upload private or sensitive
photos unless you are comfortable making them publicly accessible.

BUTTON BEHAVIOUR
- The No button moves after each of its first four clicks.
- On the fifth click, it disappears.
- Yes shows a thank-you message.
