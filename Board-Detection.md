# Board Detection

In order to determine which pinmux module needs to be load, Soletta makes use of a board detection infrastructure. This infrastructure searches for the board name in the following order:

* SOL_BOARD_NAME environment variable (Linux)
* BOARD_NAME value configured during the build
* Detect the board by processing the rules found in 'board_detect.json' (Linux)

Board's name is then used to search for it's module. First, in the built-in modules list and then for `<DESTDIR>/lib/soletta/modules/pin-mux/<board_name>.so`.