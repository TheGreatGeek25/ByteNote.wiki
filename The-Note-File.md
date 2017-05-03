The note file stores all the data for your notes and settings.

When the program runs, it first checks for a file path in the arguments. If there is one, it checks to see if it is a valid path. If it is, the program opens that note file, if not the program opens a GUI for selecting a file. If there is not a file Path in the arguments, it opens the last note file opened.

Before v1.1, the note file was always named "notes.cnote" and was located in the same directory as the program. For example: if the program was located at `C:\someFolder` the note file would be at `C:\someFolder\notes.cnote`.

As of v2.0.0, the ".cnote" file type is obsolete. The ".bynt" file type is more efficient than the ".cnote" file type, except for very small note files.

.cnote files are in plain text format, so you can edit them manually, though it is not recommended. 

.bynt files are **NOT** in plain text format.