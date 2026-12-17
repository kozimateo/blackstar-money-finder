# Black Star · Money Finder

Find official US state and federal directories for unclaimed money and track which ones you have checked.

![Running Black Star · Money Finder interface](docs/interface.webp)

## Run locally

Use Python 3.12. Create and activate a virtual environment in the repository folder.

```sh
python -m pip install -r requirements.txt
python run.py
```

Open [127.0.0.1:8090](http://127.0.0.1:8090/). Stop the server with Ctrl+C before starting another tool on this port. Keep the server on loopback.

## Using Money Finder

Choose a state and follow an official link. If you enter a name, the interface attempts to copy it to your clipboard when you open a directory.

## Data and limitations

The directory does not file claims or search government sites for you. Check the destination and terms before sharing personal information. Completion marks use browser storage.

## Browser check

Load the directory, check state coverage and select California. To run the included check, install the test dependencies in a clean environment after the steps above and stop the app first.

```sh
python -m pip install playwright
python -m playwright install chromium
python test_browser.py
```

[Black Star suite](https://github.com/kozimateo/blackstar) · [AGPL-3.0](LICENSE)
