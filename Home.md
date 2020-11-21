# Intro

Setting up a new machine is an exciting and rather exhaustive process. The document is not made to a concrete step by step guide which must be followed precisely. It's a roadmap, a guide, for a rather never ending process. Some new apps would appear, some old apps would loose support. On top of that, as any other guide, it's written by a person with a limited set of interests which could not intercept with your set of requirements (I'm a web developer, using JavaScript the absolute majority of time at the moment). So don't just follow along, I hope you'd find something interesting for yourself, but there's no need to install XYZ just because, or switch from tool N to tool M - in the end of the day it's about your comfort and mastery, tools are often secondary. At the very least this document should give you an understanding of what exists in the market, so you could google for a "XYZ alternative" later on, if you need it.

# First steps

The piece of code you're going to use the most no matter what kind of user you are is the operating system itself. Start with updating your system (be mindful of the major updates though, even from the large companies like Apple, they could be [buggy](https://9to5mac.com/2020/11/16/should-i-upgrade-to-big-sur-on-my-mac/))

Don't forget to invest some time to change a wallpaper to the one of your taste, maybe something motivational, maybe personal. You can use numerous sets of wallpapers, like [Unsplash](https://unsplash.com/wallpapers). Choose the theme. If you're multilingual - add extra keyboard languages. To help save screen space think of adjusting your dock:
* Make icons smaller;
* Remove unused icons;
* Consider moving the doc to the left/right or auto hide it. This could have a couple of benefits, the most important of which is - cleaner screen means less distractions. All the counters for notifications on top of the icons would deplete your attention.

Extra one to think of - screenshots location. By default it's Desktop, which could get cluttered quickly. Open a screenshot tool and change it (I've created a new directory for screenshots in the Documents).

Similarly, create a development directory in your home, to clone your dev projects to.

# Tools list

## Xcode Command Line Tools
In order to use general terminal commands we need to execute `xcode-select --install` in our terminal. It is a set of Apple provided tools.

## Homebrew
A package manager, allows installation (and further management) of many applications with a single command in terminal, instead of looking for installation executables or building applications from the source. [Homebrew](https://brew.sh/)

## Firefox and Chrome
At least for the developer tools experience install a couple of alternative browsers [Firefox](https://www.mozilla.org/en-US/firefox/new/) and [Chrome](https://www.google.com/chrome/). Both are great, but Firefox is developed by the non-profit organization Mozilla, actively protecting users privacy and internet freedoms. For me a better cause is the reason to make Firefox the default browser, while using Chrome to double check the written code and use Google services, like Hangouts or Gmail.

## Bitwarden
Now we'd need to login to some of the services so it's time for the password manager. This could be any password manager of your choice, I use free and open source [Bitwarden](https://bitwarden.com/). Being cross platform it could be used anywhere. The most important part is: don't use the same (or highly similar, i.e. `facebook2019`, `linkedin2020`) password everywhere, don't use weak passwords, don't write them on a piece of a sticky note - you're better than this.

## Authy
As an extra layer of security you can use two-factor authentication. Quite often it's also a requirement working with organizational repositories on github, or connecting to a corporate VPN. [Authy](https://authy.com) is one of the best apps to use, you can back up all the accounts and use the app on multiple platforms.

## Slack/Telegram/Instant Messenger 
Different organizations might use different apps and it's not entirely correct to call [Slack](https://slack.com/) just an instant messenger. But having password managers installed we can start installing applications which require authentication. I mention Slack just because lots of meetups or language/technology related groups exist in it. With [Telegram](https://telegram.org/) - it's just a highly versatile app for communication, which has great cross platform clients and general UX.

## Maccy
[Maccy](https://github.com/p0deje/Maccy) is an open source lightweight clipboard manager. Optimizes the process and backs you up when you accidentally overwrite the copy of something or need to do a routine work which requires a lot of Ctrl+C/Ctrl+V.

## Unarchiver
Working with files over internet you'd be getting a lot of compressed data, archived in different formats. [Unarchiver](https://theunarchiver.com/) supports a lot of them.

## VLC
Same as unarchiver, a tool to rule them all, but to open video/audio files and streams [VLC](https://www.videolan.org/vlc/index.html).