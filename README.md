# misala.tv for Umbrel and Home Assistant

[misala.tv](https://github.com/ALi3naTEd0/misalatv) is the dashboard for everything you watch: a scrobbler for your TV, your browser and Plex. This repository is its app store for home servers.

## Umbrel

1. Open the **App Store**, press the **⋯** menu and choose **Community App Stores**.
2. Add `https://github.com/ALi3naTEd0/misalatv-apps` and open the **misala.tv** store.
3. Install **misala.tv** and open it. The page shows a 4-digit code.
4. Allow it in umbrelOS's own terminal (**Settings → Advanced settings → Terminal → umbrelOS**):

   ```
   sudo docker exec misala-tv_server_1 misalatv allow <code>
   ```

That lets in your first phone or laptop; the next ones are allowed from it. Not tried on a real Umbrel yet: if something fails, [tell us](https://github.com/ALi3naTEd0/misalatv/issues).

## Home Assistant

Coming with the next version (beta 10).

Other systems (Unraid, CasaOS, Docker, a PC) and help: [the main repository](https://github.com/ALi3naTEd0/misalatv). The files here are made there, in `packaging/homeserver`.
