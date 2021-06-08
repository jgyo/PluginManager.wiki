# Synchronize Plugin Folders

Sometimes the database used by Plugin Manager can get out of sync with the actual plugins you have installed in MSFS. The "Synchronize" button on the ["Folders"][1] tab of the [main window][2] will take care of that.

![The folders tab](https://i.imgur.com/qoHtEIc.png)

When you press "Synchronize," Plugin Manager will examine the community folder and the hidden folder you have defined in the [Setup window][3] and compare their contents with the folders which are described in the database. If there are extra folders in the database, the program will delete them. If there are folders that are missing in the database, the program will add them. If folders have been moved between the community folder and the hidden folder, their "Hidden" field will be modified to reflect the change.

**Note:** If the database is already in sync (or almost in sync) with the community and hidden folders, it may appear that nothing has happened when you click "Synchronize." We will change this appearance in a future version of Plugin Manager.

  [1]: Main-Window-Folders-Tab
  [2]: The-Main-Window
  [3]: The-Setup-Window
