# Highland Pipe Recreator

A client-side Web Audio app that takes any audio file (MP3, WAV, M4A, OGG, FLAC), extracts its dominant melody, and recreates it strictly within the physical limitations of a **Great Highland Bagpipe**—complete with a bundled demo audio file (`demo/amazing-grace-demo.wav`) so visitors can try it immediately.

## Modeled Bagpipe Physical Limitations
- **9-Note Mixolydian Compass:** Auto-transposes any song into the chanter's 9 legal pitches (Low G, Low A, B, C♯, D, E, F♯, High G, High A) in traditional just intonation.
- **Strictly Monophonic Chanter:** Polyphonic chords and backing tracks collapse to a single melody line.
- **Continuous Airflow (No Rests):** Mid-song silence is bridged continuously since bagpipe airflow cannot pause mid-tune.
- **Zero Dynamics:** Constant bag pressure produces flat, unvarying volume.
- **Grace-Note Articulation:** Repeated notes of the same pitch are separated with crisp ~32 ms grace notes (High G / High A / E strike).
- **Three Continuous Drones:** Two tenor drones (-1 octave) and one bass drone (-2 octaves) with authentic bag strike-in and cut-off.

## Hosting on GitHub Pages
No build step, backend, or dependencies are required.

1. Create a new repository on GitHub (e.g. `highland-pipe-recreator`).
2. Upload the contents of this folder (`index.html`, `demo/amazing-grace-demo.wav`, `.nojekyll`, `README.md`) to the root of your `main` branch.
3. In your repository on GitHub, go to **Settings → Pages**:
   - Under **Build and deployment → Source**, select **Deploy from a branch**.
   - Select the **`main`** branch and **`/ (root)`** folder, then click **Save**.
4. After ~1 minute, your site will be live at `https://<your-username>.github.io/<repo-name>/`.
