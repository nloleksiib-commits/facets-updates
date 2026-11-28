# Facets of the Atlas: update files

The game fetches its updates from this site. Nothing here is meant to be read by a person.

- `latest/` holds the signed list of files of the newest version.
- `releases/<version>/` holds each version's list and its first-download zip.
- `files/` holds every file of the game once, named by the SHA-256 of its bytes.

The game accepts only a list signed with its makers' key, and only files that match that list.
