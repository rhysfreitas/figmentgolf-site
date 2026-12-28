# Figment Golf website

The website for [Figment Golf](https://figmentgolf.com), a golf simulator for the Garmin Approach R10. It's one page of plain HTML (`index.html`) with no build step, served by GitHub Pages.

The game itself is in [rhysfreitas/VibeGolf](https://github.com/rhysfreitas/VibeGolf) and plays at figmentgolf.app.

- `img/course-*.jpg` and `img/practice.jpg`: the game's own menu backgrounds (`assets/bg/`). The `-s` files are small copies for the course picker.
- `img/course-<id>-<hole><t|g|l>.jpg`: nine more pictures of each course for its slideshow (t from the tee, g the green, l the fairway), so each course shows all nine holes. Rendered from the game with `node tools/review/thumbs.mjs <id> <hole>:tee+8/12/56 <hole>:green+6/12/58 --w=1600 --h=900` in the VibeGolf repo.
- The Windows button links straight to an installer: change it when a new version of the app is released.
- The other pictures in `img/`: the mini game tiles (`assets/thumb-*.jpg`).
- The courses and mini games are listed in the script at the bottom of `index.html`.
