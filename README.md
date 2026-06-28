# Facebook Clone (OOP in C++)

This project is a console-based Facebook simulation written in C++ to demonstrate object-oriented programming concepts such as:

- Inheritance (`Object -> Users/Pages`, `Post -> Memory`)
- Composition (`Post` contains `Comment`, `Activity`, `Date`)
- Polymorphism (`Print`, `PrintForHome`, `AddPostToTimeline`)
- Encapsulation of social graph and timeline behavior

## What The Program Does

The application builds a small social network in memory from text files and then runs a fixed demo scenario for user `u7`.

The demo includes:

- Viewing friend list
- Viewing liked pages
- Viewing home feed (recent posts)
- Viewing timeline
- Viewing liked users/pages for a post
- Liking a post
- Adding comments to posts
- Viewing memories
- Sharing a memory
- Viewing a page and its timeline

`Date::CurrentDate` is set to `15/11/2017` inside the code.

## Expected Data Files

At runtime, `FaceBook::Load()` loads these files from the project root:

- `pages.txt`
- `users.txt`
- `posts.txt`
- `comments.txt`

If these files are missing, the related data will not load.

## Build And Run (Windows)

Using g++ (MinGW/MSYS2):

```powershell
g++ -std=c++11 -O2 -Wall main.cpp -o facebook_clone
.\facebook_clone.exe
```

Notes:

- Entry point is `void main()` in `main.cpp`.
- The program currently calls `system("pause")`, so it is Windows-console oriented.

## Code Structure (High Level)

- `Helper`: string utility helpers
- `Date`: date storage/comparison + current date
- `Activity`: post activity types (feeling, thinking about, making, celebrating)
- `Object`: base class for `Users` and `Pages`
- `Post`: core post entity with likes/comments/activity
- `Memory`: special post that references an old post
- `Comment`: comment model
- `Users`: friends, liked pages, timeline, feed actions
- `Pages`: page title and timeline
- `FaceBook`: loader, object lookup, and demo command runner
