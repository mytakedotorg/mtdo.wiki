# Executive Summary

We are completely unable to have a conversation across the political aisle, because we can't agree on any of the ground realities.  There are lots of organizations trying to mediate this by bringing "better" or "unbiased" facts, but we are all, on both sides of the aisle, convinced that the other side is lying, and confirmation bias is a powerful force.


Rather than tackling polarization head on, we'd like to try reframing the problem.  There are still a few facts that we agree on - the text of the constitution, the full unedited presidential debates going back to Carter, maybe a few other things.  We want to make a Medium clone in which the only items you can link to are these undisputed, unbiased facts.  A couple sentences, a clip from a debate, a couple sentences, a chunk of the constitution.  The final artifact that an author would produce is essentially a tweetstorm / facebook essay, but with more evidence.  There are opportunities in the design of the editor to help the author find evidence - snazzy timelines, browse speeches by person, etc.  Put some undisputed truths in front of the author, and let them focus on just thinking.

If we are able to build an engaging authoring experience, then we also have an opportunity to build an engaging reading experience in which all of the content is based on evidence that the reader trusts.

# The problem

![The difference between a fact and a Fact.](https://github.com/nedtwigg/mytake/blob/master/_imgs/bias_overlap.png?raw=true)

There will always be disagreement about "What should we do next?"  But as partisans have tried to build the case for why theirs is the path forward, we have reached a point where we disagree even about the physical reality of our present moment.  There are lots of facts, but very few Facts.

One of the few Facts we do have is that the common ground between the parties is too small.  Traditionally we've built our foundation of Facts with mainstream journalism, but there is no mainstream anymore - it has cleaved into two mainstreams.

One approach to referee these two mainstreams is to inject Facts from a "neutral zone" - an organization will claim that it is not red or blue, and so its facts should be Facts - Politifact, Grasswire, etc.  Another approach is to mix the red and blue facts up (e.g. mix partisan facebook feeds), and hope that we lose track of our beliefs and muddle our way into agreement.

Attempts to mediate the Fact zone have not be effective thus far.  And why would they be?  The diagram at the top is a lie.  Our psychological reality right now is this:

![My facts are better than yours, and we don't agree on anything.](https://github.com/nedtwigg/mytake/blob/master/_imgs/no_overlap.png?raw=true)

Even if you remove the color from a fact by delivering it to me in a jumbled newsfeed or a "neutral" arbiter, confirmation bias dooms me to quickly decide whether it is a Fact or a fact based on whether it is mine or theirs.  And because my apriori has such a tiny overlap, I can also infer the color of the fact right away.  At this point, it is impossible for any evidence introduced by "the media" to become a Fact - they are all doomed to be facts.

***

The most persuasive thing is a story told by a person you trust on that topic.  If you have the same taste as me in beer but not in politics, then I'll take your beer recommendations but ignore your political recommendations.

How can we take friends in life who disagree in politics, and help them build trust with each other on specific issues?  The same way we built trust in our shared taste in beer - physical evidence.  I put the beer in my mouth, tasted it with my own tastebuds, and found that I shared your opinion.  Our political discourse needs a way for friends to use physical evidence to build trust on political topics.

# We're going to build

## A shared foundation of facts...

The first thing we need to establish is a "foundation" of shared facts – press conferences, debates, interviews, speeches, the raw text of laws.  It is critical that the facts in this "foundation" are indisputably accurate and unbiased.  When in doubt, leave it out.

## ...woven by an engaged citizen into a compelling narrative...

The primary ways that engaged citizens publish their views are tweet storms and facebook walls of text, with a few power users using Medium to do longer-form articles.  Twitter is too short to capture the complexity of the issues we face, Facebook makes it impossible to support a statement with multiple video sources, and Medium's focus on text is less engaging than something based more on video.  mytake.org allows authors to write a few sentences of text, then a short video clip, then a few sentences, then another video clip, etc.

## ...which a casual reader can easily verify for themselves.

On our site, authors can only post links to urls within the established foundation of shared facts.  By having a radically transparent and conservative foundation of facts, we can earn readers' trust that the citations they see are accurate.  Because the foundation of facts will contain only complete sources, no cuts, the reader will always be able to see for themselves whether a quote or fact was cherry-picked or taken out of context.

# Discouraging memes to leave space for original thought

Currently, most individuals' opinion on an issue is determined more by their party than by their own feelings.  We want to build a platform which makes it hard for groupthink to start, so that the experience, moral fiber, and reasoning of each individual can come through.  One of the challenges here is that just agreeing on the name for a topic is disputed – "islamic terrorism" vs "radical jihad", "pro-life" vs "pro-choice".  Any kind of user tagging system will separate these groups immediately.

To address this, an article will be identified only by its content.  No hashtags, no keywords.  By discouraging viral memes, we leave more space for original thought and analysis.  You can leave feedback on an article with thumbs up and thumbs down, that's it.  Discussion will be hidden until you open it, and article authors will have full control over moderating their discussion sections.

As the corpus of content grows, users will naturally segregate themselves ideologically.  Conservatives will share articles in their social network, liberals in their social network, etc.  Rather than relying on user tagging, we will use cluster analysis to identify groups which agree with each other.  After reading an article, the site will then suggest articles on the same topic written by people from different groups than the author of the original article.

# Agreeing on a limited foundation of facts

This is the hardest part of the whole experiment.  By excluding statistics and peer-reviewed studies from our site, we severely limit the scope of which issues can be discussed.  The goal of our site is not to discuss every political topic – the goal is to discuss whatever can be discussed using the limited set of mutually-trusted evidence.  We can safely expand the foundation only to the limits of mutual trust.

Depending on user feedback, we could introduce an "expanded foundation" later, which could include peer-reviewed studies, shaky eyewitness footage, etc.  We could use visual cues such as a sloppy font to indicate that an article relies on facts outside of the core.  It will be very important to conduct this expansion gradually, transparently, and experimentally (if at all), being sure to rapidly exterminate the experiment if we begin to sacrifice our core goal. 

In the long term, it would be great if we could help fund local journalism.  It would be critical that such journalism would be limited to fact-finding, leaving the analysis to ordinary citizens.  I don't see a path to that right now, but we should keep it on our radar.

Notably absent from the foundation of facts is "the media".  A huge amount of political discussion centers around the discussion itself.  Our site's goal is to let individuals express their opinions on policy directly – full stop.

# Transparency 

In order to accomplish our goal, we must be verifiably neutral.  We must never ask a user to take our word for anything – they need to be capable of quickly verifying all of our claims themselves.
That means several things:

## Open finance

Every transaction we make must be public.  We'll need donations to start, but over time we should try to become advertising-supported.  To help ensure that the people working on our site are in-tune with the broader American public, we will pay only one salary rate – the US median income ($55,775 in 2015).  All financial documents, including bank statements, will be published in public.

## Open source

Our code must be open source, probably GPL.  Our primary mission is running the website itself, but if anyone wants to fork it and build their own community, they must be free to do so.  A key feature – curation of the "Read Next" suggestions – will be hotly contested.  It is important that the algorithm be completely transparent, especially the decision making which will go into the design of the algorithm.

## Open data

As mentioned above, the "Read Next" algorithm will be hotly contested.  It will be impossible to analyze its design without also having all source data.  That requires that our "user privacy policy" be essentially "none".  We cannot provide transparency and privacy at the same time, and we choose transparency.

## Open motivation

The people who build our site will obviously have political opinions.  Pretending that they don't would not be transparent.  Dogfooding is a valuable process which we want to take advantage of.  Rather than pretend that we don't have an opinion, we need to maintain a diverse team with varying opinions who want to help build this DMZ.
