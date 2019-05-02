# `/r/<sub>/wiki/toolbox`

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
- Others (TODO)
