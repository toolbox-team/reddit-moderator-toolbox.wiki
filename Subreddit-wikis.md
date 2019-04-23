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
- `"blob"` - A zlib-compressed, base64-encoded string that, when decoded and decompressed, gives a JSON value. I have to go back and see what this actually has on it. TODO