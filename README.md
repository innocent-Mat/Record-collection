# Music Album Collection Manager

## Description
A JavaScript project for managing a collection of music albums. The application updates album information such as artists, album titles, and track listings using a single function.

## Features
- Add new album properties.
- Update existing album information.
- Add tracks to albums.
- Create a tracks array if it does not exist.
- Delete properties when given an empty value.
- Return the updated collection after every operation.

## Function

### updateRecords(records, id, prop, value)

Parameters:
- records: Album collection object.
- id: Album ID.
- prop: Property to update.
- value: New value.

Rules:
1. If value is an empty string, delete the property.
2. If prop is not "tracks", set the property to value.
3. If prop is "tracks" and the album has no tracks array, create one and add the value.
4. If prop is "tracks" and the array exists, add the value to the end.
5. Always return the records object.

## Technologies
- JavaScript (ES6)

## Author
Created as a JavaScript practice project.
