# The Setup Window
The setup window can be opened by clicking on "Setup" in the upper right of the [main window.](The-Main-Window)

![2021 05 27 16 20 12](images/2021-05-27_16-20-12.jpg)

The community and hidden files folder path fields must be supplied before the program can be used. The community folder field should point to the directory where third-party add-ons are installed for MSFS. The exact location of the community folder will differ from one computer to the next depending on how MSFS was installed. A good web page to help find the folder can be found at Just Flight here:

[Where is the "Community" Folder MSFS2020](https://support.justflight.com/support/solutions/articles/17000113722-where-is-the-community-folder-msfs2020)

The hidden folder refers to a folder that Plugin Manager will use to hide add-ons from MSFS. Because it uses a "move" operation for this, the hidden folder must exist on the same volume as the community folder. For example, if the community folder is on drive D, then the hidden folder must also exist on drive D. You can create the hidden folder anywhere on the same volume, **except within the community folder.**

The zip files folder path is optional but recommended. If supplied, it will provide a default location to start looking for zip files during the operation of the program.

Logging is not yet implemented for end users. At this point only debug logging is supported. In the near future, a text file log will be added to support troubleshooting by the end-user.

Note: Changes made on this page are committed when the window closes, either by clicking "Done," or by clicking on the close button in the upper right corner of the window. In other words, the cancellation of changes made within the window is not supported.