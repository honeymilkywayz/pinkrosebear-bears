# PinkRoseBear Blind Box bears

The art for the PinkRoseBear surprise box stream widget: 240 bears, in `bears/001.png` to `bears/240.png`: the Boutique edition is 1 to 120 and the Adventure edition is 121 to 240.

The StreamElements widget loads them from this repository's GitHub Pages site. `index.html` is a page showing the whole collection.

## Updating viewer collections

`collections.json` holds every viewer's collection, and the "Find your collection" search on the page reads it. To update it after a stream:

1. In the StreamElements overlay editor, click **Export collections for the website**.
2. Copy all the text that appears.
3. Here on GitHub, open `collections.json` (on the `gh-pages` branch), click the pencil icon, replace everything with what you copied, and click **Commit changes**.
