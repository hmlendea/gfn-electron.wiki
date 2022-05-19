# Gamepad controls are not detected

If you are using the flatpak version, you might need to give it permission to access `udev` as read-only.

In order to do so, you can do either of the following:
- Through the GUI
  - Open the [Flatseal](https://flathub.org/apps/details/com.github.tchx84.Flatseal) application
  - Choose the ***GeForce NOW Electron*** application in the left sidebar
  - Scroll down to the ***Filesystem*** section
  - Click on the ***Add*** button to the right of *Other files*
  - Write `/run/udev:ro` in the newly-created empty textbox

- Through the command-line
```bash
flatpak --user override --filesystem=/run/udev:ro io.github.hmlendea.geforcenow-electron
```

# Steam Deck controls are not detected

You will need to launch the application with the `--filesystem=/run/udev:ro` argument.

1. Open the settings menu for the app
![](https://user-images.githubusercontent.com/36053358/168039792-cf347bbe-222e-405a-bbab-a715235e9728.jpg)

2. Open Properties
![](https://user-images.githubusercontent.com/36053358/168039794-c60a369a-049a-4604-8ebe-c3205202cbcc.jpg)

3. Add the command-line argument
![](https://user-images.githubusercontent.com/36053358/168039795-888bad55-fc4e-43ec-b786-bed14e3af3a6.jpg)

If that didn't fix the issue, you could also try [this fix](https://github.com/hmlendea/gfn-electron/wiki/Troubleshooting#gamepad-controls-are-not-detected).