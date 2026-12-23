# Ember Hollow

A 3D snow survival game that runs in the browser. Chop trees, sell the wood, keep the furnace burning, expand your camp and fight off the bears that raid at night.

## Play it locally

Open `index.html` in a browser. There is nothing to install or build. You need an internet connection, because Three.js and the fonts load from the web.

## Controls

| Action | Keys |
| --- | --- |
| Move | WASD, arrow keys, or drag |
| Chop and fight | Automatic when you are close |
| Buy in the workshop | Click, or 1 to 6 |
| Pause | P or Esc |
| Sound on or off | M |

Stand still on a pad to pay for it.

## Built with

- Three.js 0.149 for the 3D world
- Canvas 2D for the minimap and snow texture
- Web Audio API for the sounds
- localStorage for saves

Everything is in `index.html`. To change the balance, look for "Rules you can tune" near the top of the script.

## Put it online with GitHub Pages

In the GitHub repository, open Settings, then Pages. Under "Build and deployment", choose "Deploy from a branch", pick `main` and `/ (root)`, and save.
