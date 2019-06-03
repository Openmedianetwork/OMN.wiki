> _**Update:**_
>
> The "ethical" bot server is up and running.
>
> Please give constructive feedback if you're interested.

Looking like #OMN will be running a (BOT) sever to feed radical media onto the #openweb 

We already run a LINKING sever to run side bar linking for sites who wont them http://omn.openworlds.info

## Ethics

I don't mean the badbots https://en.wikipedia.org/wiki/Botnet

I do mean taking good stuff that is not widely linked on the #openweb as the producers put all there effect into the #closedweb through pushing good stuff only on the #dotcons

I need feedback and ideas for how to run (BOTS) in a ethical way.

The accounts should be free for the CC content owner to take over and run themselves if they like.

**Q.** How much content flow is to much?

**Q.** Pushing out linking to copyright content? Best practice on this?

More...?

## Practice

**Q.** what is a good way to AUTO add this good stuff to the wider #openweb?

* https://github.com/blind-coder/rsstootalizer
* http://gitlab.com/chaica/feed2toot

  Seem to be two main/best options - _proceeding with RSSTootalizer for initial setup_

**Q.** what can we avoid to have bad outcomes in this?

***

## Bots to create:
_(strikethrough each url once implemented)_

Sample text to use for bot users:
"An unofficial (bot) posting content from <user>"

You can create RSS feeds on the #dotcons with this service https://zapier.com/app/editor/34715800/nodes/34715803/fields

### Activism Instance:

* Corporate Watch
  * ~~http://www.corporatewatch.org/feed/~~
* Counterfire Home Page
  * ~~http://www.counterfire.org/index.php?format=feed&amp;type=rss~~
* subMedia.tv
  * ~~https://sub.media/feed/?post_type=video~~
  * ~~(http://submedia.tv/stimulator/feed/ - OLD URL?)~~
* visionOnTV
  * Globalviews
    * ~~https://www.youtube.com/feeds/videos.xml?playlist_id=PLTGrPEmtUkeOBvHGGIZRcoaOdhRS3SHzQ~~
  * friendlyfire
    * https://www.youtube.com/feeds/videos.xml?playlist_id=PLTGrPEmtUkeNyloTx-lgRJzliGeZVoV3_
    * ^ **Dead link - does this also belong to visionontv?**
  * plugandplay
    * ~~https://www.youtube.com/feeds/videos.xml?playlist_id=PLTGrPEmtUkeNKMiIcWV_bjNZgC8WoG63u~~
    * ~~_**wait until rate-limiting is implemented**_~~
  * grassroots
    * ~~https://www.youtube.com/feeds/videos.xml?playlist_id=PLTGrPEmtUkeNLct6PPTSalr-BCVTsT_TV~~
  * headmix
    * ~~https://www.youtube.com/feeds/videos.xml?playlist_id=PLTGrPEmtUkeP2aBb2kSqOa-xZ9E8goDKf~~
* ReelNews
  * ~~https://reelnews.co.uk/feed/~~
  * ~~https://www.youtube.com/feeds/videos.xml?channel_id=UCKscOBI2Eo5b_R_UbSd799A~~
  * ^ **currently not using the youtube feed (same links, different format)**
* Earth First! Journal
  * ~~https://earthfirstjournal.org/newswire/feed/~~
* MULE
  * http://manchestermule.com/feed
  * ^ **No news since 2015!**
* DoubleDown
  * https://www.doubledown.news
  * hosted on squarespace - use '?format=rss' at the end of url to get feed
    * i.e. https://www.doubledown.news/watch?format=rss

### Campaign Instance:
* Novaramedia
  * ~~http://novaramedia.com/feed/~~
* Open Rights Group
  * ~~https://www.openrightsgroup.org/feed.rss~~
* Real Media - The News You Don't See
  * ~~http://realmedia.press/author/realmediarealnews/feed/~~
* New Internationalist
  * ~~https://newint.org/rss.xml~~
* Red Pepper
  * ~~https://www.redpepper.org.uk/feed~~
* The Bristol Cable
  * ~~http://thebristolcable.org/feed/~~
* tabitha troughton
  * _this is a protected wordpress so not likely we can access the feed_
  * http://tabithatroughton.wordpress.com/feed/
* MayDay Rooms
  * currently looking at making a feed from their events (which are future-dated)
    * not sure how this will work out, but probably fine
  * ~~http://maydayrooms.org/event/feed/~~
* visionOntv
  * ~~https://www.youtube.com/feeds/videos.xml?playlist_id=PLTGrPEmtUkePSHESG5nLiRXOvQas3ZEy9~~
* Welfare Weekly
  * ~~https://welfareweekly.com/feed/~~
* The Real News Network
  * ~~https://therealnews.com/feed/feed1/~~
* STRIKE!
  * http://www.strikemag.org/feed/
  * ^ URL BROKEN :(
* Democracy Now! Video
  * ~~https://www.democracynow.org/democracynow.rss~~
  * http://www.democracynow.org/podcast-video.xml
  * ^ not sure yet if should use the above video podcast as well or instead of the straight rss

**Setting up a bot:**

* Create a account with the user-name (domain)@visionon.tv this is a catch all so I can click on the confirm link, chase me up if I don't spot it.

* Login, fill in bio and add image from organization website "an unofficial (bot) account posting content from LINK TO SITE" then maybe a line about the project a link to this document would be good.

* Be logged into the new account on mastodon and run http://54.38.32.115/ and login with the name of the instances
  * Do not have any trailing '/' at the end of the url (this is just for consistency until backend code takes care of it). 

  * Use '- {Title} {Link}\n\n' for the bot filter

  * Use '#omn #_[bot-username]_' for the digest signature

  * Default set up to use digest feature, with max 5 posts per toot

