# Virtual Stream Deck

A lightweight desktop launcher for Windows, inspired by the physical Stream Deck. It opens your favorite apps with one click from a single window.

## Features

- **One-click launching** for Discord, Spotify, Microsoft Edge, Google Chrome and Steam
- **Custom-styled interface** with a dark purple theme and hover and click effects
- **Simple grid layout** that is easy to extend with more apps

## Built with

- **Python**
- **PyQt5** for the interface
- **PyInstaller** for packaging the app as a Windows executable

## Run it locally

You'll need Windows and Python 3.

```bash
git clone https://github.com/ABarqawi9/StreamDeck.git
cd StreamDeck
pip install PyQt5
python app.py
```

Each button opens its app from the default Windows install location. If one of yours is installed somewhere else, update its path in `app.py`.

## Add your own app

In `app.py`:

1. Create a new `QPushButton` with the app's name.
2. Write a function that launches the app using its file path.
3. Connect the button to the function and add it to the grid layout.

## Possible improvements

- Choose apps from a settings screen instead of editing code
- Add app icons to the buttons
- Support macOS and Linux

## Author

**Abdelrahman Barqawi** · [GitHub](https://github.com/ABarqawi9)
