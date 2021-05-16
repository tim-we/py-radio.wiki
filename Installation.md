1. Make sure you have Python 3.8 or greater installed (>=3.6 might also work but has not been tested)

2. Create a [virtual environment](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/#creating-a-virtual-environment) called `.venv` and activate it:
    - on Linux and macOS: `python3 -m venv .venv`
    - if your IDE does not activate the environment automatically you can do so manually:
`source .venv/bin/activate`

3. Install required python packages:
`pip3 install -r requirements.txt`

4. Make sure ffmpeg is installed and added to your PATH variable. PortAudio might also be required. On Ubuntu you can install these packages using: `sudo apt install ffmpeg`.
You might also need the following packages: 
    - `libportaudio2`
    - `libatlas-base-dev`
    - `pulseaudio`

5. Build the web interface:
    - Make sure you have node.js and the node package manager (npm) (`sudo apt install nodejs npm`)
    - run
    ```
    cd web
    npm install
    npm run build:production
    cd ..
    ```

6. Create a `config.json` file in the py-radio root directory and specify the library folder location. See [config.example.json](https://github.com/tim-we/py-radio/blob/master/config.example.json) for an example. The library folder should contain the following subfolders:
    - `music` (should contain media files)
    - `hosts` (can be empty)
    - `night` (can be empty)

    You can find a list of all available config keys [here](https://github.com/tim-we/py-radio/wiki/config.json).

7. Start py-radio via `python3 app.py`

8. (_Optional_) Serve web interface on a port below 1024:
    `sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-ports 6969`