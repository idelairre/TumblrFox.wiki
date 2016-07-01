## About

This wiki documents TumblrFox's features and provides some notes about their implementation. It is also meant to provide fair warning about any issues they might have.

Documentation about Tumblr components is mostly for myself and anyone interested in seeing what is hanging around the Tumblr window object. It would not make sense to outright steal Tumblr's code since it is very minified/uglified and hard to read but it can provide inspiration for developing pure Backbone apps that are not dependent on frameworks such as Marionette or Thorax.

## Note on caching

In order to search and filter your likes TumblrFox has to undergo a large upfront caching process. It is possible to use TumblrFox without caching upfront since any new likes and followers are automatically synced. Unfortunately, if you want TumblrFox to access all your likes throughout time you'll have to run the caching process. Fortunately, you pretty much only have to do this once and the extension has [several ways of mitigating the pain](https://github.com/idelairre/TumblrFox/wiki#saving-syncing-uploading-and-restoring-data) of expanding/restoring your cache after the first run.

## Features

+ Dashboard search
+ Follower search
+ Following search
+ Likes search

## Experimental (unstable) features

+ Save and restore cache (mostly stable: maximum cache tested was 130mb)
+ Full text search for likes (somewhat stable: at 30,000+ posts it performs slowly and becomes a memory hog)
+ Sync cache to Firebase (unstable: breaks on 20,000+ likes)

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

## Cache

+ Cache likes: here you can select up to what point you would like to search and filter your cache. The default setting allows you to fetch all your likes up until Tumblr was founded (fun fact: Tumblr was founded in February of 2007) or a certain page. Maybe you don't want to fetch all your likes at once or want to avoid your likes from before 2013, I know I have my reasons. Once you select your fetching options, clicking "cache likes" will start the fetching process and display a progress bar.

+ Cache followers: Much faster than caching posts. Clicking "cache followers" will begin downloading followers. There is a bug with the Tumblr api where it occasionally errors out at 1200 followers, TumblrFox will automatically retry after a few seconds to work around this error. If it fails again, waiting a few seconds to cache the remaining ones will work just fine since TumblrFox remembers the last fetch parameters.

## Saving, syncing, uploading, and restoring data

You may rightfully conclude that caching is a painfully drawn out process. Fortunately, you can do it once and then either save your cache to your hard-drive or upload it to Firebase. _Note: since TumblrFox automatically adds new likes to your cache, it is a good idea to backup or sync your data every once and a while. In the future I hope this can be automated._

+ Save cache: the default option for backing up data is saving the cache to your file system. Once you click the "save cache" button, TumblrFox will begin assembling "TumblrData.csv" and will automatically download it upon completion. _Note: The file is not easily human readable unless you apply the deliminator ("Ꮂ"). Once saved, you can select this file by clicking "restore cache" and TumblrFox will begin parsing the file and on completion will add the stored data to your cache._

+ Sync cache: if you have the "save cache via firebase" option selected, TumblrFox will begin uploading posts that have not previously been synced to Firebase. This is a better option if your cache is less than 30,000 posts and you don't want to handle large backups. _Note: at the moment there is no way to delete your cache and feasibly someone with the TumblrFox firebase database link could download it. If syncing to Firebase is more reliable and preferable than saving a csv file than I will add authentication and security to cached databases._

+ Restore cache: clicking the "restore cache" button will either allow you to select your cache file on your hard drive for TumblrFox to parse or automatically begin downloading your cache and parsing it depending on your selected backup option.

+ Reset cache: clicking "reset cache" will nuke your cache. Sometimes this is necessary after breaking changes or updating. Use this as a last resort to dealing with bugs.

