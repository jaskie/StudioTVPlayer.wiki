It's possible to load (and play) rundown(s) when the application starts. It's possible to provide one rundown to each of defined players in StudioTVPlayer.
Syntax:
```
StudioTVPlayer.exe "LoadRundown:Player 1=C:\My Documents\My rundown.rundown"
```
- quote the parameter if contains any space,
- use player name as defined in the application configuration,
- mark the first and all subsequent rundown items if they should start immediately after loading.
- only one instance of the application is allowed at a time, so subsequent starts with parameters will not load any rundown.