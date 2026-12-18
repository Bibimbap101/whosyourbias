<div align="center">

# 💖 Who's Your Bias

**My K-pop bias archive: one favorite idol from each girl group, with hover-to-play video clips.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-whosyourbias.vercel.app-000?style=for-the-badge&logo=vercel)](https://whosyourbias.vercel.app)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Ant Design](https://img.shields.io/badge/Ant_Design-6-0170FE?logo=antdesign&logoColor=white)
![Create React App](https://img.shields.io/badge/Create_React_App-5-09D3AC?logo=createreactapp&logoColor=white)
![Vercel](https://img.shields.io/badge/Hosted_on-Vercel-000?logo=vercel)

</div>

---

## 🚀 How to install and use

1. Install [Node.js](https://nodejs.org) (version 18 or newer).
2. Download this repo: `git clone https://github.com/Bibimbap101/whosyourbias.git`
3. Go into the folder: `cd whosyourbias`
4. Install the packages: `npm install`
5. Start it: `npm start`. It opens at `http://localhost:3000`.
6. Hover over a photo. After 1 second, the member's video clip plays.

To make a production build, run `npm run build`. The site goes into the `build` folder.

## ✨ What it does

| Feature | What you see |
|---|---|
| 🃏 Group cards | One card per girl group, with a blurred photo background and the group's color tag. |
| 📝 Group info | A short "about" for each group and its fandom name. |
| ⭐ Favorite member table | Stage name, birth name, age and position for each bias. |
| 🎬 Hover video | Hover a photo for 1 second and a muted clip plays on loop. |
| 🌑 Spotlight effect | The rest of the page dims while you hover, and the member's info tags grow. |
| 📊 Analytics | Vercel Analytics counts visits. |

**Groups:** Hearts2Hearts, NewJeans, LE SSERAFIM, aespa, i-dle, ITZY, NMIXX, KISS OF LIFE, IVE, TWICE.

## ⚠️ Limits

- The bias list is written by hand in `src/components/MemberData.js`. Ages and group facts do not update by themselves.
- The videos are big (about 300 MB together), so the first clone takes a while.
- Hover videos need a mouse. On phones you only see the photos.
- The page uses the CSS `:has()` selector for the dim effect, which very old browsers do not support.

## 📁 Files

| Path | What it is |
|---|---|
| `src/App.js` | The page: loops over the groups and draws a card and table for each. |
| `src/App.css` | All the styling: cards, blur background, hover dim and video fade. |
| `src/components/MemberData.js` | The data: biases, groups and table columns. |
| `src/components/MemberPhotoCell.js` | The photo that turns into a video on hover. |
| `src/assets/` | Member photos (`*.png`), card backgrounds (`*_bg.png`) and clips (`*_video.mp4`). |
| `src/index.js` | Starts React. |
| `public/` | `index.html`, icons and the web manifest. |
