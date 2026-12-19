---
layout: page
title: "Europe opened its internal borders. Did friendships follow?"
description: "Facebook friendships show which of Europe's borders people really cross, and how language, migration and history still shape who Europeans know."
date: 2026-12-19
category: Explorations
outlet:
tags: [Europe, borders, social networks, Meta data]
img: assets/stories/europe_borders/3_border_map.png
---

<p class="story-meta">By Timur Naushirvanov · 19 December 2026</p>

On 1 January 2025, [passport checks ended](https://www.euronews.com/2025/01/01/travel-freely-citizens-of-romania-and-bulgaria-celebrate-as-europes-borders-are-opened-to-) on the bridge over the Danube between Ruse, in Bulgaria, and Giurgiu, in Romania. The two countries had joined the European Union on the same day 18 years earlier. Now they were [inside Schengen together](https://home-affairs.ec.europa.eu/news/bulgaria-and-romania-join-schengen-area-2025-01-03_en) too.

Removing borders between its members is one of the EU's great achievements, and today most of the continent can be crossed without showing a passport. But a border you can cross is not the same as a border people do cross. Using Meta's [Social Connectedness Index](https://ai.meta.com/ai-for-good/datasets/social-connectedness-index/), which measures how likely two Facebook users in different places are to be friends, I look at whether borders still shape who Europeans know, and whether the continent's history can still be read in the ties that cross them.

The bridge at Ruse turns out to be a good place to start. The border it crosses is one of the hardest in Europe.

## Which countries are closest to each other?

First, which European countries are most connected to each other? Neighbours often look close, simply because they are near, and some countries have many friends abroad in general. So I ask a narrower question: which pairs of countries have more friendships than their distance, and each country's general level of connection, would predict?

The chart shows the 25 pairs furthest above that prediction. Bosnia and Slovenia come first, with 34 times the expected number of friendships.

<figure class="story-figure">
<img class="img-fluid" loading="lazy" src="{{ '/assets/stories/europe_borders/1_country_pairs.png' | relative_url }}" alt="The 25 pairs of European countries with the most friendships relative to what distance predicts"/>
<figcaption><sub><b>Figure 1.</b> The 25 pairs of countries with the most friendships, compared with what distance and each country's general connectedness predict. Data: Meta Social Connectedness Index, January 2026.</sub></figcaption>
</figure>

Two things stand out. The first is shared history. Nine of the 25 pairs once belonged to the same state: seven come from the former Yugoslavia, plus Czechia and Slovakia, and Denmark and Iceland, which shared a crown until 1944. The second is language: Greece and Cyprus, Albania and Kosovo.

But most of the list is neither, and some of it is surprising. Luxembourg and Portugal, 1,600 kilometres apart, are second in Europe. Switzerland and Kosovo, Ireland and Moldova, Spain and Romania are all there too.

The reader may have guessed the answer already: migration. About one resident of Luxembourg in ten was born in Portugal. [Eurostat's figures](https://ec.europa.eu/eurostat/databrowser/view/migr_pop3ctb/default/table?lang=en) confirm the pattern across the continent. Distance and general connectedness explain about half of the differences between pairs of countries. Add the number of people born in one country and living in the other, and the share explained rises to 86%.

<figure class="story-figure">
<object data="{{ '/assets/stories/europe_borders/2_migration_interactive.html' | relative_url }}" type="text/html" style="width:100%; aspect-ratio:760/680; border:0" aria-label="Pairs of countries with more migrants between them also have more friendships">
<img class="img-fluid" loading="lazy" src="{{ '/assets/stories/europe_borders/2_migration.png' | relative_url }}" alt="Pairs of countries with more migrants between them also have more friendships"/>
</object>
<figcaption><sub><b>Figure 2.</b> Each dot is a pair of countries. A typical pair is at 1× on both axes. Hover over a dot for the numbers, or pick a country from the menu. Hollow dots: only one of the two countries reports its migrants, so the total is incomplete. Data: Meta Social Connectedness Index, January 2026; Eurostat.</sub></figcaption>
</figure>

Europe's map of Facebook friendships is, to a large extent, a map of migration within Europe: the index captures not only who lives next to whom, but also the moves people made years ago.

One caution: this is a correlation, and it probably runs both ways. People make friends where they move, but they also move to where they already have friends.

## Which borders are the most transparent?

Now to the borders themselves. To compare them, I use small regions (the EU's NUTS 3 level: districts, provinces or counties), which typically have a few hundred thousand people. Take two of them the same distance apart, no more than 300 kilometres. If a national border runs between them, a friendship is typically 24 times less likely than if both were in the same country. So even where border controls are reduced, people still mix mostly within their own country.

The differences between borders are huge. Across the Albania–Kosovo border, a friendship is only twice as rare, and between Czechia and Slovakia or Switzerland and Germany, four times. At the other end, it is 237 times rarer between Croatia and Hungary, and about 200 times between Hungary and Slovenia.

<figure class="story-figure">
<img class="img-fluid" loading="lazy" src="{{ '/assets/stories/europe_borders/3_border_map.png' | relative_url }}" alt="Map of Europe&apos;s land borders, drawn thicker where friendships across them are rarer"/>
<figcaption><sub><b>Figure 3.</b> The thicker and darker the line, the rarer a friendship across the border, compared with two regions the same distance apart inside one country. Data: Meta Social Connectedness Index, January 2026.</sub></figcaption>
</figure>

And Ruse and Giurgiu? Across the Bulgaria–Romania border, a friendship is 132 times rarer than at home. Of the 53 borders I could measure, only three are harder.

**What makes a border easier to cross?** The clearest answer is language, and the closer the two languages, the weaker the border.

<figure class="story-figure">
<img class="img-fluid" loading="lazy" src="{{ '/assets/stories/europe_borders/4_language.png' | relative_url }}" alt="The closer the languages on the two sides, the easier the border is to cross"/>
<figcaption><sub><b>Figure 4.</b> Each dot is a border. Further right means friendships across it are rarer. Data: Meta Social Connectedness Index, January 2026.</sub></figcaption>
</figure>

Where people speak the same language on both sides, as in Austria and Germany or Albania and Kosovo, a friendship is typically eight times rarer than at home. Where the languages are different but people largely understand each other, as with Czech and Slovak or Danish and Swedish, it is 17 times. Where the languages are only related, it is 25 times (for instance, Spanish and Portuguese, or Czech and Polish). And where the languages have nothing in common, it is 36 times.

So only a truly shared language makes a border easy to cross. A shared past helps as well. Borders between countries that used to be one state are about half as hard as their languages alone would suggest.

What does not seem to matter is how long the border has been open. Borders where checks ended in the 1990s are no easier to cross, in friendships, than borders that still have them. The borders that opened in 2007 and 2008, mostly in central Europe, are among the hardest of all.

## Where history still shows

Not every border is on the map. Some run inside a country, some were moved long ago, and one was taken down altogether. It looks as though our social connections remember them all.

<figure class="story-figure">
<img class="img-fluid" loading="lazy" src="{{ '/assets/stories/europe_borders/5_history.png' | relative_url }}" alt="Four maps: Belgium, Switzerland, South Tyrol and Germany"/>
<figcaption><sub><b>Figure 5.</b> Top: how many times rarer a friendship is across each line than between two places the same distance apart on one side of it. Bottom: where people's friends live. Data: Meta Social Connectedness Index, January 2026.</sub></figcaption>
</figure>

**Belgium** is the clearest case. The line between Dutch-speaking Flanders and French-speaking Wallonia has no checkpoint and never had one, yet a friendship across it is 6.5 times rarer than a friendship on one side. That is slightly harder than Flanders's border with the Netherlands (5.8 times) or Wallonia's with France (5.6 times). Kilometre for kilometre, Belgium's two halves are as far from each other as each is from the country next door.

**Switzerland** shows that this is not inevitable. The line between its French- and German-speaking cantons makes a friendship only 2.3 times rarer, well below Switzerland's borders with Germany (four times) and France (seven times). A French-speaking Swiss is much closer to a German-speaking Swiss than to the French across the border, with whom they share a language. Italian-speaking Ticino is the exception. Its people are slightly more likely (about 1.2 times) to have a friend in Italy than in German-speaking Switzerland at the same distance.

**South Tyrol** has been part of Italy since 1919, and most people there still speak German. About 4% of their friends live in Austria. In Trento, the Italian-speaking province next door, the number is 0.4%. A border that moved a century ago left a region looking the other way, though not completely: most of South Tyrol's friends outside the province are still in Italy.

**Germany** removed its inner border in 1990. Thirty-six years later, a friendship between East and West is still 1.35 times rarer than one within either side. That is small next to any state border, but the old line is easy to see on the map: in a typical western district, 3% of people's German friends live in the East, where 15% of Germans do.

## The map friendships would draw

Now forget the borders altogether. Give a computer nothing but the friendships between Europe's 1,343 regions, and ask it to sort them into groups of places that are friends mostly with each other. It is never told which country a region belongs to.

<figure class="story-figure">
<img class="img-fluid" loading="lazy" src="{{ '/assets/stories/europe_borders/6_groups.png' | relative_url }}" alt="Map of Europe with regions coloured by friendship group"/>
<figcaption><sub><b>Figure 6.</b> Groups of regions found from friendships alone. Each colour is one group; white lines are today's borders. Data: Meta Social Connectedness Index, January 2026.</sub></figcaption>
</figure>

The countries come back. Of 36, only Switzerland is cut by a line: Italian-speaking Ticino goes with Italy. Germany, France, Spain, Türkiye and Hungary each form a group of their own, drawn exactly along their borders.

Where countries do merge, the reasons are the ones this post has already described. Some are neighbours with a shared language or a shared past: the Nordic countries with Estonia, Czechia with Slovakia, Belgium with the Netherlands, Austria with most of the former Yugoslavia, Greece with Albania and Cyprus. Others are joined by migration: Portugal sits with Switzerland and Luxembourg, Ireland with Lithuania and Latvia, Poland with Iceland.

This map, unlike the border numbers above, takes no account of distance. Places hold together here partly because their people simply live near each other, which is also why a country with a hard line inside it can still come out whole.

Opening a border lets people cross it, but it does not give them a reason to: that takes a shared language, family on the other side or a job there, and those take generations to build. Where one of them exists, even an unlikely border turns out to be easy: Albanian and Greek are unrelated languages, but hundreds of thousands of Albanians have moved to Greece since the 1990s, and the border between the two is one of the easiest in Europe.

Bulgaria and Romania each stand alone. Almost two years after the last checks ended on the bridge at Ruse, the Danube is still where one circle of friends ends and another begins.

------------------------------------------------------------------------

> ### How this was measured
>
> **The index.** Meta's Social Connectedness Index divides the number of Facebook friendships between two places by the number of users in each. It is a relative measure, so only ratios mean anything, which is why every number here is "times more" or "times rarer". I use the [January 2026 release](https://data.humdata.org/dataset/social-connectedness-index), described in [a paper](https://doi.org/10.1016/j.dib.2026.112905).
>
> **Who is counted, and where.** Facebook users who were active in the 30 days before 25 January 2026 and have more than 20 friends. Each is assigned an estimated home, which Meta works out from the location on their profile, their IP addresses and their activity. Someone who has moved is counted in the new place and keeps all their old friends, which is why migration shows up so strongly.
>
> **Limits.** Facebook users are not the whole population, and a Facebook friend can be anyone from a sister to a stranger. This is a single snapshot, so it cannot show whether borders are getting easier to cross.
>
> **Units.** Two levels are used. The first two charts compare 41 whole countries. The border figures compare small regions: the 1,343 NUTS 3 regions of 36 countries, which is the finest level of the EU's statistical map. These are French départements, German Kreise, Italian provinces and their equivalents, with a typical population of about 260,000.
>
> **Country pairs.** For 820 pairs of countries, I compare the index with what a simple model predicts from distance and from each country's general level of connection. Migration figures come from [Eurostat](https://ec.europa.eu/eurostat/databrowser/view/migr_pop3ctb/default/table?lang=en) (residents by country of birth) and exist for 565 of those pairs. For about half of them, only one of the two countries publishes the count, so the true number of migrants is higher than shown; Ireland, Germany and Poland are among the countries that do not publish it.
>
> **Borders.** I use every pair of these regions less than 300 kilometres apart, about 81,000 pairs, of which 28,000 cross a border. After accounting for distance and for how connected each region is in general, I compare friendships across a border with friendships inside one country. This worked for 53 of Europe's 60 land borders. For Belgium and Switzerland, I run the same model with each language region treated as a country. Ticino is a single region, so it has no "home" level of its own, and I compare its ties to Italy with its ties to German-speaking Switzerland instead. For Germany, Berlin is left out.
>
> **Groups.** The last map uses a standard method for finding communities in a network (Leiden community detection), applied to the estimated number of friendships between regions. It uses no country labels and does not adjust for distance.
>
> **Language.** Each border is put in one of four groups by the main language on each side. The grouping is my own judgement.
>
> | Group | Examples | Borders | Typical border |
> |------------------|------------------|------------------|------------------|
> | Same language | Austria–Germany, Albania–Kosovo | 9 | 8× |
> | Mutually understood | Czechia–Slovakia, Denmark–Sweden | 4 | 17× |
> | Related, not understood without study | Spain–Portugal, Czechia–Poland | 11 | 25× |
> | Unrelated | Germany–France, Croatia–Hungary | 29 | 36× |
> {: .table .table-sm}
>
> Only the first two groups differ clearly from the last. National languages also hide what is spoken at the border itself: South Tyrol, for example, is German-speaking.
>
> **Sources.** [Johnston, Kuchler, Kulkarni and Stroebel (2026)](https://doi.org/10.1016/j.dib.2026.112905), *The Social Connectedness Index*, Data in Brief 67; [Meta, Social Connectedness Index](https://data.humdata.org/dataset/social-connectedness-index), January 2026; [Eurostat, table `migr_pop3ctb`](https://ec.europa.eu/eurostat/databrowser/view/migr_pop3ctb/default/table?lang=en).
>
> **Use of AI.** An AI assistant (Claude, by Anthropic) helped with three things: writing and checking the Python code for the analysis, producing the figures, and drafting and editing the text. I chose the question, the data and the methods, reviewed every number and figure, and rewrote the text. Any errors are mine.
