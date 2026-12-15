# PNG to TXD (GTA San Andreas)

Static site, no build step. All conversion runs in the browser.

## Deploy on Vercel
1. Push this folder to a GitHub repo (or run `npx vercel` inside it).
2. In Vercel choose "Add New Project" and import the repo.
3. Framework preset: **Other**. Leave Build Command and Output Directory empty.
4. Deploy.

Output format: Direct3D 9 platform TXD, RenderWare 3.6.0.3 (0x1803FFFF), filter 0x1102,
device ID 2, DXT1 / DXT3 / DXT5 or uncompressed 32-bit, no mipmaps by default.
