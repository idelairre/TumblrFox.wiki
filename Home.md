## About

This wiki documents TumblrFox's features and provides some notes about their implementation. It is also meant to provide fair warning about any issues they might have.

Documentation about Tumblr components is mostly for myself and anyone interested in seeing what is hanging around the Tumblr window object. It would not make sense to outright steal Tumblr's code since it is very minified/uglified and hard to read but it can provide inspiration for developing pure Backbone apps that are not dependent on frameworks such as Marionette or Thorax.

## Features

+ Dashboard search
+ Follower search
+ Following search
+ Likes search

## Experimental (unstable) features

+ Save and restore cache (mostly stable: maximum cache tested was 130mb)
+ Full text search for likes (somewhat stable: at 30,000+ posts it performs slowly and becomes a memory hog)
+ Sync cache to Firebase (unstable: breaks on 20,000+ likes)

## Note on caching

It is possible to use TumblrFox without caching upfront since any new likes and followers are automatically synced to its cache. However, if you want TumblrFox to access all your likes throughout time you'll have to run the caching process. 

# TumblrFox Options

To enable experimental features, perform caching functions, or set options, mosey on to TumblrFox's extension view.

![](https://66.media.tumblr.com/5a25141177f7ec0a185ac4bf3a1fe310/tumblr_inline_o8abzh1OgO1qcc1rk_500.png)

## Options

+ Enable logging: enabling will print all Tumblr Backbone events to the console. This can be useful for debugging and error reporting. Enabling will cause a small hit to performance since printing to the console is somewhat expensive.
+ Set user: defaults to the user you logged in with. Defaults to the user you are currently logged in with. Manually set this if you have multiple Tumblr logins
+ Use default api keys: at the moment TumblrFox has less than 10 users, however, if TumblrFox has somehow reached Tumblr's request limit you can set it to use different api keys.

## Experimental

+ Enable full text search: enables full text search using Fuse. Otherwise it defaults to searching by tags. Currently limited to only 4000 posts (there will be a feature added soon to change this since people's memory might differ between computers). TumblrFox applies the filters you set before initializing Fuse so the search covers as many posts as possible.

+ Save cache via Firebase: uses Google's Firebase service to back up and restore posts. This is useful if you find you need to reset your cache often or use TumblrFox on multiple computers. Currently has data limits and can become wonky on 20,000+ posts.

## Saving, syncing, uploading, and restoring data

You may rightfully conclude that caching is a painfully drawn out process. Fortunately, you can do it once and then either save your cache to your hard-drive or upload it to Firebase. **Note:** since TumblrFox automatically adds new likes to your cache, it is a good idea to backup or sync your data every once and a while.

+ Save cache: the default option for backing up data is saving the cache to your file system. Once you click the "save cache" button, TumblrFox will begin assembling "TumblrData.csv" and will automatically download it upon completion. **Note:** The file is not easily human readable unless you apply the deliminator ("Ꮂ"). Once saved, you can select this file by clicking "restore cache" and TumblrFox will begin parsing the file and on completion will add the stored data to your cache.

+ Sync cache: if you have the "save cache via firebase" option selected, TumblrFox will begin uploading posts that have not previously been synced to Firebase. This is a better option if your cache is less than 30,000 posts and you don't want to handle large backups. **Note:** at the moment there is no way to delete your cache and feasibly someone with the TumblrFox firebase database link could download it. If syncing to Firebase is more reliable and preferable than saving a csv file than I will add authentication and security to cached databases.

+ Restore cache: clicking the "restore cache" button will either allow you to select your cache file on your hard drive for TumblrFox to parse or automatically begin downloading your cache and parsing it depending on your selected backup option.

+ Reset cache: clicking "reset cache" will nuke your cache. Sometimes this is necessary after breaking changes or updating. Use this as a last resort to dealing with bugs.

