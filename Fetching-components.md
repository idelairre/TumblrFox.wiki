TumblrFox includes a component fetcher (namespaced as `Tumblr.Fox.Utils.ComponentFetcher`) which basically jacks into the webpackJsonp window object, turns every module function into a string and searches through them for key words in the minified code. Its horrendously ugly but it works and manages to keep up with successive Tumblr updates where using `require` on the module number you want is not guaranteed to always work on a rapidly changing code-base.

## Planned features

Searching is expensive, the component fetcher should memoize module locations so it does not have to search each time. Re-search when the component has unexpected properties or is not found.