# Board Detection

In order to determine which pinmux module needs to be load, Soletta makes use of a board detection infrastructure. This infrastructure searches for the board name in the following order:

* SOL_BOARD_NAME environment variable (Linux)
* BOARD_NAME value configured during the build
* Detect the board by processing the rules found in 'board_detect.json' (Linux)