Welcome to the CATS wiki! This wiki will give you all the information you need to be able to use CATS to carry out your own projects. Several sections will guide you through the different aspects of CATS, so that you can have detailed information concerning all the tools available. This wiki will be updated regularly, but some elements may be missing or unclear, so do not hesitate to [contact](https://github.com/CATS-Project/CATS/wiki#contact) us if you have questions regarding any aspects of CATS.

# What is CATS?

CATS is a web interface hosted in the university of Lyon 2, in France. It is free to use, open, and accessible by anyone. Its goal is to provide a way for researchers from various domains to easily have access to Twitter's API to collect and analyze data for their own studies.

In the past few years, there has been a growing interest in the analysis of Twitter data for various purposes (marketing, medicine, social sciences, linguistics etc...). Accessing Twitter's API makes it possible for everyone to collect very specific corpora targeting a certain category of people, a certain region, or a certain language. As Twitter is a very popular social media, this represents a good way to have access to textual data from millions of users.

The problem with this method is that in order to have access to Twitter's API, and especially to collect a corpus with various filters (geolocation, keywords etc...), the programming knowledge required can be an obstacle to people who do not have that background. Moreover, we felt that the existing tools enabling to connect to Twitter's API were either not adapted to everyone, or too limited. Thus, the goal of CATS is to bridge that gap, and enable everyone to take advantage of this material, by providing an interface enabling to both collect, and analyze the tweets thanks to the ready-made tools that CATS provides.

The advantage of CATS is that everything is web-based, meaning that the only thing needed to use it is an Internet connection; the performance of your computer will not be a problem. The other advantage is that the interface is not fixed, and will evolve with time in order to provide new features that will suit a greater number of people. It will be regularly updated with the latest corpus analysis tools developed by the teams involved in the project. However, as nothing is perfect, CATS may not (yet) necessarily suit your needs, or may not enable you to do everything you would like to. Remember that it is just supposed to be a tool, and not an "all-in-one" solution. Thus, if you have questions regarding certain functions that you would like to see, feel free to [contact](https://github.com/CATS-Project/CATS/wiki#contact) us, as other people may be interested in it too, so the solution to your problem may be the solution to many people's problems. Again, the goal of CATS is to help as many researchers as possible, and raising questions or problems is the best way to improve it!

# How to connect to CATS?

The essence of CATS is to be easy to use (and it really is!), however there are certain steps you need to perform before actually being able to use it. Indeed, connecting to Twitter's API requires you to have specific credentials provided by Twitter. The goal of this section is first to teach you how to get those credentials. Then, there are two main ways you can use CATS: as what we call a "Lyon-2-hosted" interface or as a self-hosted interface. Each method has its own advantages and disadvantages, and you need to be aware of those before deciding which method you are going to use, and we will review them in this section as well. Finally, we will explain the different collection methods, and analysis tools at your disposal so that you can understand how to use CATS in the most appropriate way according to your own needs.

## Getting your Twitter OAuth and logging in to CATS 

Before using CATS to collect tweets through Twitter's API, you must be able to connect to it with specific access tokens with which you will be able to use OAuth. OAuth is an authentication protocol that allows users to approve application to act on their behalf without sharing their password (for more information concerning the exact way in which OAuth works, feel free to visit http://oauth.net/). 

So, to get your own access tokens, you first have to have a Twitter account. If you don't have a Twitter account, you can create one here: https://twitter.com/signup

Once you logged-in to your (newly created) Twitter account, the next thing you have to do is to create an application on the Twitter Developer Site at https://dev.twitter.com/apps. Once it is created, in your new application's options, you should see a tab called "Key and Access Tokens", on which you will see your "Consumer Key", your "Consumer Secret", your "Access Token", and "Access Token Secret"; these are the access tokens you will need to connect to Twitter's API with CATS. Keep them a secret, they should never be made publicly available.

Once you got your access tokens, you will be asked to enter them the first time you will log into CATS.

!!! SCREENSHOT NEEDED !!!

You only have to enter them once, they will be saved for the entire collection process. After entering your access tokens, you will have to enter the CATS credentials related to your CATS account. These are either provided by us if you're using the Lyon-2-hosted version of CATS, or by you if you're using the self-hosted. Once this is done, you're settled, and you can start using CATS to do cool things! ; )

!!! SCREENSHOT NEEDED !!!

## What kinds of CATS are there?

Now that you have your access tokens ready to use, you have to choose the kind of CATS you are going to use. As we mentioned earlier, there are at the moment two versions of CATS. One version which will be hosted by the servers of the university of Lyon 2, and one version which will be hosted by your own server. Why would you go through the trouble of hosting your own server running CATS you may ask? Because both versions of CATS do not have the same advantages, and both have some limitations that we will review in the next two sections. What you have to understand though, is that both versions of CATS will be using the same interface. In other words, if you want to go from a version of CATS hosted by Lyon to a version hosted by one of your own servers, there will be no learning curve, they will be both identical. What changes simply is the person/organization hosting the server running CATS, that's it, but we will come back to that in greater details in the next section.
 
### Lyon-2-hosted CATS

As mentioned above, this version of CATS will be hosted on our servers, meaning that you will connect to CATS from your personal computer, send your requests to our server, and then it will take care of the rest, without you having to worry about anything. You will be able to monitor the progress of your collection of tweets in real time, and do all the kinds of analyses you wish from your own computer, but taking advantage of the power of our servers. In other words, if for your analyses you would need to process hundreds of millions of tweets with a very old computer, it may take a very long time, so the advantage of this method is that since everything is taken care by the servers in Lyon, you will not be limited by the power of your computer. That is the main advantage of using the Lyon-2-hosted version of CATS, as you will not depend on the resources of your computer for the collection, and the analyses of your data. 

The problem with the Lyon-2-hosted version, on the other hand, is that the number of people collecting tweets thanks to CATS at the same time has to be limited in order for CATS to run optimally. Indeed, if many people use the Lyon 2 servers at the same time, the resources these servers will be able to allocate to each user will quickly become limited. This is why the Lyon-2-hosted CATS is not publicly accessible. In order to be able to use it, you first have to request a CATS login and password. This procedure will enable us to better monitor the number of people using CATS at the same time to ensure that the performances of our servers are constantly optimal. It will also facilitate the communication between us and CATS users, so that we can better guide them when using it. 

Thus, if you request access to our servers to use CATS when the maximum number of users currently using it is reached, you will have to wait for other users to stop collecting tweets with CATS before being able to use it yourself. For this reason, we will limit the time of collection through this method to thirty days in a row per user and per collection. This will enable everyone to have a chance to use CATS without having to wait too long.

**To request access to the Lyon-2-hosted CATS, please refer to the [contact](https://github.com/CATS-Project/CATS/wiki#contact) section of this wiki to get all the details you need to know.**

If you can't afford to wait a month (at most) to start using CATS, the alternative you have is to install it directly on your own computer, and use a self-hosted version of CATS.

### Self-hosted CATS

You also have the possibility to install CATS on your own computer in order to collect and analyze your corpora of tweets. This method has several advantages over the Lyon-2-hosted CATS. The first one is what we just explained. If the Lyon 2 servers are too busy, you have to wait for other users to stop using CATS to collect. If for some reason you cannot wait, you have the possibility of installing CATS directly on your computer, and use it as your personal server hosting CATS. Thus you will be able to start using it immediately, and you will be able to collect data for as long as you please, you will not be limited to thirty days only, as you are when using the Lyon 2 servers. The other advantage is that, as you will have access to the source codes of CATS, you will be able to modify everything as you please, and even create new functions for CATS. Should you do so, don't forget to make them available to everyone on the Github page by creating a fork, as your innovations may also benefit others.

The only potential drawback with this solution, is that your computer will be the server managing all the operations, and thus you will depend on its power to do everything, from the collection of tweets, to the analyses of your corpora. Thus, when collecting tweets, your self-hosted CATS will only collect while your computer is on and has access to the Internet, so you will have to let it run for as long as you want your collection to last. Of course, depending on the methodology you adopt for creating your corpus of tweets, you can shutdown your computer and stop the collection, but very often, people carrying out studies on Twitter want to have a corpus which is as representative as possible, and frequent interruptions during the collection process may not be an optimal way to reach this representativeness, but you decide what you want to do.
The same principle applies for the analyses you want to carry out with your self-hosted CATS; the time it will take for certain processes to run will be directly linked to the speed of your computer. For corpora of reasonable sizes of course, this will not be a problem, but when reaching several million tweets, an older computer may take a long time to process. It is not necessarily a problem, and not everyone will be concerned by this aspect, but we want to make sure that users are aware of the potential limits of both version of CATS.   

# Tweet collection dashboard

CATS is fairly easy to use, and we did our best to make it as user-friendly as possible. It should be obvious now, that the two main goals of CATS are to enable you to collect, and analyze tweets. This section is here to introduce you to the first of these two aspect of CATS. To make things clearer for the user, we divided CATS into two parts, that we call dashboards: a collection dashboard, and an analysis dashboard. This section will introduce you to the first one you will use: the collection dashboard.

Collecting tweets is obviously the first thing you have to do before being able to carry out a Twitter study of any kind, and there are different ways of doing it with CATS. This section will present the different parameters you can, and have to take into account when collecting a corpus. The screenshot below shows what the collection dashboard looks like:

![](https://github.com/cipriantruica/CATS/blob/master/screenshots/tweet-collection-dashboard.png)

On this dashboard, you can either choose to collect a new corpus or select a corpus collected previously. Each CATS user will be allocated their personal credentials giving access to a private account. Thus, the different corpora that you will collect with CATS will be accessible by no one else but you. 

## Duration

Each corpus collection has to have a limited duration that you must specify in this field. It is up to you to decide what the collection time, in days, should be. Note that if you are using a Lyon-2-hosted CATS, the collection time will be limited to a maximum of 30 days in a row per collection in order to allow everyone to have a chance to use it, as mentioned earlier. If you are using a self-hosted version of CATS however, you will be free to collect for as long as you please. Note that specifying a duration for your collection is mandatory.

## Language

No matter which collection filter you will choose (see below), you have the possibility to only keep the tweets which are in a specific language. This feature may be interesting if you want to isolate one category of speakers in a specific region for example (e.g. Spanish speakers in the US). Thus, if you collect tweets from the US with the location filter, and specify that you only want tweets detected as being in Spanish, you will only collect those tweets. You also have the possibility to only select a language filter, which will result in CATS only collecting tweets considered as being in the language you specified, no matter who tweeted them, or where they were tweeted from.

To assign a specific language to a tweet, CATS uses the language detection system used by Twitter, to have more information regarding the way it works, see: https://dev.twitter.com/streaming/overview/request-parameters#language

IMPORTANT: One drawback with the language filter is that the quality of the text mining tools that you may apply to your corpus with the Tweet analysis dashboard may vary according to the language of your tweets. Indeed, most of these tools work better with English or French tweets, and are less efficient with other languages. This is due to the way these tools work. For example, many of these tools first need to lemmatize a corpus, and because of the morphology and grammatical rules of certain languages, some lemmatizers will work more or less efficiently. Thus, if you choose to collect tweets in a language other than English or French, you have to be careful with the interpretations that you will draw if you use the CATS Tweets analysis dashboard, as the results may not be as relevant as they would be with English or French.

# Collection filters

Once a duration is chosen, you have to select the filter you want to apply to your collection of tweets. This section will review the different filters available to you. The choice of filter will depend on the way you want to collect your corpus, and it is up to you to decide. For example, you may want to only collect tweets from a specific region, no matter the content of those tweets. Or you may want to collect tweets containing certain words which are key to your research. Finally, you may also want to focus on specific Twitter users, and collect all the tweets that these users tweeted. 

Note that to start the collection process, you can only apply ONE of those filters. Thus, you cannot collect tweets from a specific region AND containing specific words for example. What you can do however, if you absolutely need to combine those two (or more) aspects, is collect all the tweets from the region which is of interest to you, and then, when using the analysis dashboard, isolate only the tweets containing the words you are interested in. Check the section on the [Tweet analysis dashboard](https://github.com/CATS-Project/CATS/wiki#tweet-analysis-dashboard) to have more information on how to filter your corpus, or do not hesitate to [contact](https://github.com/CATS-Project/CATS/wiki#contact) us if you are unsure of the methodology to adopt to combine several parameters in the most efficient way.

## Keyword filter

As mentioned before, the keyword filter enables to collect in real time tweets containing at least one, or more words present in the list of words you enter in this field. Two operators are available for the keyword filter: the AND operator, and the OR operator. The AND operator is represented with a space, and the OR operator is represented with a ",". So, if you enter "cat cheese Elvis" in your list of keywords, CATS will collect all the tweets containing "cat" and "cheese" and "Elvis" in the same tweet (and yes, we're sure that it's very common!). On the other hand, if you enter "cat,cheese,Elvis" in the keyword field, CATS will collect all the tweets containing either "cat", or "cheese", or "Elvis". It is also possible to combine both operators, and thus if you enter "cat cheese Elvis,moustache", CATS will collect all the tweets containing "cat" and "cheese" and "Elvis", as well as the tweets containing "moustache". In this case the OR operator (",") serves as a delimitation between the two kinds of tweets that you wish to collect: the ones containing all three words "cat", "cheese" and "Elvis", and the tweets simply containing the word "moustache". 

Note that CATS in case insensitive, so here you would also collect the tweets containing "elvis".

Also note that this filter will collect tweets matching your query as they are tweeted. In other words, CATS will collect tweets tweeted AFTER the beginning of your collection. Tweets collected using this filter will be collected in real time, and you will not be able to collect tweets which have been tweeted BEFORE the beginning of the collection process. 

This keyword collection filter only focuses on the content of the tweets themselves, and does not take into account other parameters like the location, or the user tweeting this. But again, if you want to apply other filters to this collection, you still have the possibility to do it with the Tweet analysis dashboard, after the collection process. 

## Location filter

This filter enables you to only collect geolocated tweets which fall within an area of your choice. This collection method is very interesting if you want to focus on users from a specific region/country. In order for CATS to determine this region, you have to give a comma-separated list of longitude,latitude pairs specifying a set of bounding boxes to filter tweets by, the southwest corner of the bounding box coming first. Only geolocated tweets falling within the requested bounding boxes will be collected by CATS. In other words, you have to enter two sets of coordinates representing the southwestern and northeastern angles of a square which would determine the region you are interested in. For example, the set of coordinates "-122.75,36.8,-121.75,37.8" would match the San Francisco area; "-122.75" being the longitude coordinates of the south-west angle of the bounding box, "36.8" being the latitude of that very angle, and "121.75" and "37.8" being respectively the longitude and latitude of the north-east angle of the bounding box.

To help you determine the bounding boxes of the areas which are relevant to you, there are several online tools available, but Google Maps also provides the longitude and latitude information you need: https://www.google.com/maps/

Left-clicking once anywhere on the map will display the coordinates of that point at the bottom of the screen. However, note that the first value displayed corresponds to the latitude, and the second one is the longitude, so be careful when entering those coordinates in CATS, as the first one you have to give for each pair is the longitude. Also, do not forget that the southwest corner of your bounding box has to come first.

## User filter

This filter enables you to collect all the tweets from specific users. To do that, you have to enter a list of Twitter IDs corresponding to the Twitter users you are interested in. Each Twitter user is associated to a unique ID, which is represented by a list of numbers. This ID is not openly displayed on one's Twitter profile, but is easy to retrieve with this online application: http://tweeterid.com/

To get the ID associated to a user thanks to this application, simply enter the username you are interested in, and press "convert". Note that the Twitter username is the name preceded by the "@" symbol. Thus, if you want to retrieve the Twitter ID of the user @tomselleck, enter @tomselleck, and click on "convert" to obtain the ID of that user.

Once you have the list of all the user IDs you want to collect tweets from, enter them separated by a comma in the user filter field in CATS.

This collection method will thus enable you to collect all the tweets from the users whose IDs you mentioned. Note that retweets from other users will also be collected. Indeed, a tweet from someone retweeting one of the users you mentioned will be collected as well. This detail is important, because this can potentially make your corpus grow very fast if you focus on public figures who are likely to be retweeted a lot. 

The user filter, as the other filters, will only enable you to collect tweets tweeted after the beginning of the collection, and not before.

# Tweet analysis dashboard

After collecting some tweets, the next thing you will (probably) want to do is analyze those tweets. CATS can also help you do that. The goal of this section will be to present the different analysis tools featured in CATS. Some of them are relatively standard, but others are more specific, so a review of all these tools will explain how they work, and how to use them, so that users know exactly what method can best fit their needs, as well as the limitations of some of them. Whether you want to use the various analysis tools provided by CATS or not, this section will also explain how to download your corpus in a CSV file, so that you can analyze it with your own tools. As with other sections, this one will be updated regularly as new features are implemented in CATS. Our goal is to add new functions with time, in order to regularly provide new tools enabling people to analyze various aspects of their corpora.

Once you start collecting tweets with CATS, you will be able to analyze your corpus in real time. Well, you will _almost_ be able to analyze your corpus in real time... CATS will be updated with the latest composition of the corpus you are collecting everyday at midnight, meaning that you will have to wait a few hours after the very beginning of the collection to be able to play around with the Tweet analysis dashboard.

All along this section, several screenshots will show what each part of the analysis dashboard look like to make it easier for the reader to understand how CATS works.

## Corpus filtering

Once some tweets are collected, it is possible to analyze them in the analysis dashboard, even before the end of the collection process. However, remember that the data will be updated once per day, at midnight, so don't worry if you can't see any evolution in your corpus during the first day.

Because you don't necessarily want to analyze your whole corpus at once, CATS gives you the possibility to filter your corpora according to the date at which tweets were published, or according to keywords. As shown in the screenshot below, corpus filtering is the first option you have in the analysis dashboard:

!!! SCREENSHOT NEEDED !!!

The number displayed below the "download tweets" box represents the number of tweets currently filtered. If no filter is applied, the number displayed will correspond to the total number of tweets in your corpus. Once a date, or keyword filter is entered, pressing the "filter tweets" button will enable you to only focus on the tweets matching this filter. So, entering "2015-04-06 2015-04-13" in the date filter for example, will only keep the tweets emitted between those two dates, and entering "chocolate" will only keep the tweets containing the word "chocolate". 

These filters enable you to isolate a certain category of tweets on which you want to apply the other tools available in the analysis dashboard. Thus when only filtering the tweets containing the word "chocolate" for example, the corpus browsing and corpus mining tools described later will only apply to those tweets. When applying a filter of any kind, the number below the "download tweets" box will change, to indicate the number of tweets matching the filter applied. If nothing matches your filter, "no match" will be displayed.

Note that when filtering by keyword, only an OR operator applies if you enter a list of more than one keyword. This means that if you enter "bread,cheese,bacon" in your keyword filter, CATS will keep the tweets containing "bread", or "cheese", or "bacon". Incidentally, you will also have the tweets containing "bread" and "cheese" and/or "bacon" for example, but you cannot directly filter only the tweets containing "bread" and "cheese". However, if you want to isolate tweets containing words co-occurring in the same tweet, you can use the "[tweet browsing](https://github.com/CATS-Project/CATS/wiki#tweets)" tool also available in the analysis dashboard, as this tool only features an AND operator.

## Tweets and their meta-data... Meta what ?

Before reviewing the different analytic tools present in the analysis dashboard, it is important to know that when collecting tweets, various information, called meta-data, are stored along with the content of the tweets themselves. Actually, among all the meta data collected, the content of the tweet itself only represents a small proportion of all that is collected. Then, information such as the date of publication of the tweet, username of the author, description the user provided, etc, is available. To have a description of all the possible meta-data stored along with each tweet, feel free to visit: https://dev.twitter.com/overview/api/users

Depending on the preferences of each Twitter user, not all kinds of meta-data will be available. Thus, if a Twitter user decided to disable the geolocation, this information will not appear in your corpus.

These meta-data will be accessible by CATS users, either through the analysis dashboard itself, or when downloading tweets in a CSV file thanks to the function of the same name. This will enable you to analyze your corpora, and sub-corpora with tools other than CATS. Indeed, **the "download tweets" option will download the part of your corpus which has been filtered with the "corpus filtering" option**, enabling you to easily organize your different sub-corpora in separate files to better search or analyze them. 

In order for these CSV files to be more concise and readable, not all meta-data will be displayed by default. Thus, only the meta-data concerning the name of the user, their screen name, their description, the content of the tweet, the date, geolocation and the language will be displayed by default in the CSV files you download. In order to have access to the other meta-data, which we call the "advanced meta-data", users will have to manually choose to download them thanks to the "advanced meta-data" box. By doing that, you will download the entire list of meta-data (there are loads of them, be warned!) associated to all the tweets corresponding to the filter currently applied by the "corpus filtering" tool.

## Corpus browsing

The corpus browsing tools enable you to... Well, to browse your corpus ("No, really?!"). This section features two distinct tools which will help you better understand the composition of your corpus, as well as give you an opportunity to visualize your corpus and sub-corpora before downloading them.

### Vocabulary

The vocabulary tool lets you see the set of all the terms present in the (sub)corpus currently filtered by the "corpus filtering tool", weighted by their frequency. Two options are proposed: you can either visualize the vocabulary, or download it in a CSV file. Before getting in greater details about those two options, it has to be made explicit that the vocabulary tool assigns a score to each term present in the corpus. This score is called an IDF (Inverse Document Frequency). To sum up, this score reflects how peculiar each word is inside a given corpus. In other words, the IDF scores helps you determine which words are relevant inside each corpus you will filter. 

!!! MORE DETAILED DESCRIPTION OF THE IDF SCORE NEEDED !!!

Thus when visualizing the vocabulary, it will appear as a word cloud DESCRIBE HOW THE VOCABULARY IS ORGANIZED INSIDE THE WORD CLOUD (COLOR? SIZE?).

Note that the word cloud is interactive, and you have the possibility to click on a word, to be redirected to the tweet browsing tool, so that you can see all the tweets containing this word in context (see below).

Of course, it is also possible to download the vocabulary in a CSV file in which you will also have the IDF score of each term.

### Tweets

The tweet browsing tool functions in a similar way as the "corpus filtering" tool, except that in addition to filtering the corpus (already filtered by the "corpus filtering" tool or not) thanks to the terms you provided, the browsing tool allows you to visualize the selection of tweets:

!!! SCREENSHOT NEEDED !!!

Four meta-data are provided by the visualization tool: the IDs of the authors of the different tweets matching your query, the date at which the tweet was emitted, the content of the tweet, and the IDF score of !!! THE IDF SCORE OF WHAT, THE TWEET OR THE WORDS USED FOR THE QUERY? !!!

Also, note that when browsing tweets, if the query consists of a single term, it matches all the tweets containing this term, and if the query consists of several terms, it matches all the tweets in which these terms co-occur. In other words, contrary to the "corpus filtering" tool, the tweets browser only applies an AND operator. So, if your query is composed of "batman trampoline", the tweet browser will only display tweets containing both "batman" AND "trampoline" (which, we're sure, is very frequent too!). Thus, the "corpus filtering" and "tweet browsing" functions are complementary and should enable you to filter your corpora as accurately as you want, at least in terms of the vocabulary itself.

The visualization is also very useful merely as a tool enabling you to take a quick look at your corpus. Indeed, depending on the size of your corpus, downloading can take time, or may you may not want to start storing many different files on your computer, just to realize that your corpus does not correspond to what you expected. The visualization tool can be a way to take a first look at the content of your corpus, or to check whether you collected the data that you need for your study or not. If not, you can delete this corpus, and start collecting a new one immediately without having to download it first.

Once you know that this (sub)corpus suits your needs, you can use the "download" button to get a CSV file with the tweets you filtered, as well a the meta-data displayed through the visualization tool.

## Corpus Mining

This section will introduce you to the corpus mining tools provided by CATS. These tools can be considered as more advanced mining techniques which will enable you to analyze your corpora in different ways, presented below.

### Named-entity recognition

### Topic modeling

### Latent Dirichlet Allocation (LDA)

### Latent Semantic Analysis (LSA)

### Event detection and tracking

In order to analyze the impact that real world events may have on Twitter discussions, CATS provides an event-detection tool enabling to study specific reactions on Twitter triggered by the most influential of these real world events (e.g. the broadcast of a popular TV show, a political event etc...) for users. In other words, event detection highlights discussions intensively focusing on the same topic in a limited time interval. We use Mention-Anomaly-Based Event Detection (MABED), a statistical method proposed by Guille & Favre (2015, 2014) for the detection of significant events from tweets. CATS thus describes each event it detects with a set of words, a time interval and a score that reflects the magnitude of impact of the event over users.

!!! SCREENSHOT NEEDED !!!

The only thing you have to do is give a number of events that you wish CATS to return, and you will be able to "browse" the events, or "download" them. Browsing them will enable you to visualize the time interval during which they were detected. This time interval starts when Twitter users begin actively talking about the event, and ends when this event stops being actively discussed, as shown below:

!!! SCREENSHOT NEEDED !!!

The second information provided by CATS when detecting events is the different topics dealt with inside each event, as you can see on the screenshot above. In fact, these topics are what will enable you to understand what is the center of the attention of Twitter users in this event, as events are never described in one word. For CATS, an event is simply a accumulation of tweets from different users dealing with recurring topics in a short time interval, so the topics reported by CATS are the main topics present in the detected event, and it is up to CATS users to determine what the actual topic was. For some of them, it is pretty straightforward, especially for events linked with sports or TV shows, but for some others it may not be as easy. One current problem with this method is the interference of spam accounts. Indeed, spams accounts on Twitter, which will automatically tweet hundreds of times per day about the same topic to advertize about some product, or simply to attract attention of potential followers, may be considered as specific events by CATS, and may thus be present in your lists of events. However, it is fairly easy to spot them, as when clicking on an event to see the list of tweets related to that very event you will see that these tweets are either all the same, or do not make sense. Also, seeing that in the same event, one single user tweeted many times in a very limited amount of time is probably the sign that this user is actually a spam account.

The other option you have with MABED in CATS, apart from visualizing the events, is to download a CSV file containing the list of events, with their time intervals and associated topics.

# How CATS works

## CATS and Twitter's API

# Want to contribute to CATS ?

# Want to report an issue ?

If you experience a bug with CATS, or feel like a new feature could be added to the interface, feel free to post it in the "Issues" section, on the right hand side of this wiki. Before submitting the issue, try to see if you can reproduce it. When submitting the issue, be as descriptive as possible of the bug, as the more accurate you will be, the better we will be able to spot and fix it. Please only use the "Issues" section to report bugs, problems, or new features that you feel could be useful to many people. Do not use this section to ask questions. If you have any question, or if you would like to know more about any feature of CATS, please [contact](https://github.com/CATS-Project/CATS/wiki#contact) us and ask your question directly.

# Contact

Whether you want to request access to CATS, or if you have any question regarding the interface (including aspects of the wiki which would seem unclear), feel free to contact us at:

cats.team@mail.com

If you experience a problem using CATS, or if you want to report a bug of any kind, please use the "issue" function provided in Github, and be as specific as possible, so that we can spot the problem and fix it as soon as possible.

As mentioned earlier in this wiki (see the [Lyon-2-hosted CATS](https://github.com/CATS-Project/CATS/wiki#lyon-2-hosted-cats)), CATS is open-source and free to use, but if you want to collect tweets using our own server, you will have to contact us in order to get your own credentials. Without these credentials, you will not be able to identify on our servers.
Thus, if you want to request your own credentials, please contact us using the email address provided above, and give us a brief description of your project (i.e. why you need CATS), your name and affiliation, and we will come back to you as soon as possible to give you the necessary credentials. In case our servers are too busy (if too many people use CATS at the same time to collect tweets), we will tell you how long you would have to wait before being able to start your own collection, so that you can switch to a [Self-hosted](https://github.com/CATS-Project/CATS/wiki#self-hosted-cats) version of CATS if you can't wait before using it. 

Also, feel free to contact us to submit ideas concerning new CATS functions you would like to see, if you think that they could benefit other people, we will also come back to you to tell you whether it is possible or not. 

You can also simply contact us to tell us how much you (dis)like CATS, especially if you think it is not adapted for you and why (as long as it is constructive), it can be one great way to learn from users in order to make CATS better. But of course, telling us why you think CATS is great is always appreciated! 
=^.^= 

# Terms of use and privacy

# References

Guille, A., & Favre, C. (2014). Mention-anomaly-based event detection and tracking in Twitter. In Proceedings of the ieee/acm international conference on advances in social network analysis and mining (p. 375-382).

Guille, A., & Favre, C. (2015). Event detection, tracking and visualization in Twitter: a mention anomaly based approach. Social Network Analysis and Mining, 5(1), 1-18.

# Publications

In this section, we will keep an up-to-date list of all the studies using CATS, so that users can easily be pointed to relevant work, and have an idea of what it is possible to do with CATS. If you are aware of studies which are not listed here, or are yourself a user of CATS in a study that you published, please [contact](https://github.com/CATS-Project/CATS/wiki#contact) us so that we can update this list.

M. Gauthier, A. Guille, A. Deseille, and F. Rico. 2015. "Text Mining and Twitter to Analyze British Swearing Habits". In Proceedings of the 1st International Conference on Twitter for Research.
https://www.academia.edu/13924468/Text_Mining_and_Twitter_to_Analyze_British_Swearing_Habits





