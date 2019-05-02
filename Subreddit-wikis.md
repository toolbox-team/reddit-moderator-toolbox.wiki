# Subreddit wiki storage

Toolbox uses Reddit wiki pages for most of its storage. This page documents what gets stored where.

Toolbox configuration for each subreddit is stored in wiki pages on that sub:

- The `/r/<sub>/wiki/toolbox` page stores general configuration information. Removal reasons, mod macros, and domain tags are all stored on this page.
- The `/r/<sub>/wiki/usernotes` page stores everything relating to usernotes.

Additionally, there is some personal configuration that is stored in a subreddit of the user's choice (usually a personal subreddit, as multiple mods using these wikis on a single sub will result in bad things):

- Pages that are children of `/r/<sub>/wiki/notes` store personal notes in plain text. The personal notes module of Toolbox is essentially just an alternate interface for editing these pages, so there is no special format for them.
- The `/r/<sub>/wiki/tbsettings` page stores a backup of personal Toolbox settings for a given user. Users should not generate this page on subreddits they moderate; instead, backups should be sent to a personal subreddit owned by the user. The existence of this page is not guaranteed, as users are not required to back up their settings. Other applications/scripts should not modify this page, but may attempt to read from it to pull preferences for the active user.

## `/r/<sub>/wiki/toolbox`

This page contains a plain JSON object with the following properties:

- `"ver"` - Settings format version. This document describes version `1`. Higher values indicate a breaking change to this format.
- `"domainTags"` - An array of objects representing the domain colors for the subreddit. Each object has:
	- `"name"` - The domain that the tag applies to, as a string. (e.g. `"example.com"`)
	- `"color"` - The color for the tag, in CSS 6-character hex format with a leading `#`. (e.g. `"#0094FF"`)
- `"removalReasons"` - An object describing removal reasons configuration for the subreddit. Strings in this section may accept placeholders, which need to be defined here. TODO
	- `"pmsubject"` - A string defining the default subject to use when sending a removal reason as a private message or modmail message. Accepts placeholders.
	- `"logreason"` - TODO
	- `"logsub"` - TODO
	- `"logtitle"` - TODO
	- `"bantitle"` - TODO
	- `"getfrom"` - TODO
	- `"reasons"` - An array of objects representing the removal reason templates for the subreddit. Each has:
		- `"title"` - Title of the removal reason. Should be displayed in the reason selection interface.
		- `"text"` - Text content of the removal reason. Accepts placeholders, as well as a subset of HTML which needs to be documented. TODO
		- `"flairText"` - Flair text to be applied to posts this reason is used on. Empty string for none.
		- `"flairCSS"` - Flair CSS class to be applied to posts this reason is used on. Empty string for none.
- `"modMacros"` - An array of objects representing the mod macros for the subreddit. Each object has:
	- a bunch of properties that I need to document properly later TODO

## `/r/<sub>/wiki/usernotes`

This page contains a plain JSON object with the following properties:

- `"ver"` - Settings format version. This document describes version `6`. Higher values indicate a breaking change to this format.
- `"constants"` - An object with the following:
	- `"users"` - An array of *moderator* usernames (without the leading "u/", e.g. `"geo1088"`) representing moderators who have added usernotes to people. Existing entries in this list are sacred: after a moderator is added to this list, they can never be removed. Each individual note stores its responsible moderator as an index corresponding to a moderator in this array. If you need to create a usernote on behalf of a user not in this array, add their name to the end; *never* modify existing entries in this array.
	- `"warnings"` - An array of note type names. I'm not really sure about this one, need to look back at the code. TODO
- `"blob"` - A zlib-compressed, base64-encoded string that, when decoded and decompressed, gives a JSON object containing all usernotes.

### Working with the `"blob"`

To convert from the blob string to a usable object/dictionary/etc, do the following:

1. Decode the base64 string to binary data.
2. Use [`zlib`](https://www.zlib.net/) (or any other tool/package that implements its algorithms) to inflate the compressed binary data into a JSON string.
3. Parse the JSON string into a workable value.

This will yield a JSON object described in the next section.

For example, a sample implementation in Node.js, using the [`pako`](https://github.com/nodeca/pako) library for its `zlib` implementation:

```js
const pako = require('pako');
const blob = '...'; // This would be the full base64 string

// Use a Buffer to convert the data from a base64 string to a binary string
const binaryData = Buffer.from(blob, 'base64').toString('binary');
// Use pako to inflate/decompress the binary data into a JSON string
const jsonString = pako.inflate(binaryData, {to: 'string'});
// Parse the string as JSON to get our final users object
const usersObject = JSON.parse(jsonString);
```

To convert a users object back to a blob for saving to the wiki, apply the process in reverse:

1. Convert the modified object back into a JSON string
2. Use `zlib` (or any tool/library implementing its algorithms) to deflate the JSON string into binary data
3. Encode the binary data into a base64 string

Another sample implementation in Node.js:

```js
const pako = require('pako');
const usersObject = {...}; // This would be the full users object

// Stringify the object
const jsonString = JSON.stringify(usersObject);
// Deflate/compress the string
const binaryData = pako.deflate(jsonString);
// Convert binary data to a base64 string with a Buffer
const blob = Buffer.from(binaryData).toString('base64');
```

### The users object

When you've decompressed the blob, you'll get an object with Reddit usernames as keys and objects as values. Each user's object has the following properties:

- `"ns"` - An array of note objects. This is all the usernotes set on a user. Each note object in the array has the following:
	- `"t"` - The timestamp of the note's creation, a number of *seconds* (not milliseconds) from the epoch (1970-01-01 00:00 UTC).
	- `"n"` - The note text, a string.
	- `"m"` - A number representing the moderator who added this note. This number is an index of the `constants.users` array, and the corresponding item in the array is the moderator's name as a string.
	- `"w"` - A number representing the type/color of the note. This number is an index of the `constants.warnings` array, and the corresponding item in the array is an object describing the note type (described above).
	- `"l"` - A string representing a link to where the note was added from. This string may use one of several special formats, and should *not* be assumed to be a full permalink.

### Link string formats

To save space, Toolbox avoids storing full URLs in usernotes when it can. Instead, shorthand formats are used and converted into full URLs when read. In the following examples, things in `(PARENTHESES)` are stand-ins for substrings; all other characters are literal.

- `l,(LINKID),(COMMENTID)` represents a link to a comment and is equivalent to `https://www.reddit.com/comments/(LINKID)/_/(COMMENTID)`.
- `l,(ID)` represents a link to a Reddit submission and is equivalent to `https://www.reddit.com/comments/(LINKID)` or `https://redd.it/(LINKID)`.
- `m,(THREADID)` represents a link to an old modmail thread and is equivalent to `https://www.reddit.com/messages/(THREADID)`.
- Raw URLs are sometimes stored directly. Toolbox itself stores links to new modmail threads as full URLs, for example. Writing full URLs other than new modmail permalinks is discouraged—don't introduce external URLs, and use the shorthand formats for other resources on Reddit. However, for legacy support, you should support reading arbitrary URLs, and optionally convert them to the shorthand formats when applicable.