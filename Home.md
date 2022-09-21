# Welcome to the lab-tycoon-desktop wiki!

## How to build

### Windows

pyinstaller app\main.py -p ./app/ --add-data=./app/server/data;./server/data --clean --onefile --noconsole
