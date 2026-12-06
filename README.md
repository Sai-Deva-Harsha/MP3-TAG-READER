# 🎵 MP3 Tag Reader/Editor (C)

A command-line tool in C to view and edit the ID3v2 tags of an MP3 file.

## How it works

- Opens the MP3 and checks for the ID3v2 header (the first 10 bytes).
- Reads the tag frames one by one (frame ID, size, data).
- Decodes the text and shows Title, Artist, Album, Genre, Year and Comment.
- For editing, it finds the matching frame and overwrites its value inside the file.

## Build

    gcc main_1.c mp3.c -o mp3_tag

## Usage

    ./mp3_tag --help
    ./mp3_tag -v song.mp3
    ./mp3_tag -e -t "New Title" song.mp3

## Edit options

| Option | Edits   |
|--------|---------|
| -t     | Title   |
| -a     | Artist  |
| -A     | Album   |
| -g     | Genre   |
| -c     | Comment |
| -y     | Year    |

## Concepts used

File handling, binary parsing, structures, pointers, strings, dynamic memory and command-line arguments.

## Limitation

A new value that is longer than the old one is cut to fit the existing frame.
