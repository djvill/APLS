---
title: Exporting data
contributors: [Dan Villarreal, Jack Rechsteiner]
permalink: /doc/export-data
parent: How to use APLS
nav_order: 60
has_toc: no
last_modified_date: 2026-10-30T16:36:53-04:00
num_matches:
  segment_f: 17777
---

# {{ page.title }}
{:.no_toc}

After you've explored APLS, conducted a search, and found data you're interested in, the next thing you'll probably want to do is export that data out of the corpus for further analysis.

This page is meant to help you understand what you can export and how you can export it after you've conducted a [search]({{ '/doc/search' | relative_url }}) or have a [search results `.csv` file](#csv-export).
If you're unfamiliar with searching APLS, you should start with the [Searching the corpus]({{ '/doc/search' | relative_url }}) documentation pages and return here after you've completed a search.

{% include page_toc.html collapsible=true %}

## APLS pages that can export data

This documentation page focuses on the <span class="apls-page">Search results</span> page, but there are other pages in APLS that let you export data as well.
These pages and the data that they export are:
- <span class="apls-page">Participants</span> page
  - Lets you [export participant attributes]({{ '/doc/browse-participants#export-attributes' | relative_url }})
- <span class="apls-page">Transcripts</span> page
  - Lets you export [transcript attributes]({{ '/doc/browse-transcripts#exporting-transcript-attributes' | relative_url }}), [formatted transcripts]({{ '/doc/browse-transcripts#exporting-transcripts-and-audio-files' | relative_url }}), and [audio files]({{ '/doc/browse-transcripts#exporting-transcripts-and-audio-files' | relative_url }})
- Individual <span class="apls-page">Transcript</span> pages
  - Lets you export [formatted transcripts]({{ '/doc/view-transcript#exporting-the-transcript' | relative_url }}) and [individual utterances as Praat TextGrids]({{ '/doc/view-transcript#opening-utterances-in-praat' | relative_url }})
- <span class="apls-page">Process with Praat</span> page
  - Lets you [extract acoustic data]({{ '/doc/extract-acoustics' | relative_url }}) from transcripts using [Praat]
- <span class="apls-page">Extract data based on search results</span> page and <span class="apls-page">Extract annotations based on time intervals</span> pages
  - Let you upload a [search results `.csv` file](#csv-export) to extract additional information about your search result matches

## What you can do on the <span class="apls-page">Search results</span> page

The <span class="apls-page">Search results</span> page allows you to:

- [View metadata on your search](#viewing-metadata-on-your-search)
- [Browse matches](#browsing-matches)
- [View matches in-context in their transcript](#viewing-matches-in-context-in-their-transcript)
- [Export matches to csv](#exporting-matches-to-csv)
- [Export transcript fragments containing matches](#exporting-transcript-fragments-containing-matches)
- [Export audio excerpts containing matches](#exporting-audio-excerpts-containing-matches)
- [Export a list of matching words or annotations](#exporting-a-list-of-matching-words-or-annotations)

### Page layout

Here's what the <span class="apls-page">Search results</span> page looks like when you [search the <span class="layer">orthography</span> layer]({{ '/doc/your-first-search' | relative_url }}) for `hobbies`:

{% include screengrab.html src="matches/overview.png" layout=true %}

- The <span class="keyterm">match list</span> (highlighted in **red**{:.hl-1} above). This is where you can...
  - [Browse matches](#browsing-matches)
  - [View matches in-context in their transcript](#viewing-matches-in-context-in-their-transcript)
- The <span class="keyterm">results header</span> (highlighted in **blue**{:.hl-2} above). This is where you can...
  - [View metadata on your search](#viewing-metadata-on-your-search)
- The <span class="keyterm">export menu</span> (highlighted in **green**{:.hl-3} above). This is where you can...
  - [Export matches to csv](#exporting-matches-to-csv)
  - [Export transcript fragments containing matches](#exporting-transcript-fragments-containing-matches)
  - [Export audio excerpts containing matches](#exporting-audio-excerpts-containing-matches)
  - [Export a list of matching words or annotations](#exporting-a-list-of-matching-words-or-annotations)

{: .note}
> You'll probably see a different number just after `threadId` in the URL than what is shown in the screenshot.
> You'll probably also see a different number just before `milliseconds` in the <span class="keyterm">header</span>.

### Accessing the <span class="apls-page">Search results</span> page

The main way to reach the <span class="apls-page">Search results</span> page is to [create a search]({{ '/doc/search' | relative_url }}) on the <span class="apls-page">Search</span> page.
A new tab with the <span class="apls-page">Search results</span> page should pop up once the search completes (as long as there's 1+ matches to display).

{: .note}
> If a new tab doesn't pop up, then either:
>
> - The search is still in progress.
> - The search stopped because it was cancelled or yielded an error.
> - The search returned 0 matches.
> - Your browser [blocked the pop-up]({{ '/doc/your-first-search#allow-pop-ups' | relative_url }}).
> - The _No matches, only a count of results_ [display option]({{ '/doc/search-filters-and-options#display-option' | relative_url }}) checkbox is selected on the <span class="apls-page">Search</span> page.

You can also reach the <span class="apls-page">Search results</span> page by uploading a previously-downloaded results .csv file to the <span class="apls-page">Extract data based on search results</span> page.
{% comment %}TODO check how I'm representing csv/.csv/`.csv`{% endcomment %}

### The <span class="apls-page">Search results</span> page can't be permalinked

Unlike all the other pages in APLS, you **can't** permalink <span class="apls-page">Search results</span> pages.
For example, the URL in the screenshot above, `https://apls.pitt.edu/labbcat/matches?threadId=1351&wordsContext=1`, won't work if you try to load it in APLS.
Instead, you'll get the error message `Invalid ID: 1351` and a blank page:

{% include screengrab.html src="matches/invalid-id.png" %}

This is because APLS is not designed to hold onto a <span class="keyterm">search task</span> (information about search and its matches) forever.
If APLS held onto every search task users ever completed, this would strain the server's processing resources, storage space, or both!
As a result, APLS releases search tasks when users are done with them.

As long as you have a browser tab open that has a search task (on the <span class="apls-page">Search</span> or <span class="apls-page">Search results</span> page) **and** you're connected to the internet, APLS **won't** release your search task.
If you have multiple <span class="apls-page">Search</span>/<span class="apls-page">Search results</span> tabs open, APLS will hold onto all those search tasks.
However, if you navigate away from the <span class="apls-page">Search</span> and <span class="apls-page">Search results</span> pages, APLS will release your search task(s).
Likewise, if you lose internet access (including if your computer goes to sleep), APLS will release your search task(s).
{% comment %}TODO figure this out.
TaskComponent suggests it's 5 seconds, but KeepAliveComponent says 30.
Since TaskComponent is now on the base app, does that mean it's 5 seconds for everything?
https://github.com/nzilbb/labbcat-server/blob/6c86c62/user-interface/src/main/angular/projects/labbcat-common/src/lib/task/task.component.ts#L119
https://github.com/nzilbb/labbcat-server/blob/6c86c62/user-interface/src/main/angular/projects/labbcat-common/src/lib/keep-alive/keep-alive.component.ts#L27

APLS checks whether users are done with search tasks at N-second intervals
{% endcomment %}

{: .try-it}
> 1. Log into APLS
> 1. Load the <span class="apls-page">Search</span> page
> 1. Create a search
> 1. Put your computer to sleep
> 1. Go for a walk <!-- Not ableist? https://www.reddit.com/r/wheelchairs/comments/zvlyij/ -->
> 1. Wake your computer up and click _Display results_ at the bottom of the <span class="apls-page">Search</span> page
>
> You should get the error message `Invalid ID` and a blank page.

Normally, this isn't a big deal---you'll often create several searches to explore before settling on the one you want, and rarely will it be necessary to hang onto all those searches.
However, if you're worried about losing access to your matches, [export them to a csv file](#exporting-matches-to-csv).
You can always re-upload the file to the <span class="apls-page">Extract data based on search results</span> page to basically restart the <span class="apls-page">Search results</span> page where you left off.
Similarly, if you want to share matches with a colleague, share the exported csv file, not a <span class="apls-page">Search results</span> page URL.

{: .under-the-hood}
> Coming soon to APLS is a feature created by APLS admin Dan Villarreal: search history {% include github-link.html path="nzilbb/labbcat-server/pull/168" %}.
> This adds a new _History_ tab to the <span class="apls-page">Search</span> page, which keeps a record of previous searches in the same browser tab:
>
> {% include screengrab.html src="search/history-tab.png" %}
>
> Search histories can be exported to [JSON](https://www.w3schools.com/whatis/whatis_json.asp) for reproducibility, debugging, and/or performance benchmarking;
> these JSON files can then be re-uploaded so users can repeat the search:
>
> {% include screengrab.html src="search/history-json.png" %}
>
> This feature was integrated into [LaBB-CAT] in October 2026 as part of LaBB-CAT version [20261012](https://sourceforge.net/p/labbcat/code/4146/tree/CHANGELOG.txt#l2).
> It will be added to APLS in upcoming version 0.6.0.

## Viewing metadata on your search

The <span class="keyterm">results header</span> contains metadata on your search.
For example, here's what the header looks like when you search the <span class="layer">orthography</span> layer for `hobbies`:

{% include screengrab.html src="matches/header.png" %}

Let's break down what we're looking at:
- `orthography=hobbies` is the <span class="keyterm">search name</span>, a shorthand representation of your search pattern.
  - The search name in this example, `orthography=hobbies`, is pretty straightforward because this was a pretty straightforward search pattern, but search names can get more interesting if your search pattern is more complicated.
- `Found 8 results in 4485 milliseconds (Total utterance duration: 0:29.003)` contains 3 pieces of metadata: <code>Found <strong>&lt;<em>number of results</em>&gt;</strong> results in <strong>&lt;<em>how long it took search to run</em>&gt;</strong> milliseconds (Total utterance duration: <strong>&lt;<em>total utterance duration</em>&gt;</strong>).</code>
  - If you run this search on your own, it probably won't take exactly 4485 milliseconds---but it probably won't be much quicker or slower, either!
  - More complicated searches take longer to run. All searches take longer to run if there's a lot of people using APLS all at once, or if APLS admins happen to be adding a feature or doing maintenance while you're using APLS.
  - The total utterance duration is what it sounds like: it's calculated by taking the durations of all the <span class="layer">utterance</span>s that contain all the matches, then summing them. (Each <span class="layer">utterance</span> is only counted once, even if it contains multiple matches.)

## Browsing matches

You can browse matches in the <span class="keyterm">match list</span>, which has a few parts:

{% include screengrab.html src="matches/match-list.png" layout=true %}

As you can see, the match list displays each match (here, each instance of the word _hobbies_) on its own line.
Each line consists of:
- A <span class="keyterm">match checkbox</span> (highlighted in **red**{:.hl-1}).
  - This allows you to select which matches you want to include in your exported [csv](LINK), [transcript fragments](LINK), or [audio excerpts](LINK). By default, all are selected when you load the <span class="apls-page">Search results</span> page.
- The <span class="keyterm">before-match context</span> (the first few highlighted in **blue**{:.hl-2}).
  - This displays the word immediately before the word(s) that match the search pattern.
- The <span class="keyterm">match link</span> (the first few highlighted in **green**{:.hl-3}).
  - This displays the word(s) that match the search pattern.
- The <span class="keyterm">after-match context</span> (the first few highlighted in **purple**{:.hl-4}).
  - This displays the word immediately after the word(s) that match the search pattern.

In a little bit, we'll also discuss:
- The <span class="keyterm">context selector</span> (highlighted in **orange**{:.hl-5})
- The <span class="keyterm">"more matches" buttons</span> (highlighted in **brown**{:.hl-7})

The match list is broken up by transcript and participant;
here, you can see that there's 1 match in `CB01interview2.eaf` from speaker <code>Barbara&nbsp;Johnstone</code>, 2 in `CB10interview2.eaf` from <code>Barbara&nbsp;Johnstone</code>, etc.
The match list is sorted first by participant, then by transcript, in alphanumeric order.
As you can see, this means that matches from <code>Barbara&nbsp;Johnstone</code> are displayed first, then <code>Interviewer&nbsp;HD</code>, and finally `LV11`.
This also means that Barbara Johnstone's match from `LV11interview1.eaf` is separate from LV11's match in the same transcript.

{: .note}
> Barbara Johnstone is the first participant alphabetically in APLS, so if your search matches any of her data, she will always appear at the top of the match list.
> Similarly, Interviewer HD will always appear above any interviewees from Lawrenceville (whose speaker codes always start with `LV`).
> If you want to exclude interviewers' matches from a search, use either the [participant filter]({{ '/doc/search-filters-and-options#filtering-participants' | relative_url }}) or the _Only include matches from the main participant in a transcript_ [match option]({{ '/doc/search-filters-and-options#match-options' | relative_url }}) on the <span class="apls-page">Search</span> page.

You might have noticed that the <span class="keyterm">match links</span> don't all look the same for this search.
Some are <code>hobbies&nbsp;?</code> with a question mark, some are just `hobbies`.
That's because regardless of which layer(s) you include in your search matrix, the match list will display matches (and context) as they appear in the <span class="layer">word</span> layer.
The <span class="layer">word</span> layer includes punctuation that is useful for when you're [reading the transcript]({{ '/doc/view-transcript#reading-the-transcript' | relative_url }}), such as `.` for short pauses and `?` for questions or question intonation.
However, these bits of punctuation are [not useful for searching]({{ '/doc/your-first-search#search-orthography-display-word' | relative_url }}), so the <span class="layer">orthography</span> layer strips them out.
In short, the difference between <code>hobbies&nbsp;?</code> and `hobbies` is just on the surface---all these words share in common that their <span class="layer">orthography</span> annotation is `hobbies`.

### Matches larger than one word

If your search matrix is [wider than one word]({{ '/doc/search-complex-patterns#searching-multiple-words' | relative_url }}), the matches will be wider than one word, as well.
For example, here's what it looks like when you search the <span class="layer">orthography</span> layer for `not` _followed immediately by_ `many`:

{% include screengrab.html src="matches/orthography_not-many.png" %}

As you can see, the <span class="keyterm">match links</span> are all 2 words wide.

This principle also applies to the _followed up to 1/2 words later by_ options.
Here's what it looks like when you search the <span class="layer">orthography</span> layer for `not` _followed up to 2 words later by_ `many`:

{% include screengrab.html src="matches/orthography_not-2-many.png" %}

As you can see, the <span class="keyterm">match links</span> are 2 (`not many`), 3 (`not too many`, `not very many`), or 4 (`not m~ very many`) words wide.
This reflects how wide the matches themselves are.

{% comment %}
MAYBE TODO matches on span/phrase layers.
MAYBE because there might not be use cases for this right now.
(Though if e.g. stance codes were in the mix, that might be a use case.)
If a span/phrase layer is the targeted layer, the match link only shows the first word.
{% endcomment %}

### Matches smaller than one word

The <span class="apls-page">Search results</span> page displays <span class="keyterm">match links</span> as complete words, even if the matches themselves are **smaller** than one word.
This applies to [searching segments within a word]({{ '/doc/search-segments' | relative_url }}) or searching layers with both [word scope and sub-interval alignment]({{ '/doc/layer-typology#alignment-and-horizontal-peers' | relative_url }}).
For example, here's what it looks like when you search the <span class="layer">segment</span> layer for `f`:

{% include screengrab.html src="matches/segment_f.png" %}

As we would expect, there is one line in the <span class="keyterm">match list</span> for each match, even if there are multiple matches in the same word.
We can see this in matches #6 & 7 above;
both are in the same instance of the word `fifteenth`, which contains 2 /f/s.
Although these lines of the match list look identical, APLS is keeping track of the fact that #6 refers to the first /f/ and #7 to the second.

{: .under-the-hood}
> As mentioned above, the match list displays matches and context as they appear on the <span class="layer">word</span> layer.
> This is why <span class="keyterm">match links</span> are always complete words, even if the matches themselves aren't.

### Viewing more matches

When you first load the <span class="apls-page">Search results</span> page, the <span class="keyterm">match list</span> will show up to 20 matches.
As you can see in the previous screenshot, there are {{ page.num_matches.segment_f }} `f` annotations on the <span class="layer">segment</span> layer, but only 20 are showing at first.

Clicking _🔽 20 More Matches_ will extend the match list:

{% include screengrab.html src="matches/more-matches.png" %}

You can load all remaining matches at once by clicking the _⏬ Remaining Matches_ button.

{: .note}
> We don't actually recommend clicking _⏬ Remaining Matches_ for this particular search, since it returns a very large number of matches.
> Not only does the page take a while to reload, it may actually be too big for your browser to display correctly.

### Context selector

When you first load the <span class="apls-page">Search results</span> page, the <span class="keyterm">before-match context</span> and <span class="keyterm">after-match context</span> consist of up to 1 word apiece.

We say "up to" because APLS will only show context that is in the same <span class="layer">turn</span> as the match.
For example, in the search for `f` <span class="layer">segment</span>s, match #9 has no <span class="keyterm">before-match context</span> because `for` is the first word in its <span class="layer">turn</span>:

{% include screengrab.html src="matches/segment_f_10-matches.png" %}

The <span class="keyterm">context selector</span> allows you to display more (or less) context: 0 words, up to 1/5/10/20 words, or the entire <span class="layer">utterance</span>.
For example, here's the same match list with _up to 10 words_ selected:

{% include screengrab.html src="matches/segment_f_10-matches-wider.png" %}

{: .note}
> Because a <span class="layer">turn</span> can contain multiple <span class="layer">utterance</span>s, sometimes the larger _up to N words_ options will actually display more words than _the entire utterance_.
> For a refresher on the <span class="layer">turn</span> and <span class="layer">utterance</span> layers, read [this section of "Viewing a transcript"]({{ '/doc/view-transcript#turns-and-utterances' | relative_url }}).

The <span class="keyterm">context selector</span> also affects [csv export](#exporting-matches-to-csv).
The `Before Match` and `After Match` columns contain whatever context is displayed in the <span class="keyterm">match list</span> (or would be displayed if that match was visible).

## Viewing matches in-context in their transcript

You can view a match in-context in its transcript (specifically, on the <span class="apls-page">Transcript</span> page) by clicking its <span class="keyterm">match link</span>.
Here's what it looks like when you search the <span class="layer">segment</span> layer for `f`, then click the 4th match link (_informal_):

{% include screengrab.html src="transcript/matches-segment_f.png" %}

As you can see, the word `informal` is highlighted in yellow.
Highlighted in green are other words that contain matches for the same search are highlighted in green: `effort`, `for`, `fifteenth`.
While `fifteenth` [appeared twice in the match list](#matches-smaller-than-one-word) because it has two `f` <span class="layer">segments</span>, there's only one <span class="layer">word</span> to highlight on the <span class="apls-page">Transcript</span> page.

In addition, since this search involved the <span class="layer">segment</span> layer, the <span class="apls-page">Transcript</span> page loaded with <span class="layer">segment</span> pre-selected for display.

{% comment %}TODO "Invalid id" and not permalinking match URLs{% endcomment %}

<!-- New tab per transcript (incl if you have multiple searches, always goes to the same tab) -->

## Exporting matches to csv

Clicking the _CSV Export_ button will download the selected results as a `.csv` file.

Certain information about the results will be included in the `.csv` by default.
Clicking the ▼ button next to _CSV Export_ allows you to select what data you would like included in the exported `.csv` file.
You can add metadata information, participant and transcript attributes, and layer annotations by clicking the checkbox for the data you would like to include.

The _Fields:_ column is unique to the <span class="apls-page">Search</span> page _CSV Export_, and it allows you to include information about your search and the relative location for where your search matches were found.
`Database title`, `Search name`, `Match ID`, and `URL` are always included in the exported `.csv` file and cannot be toggled off.

The [participant attributes]({{ '/doc/attribute-typology' | relative_url }}), [transcript attributes]({{ '/doc/transcript-attributes' | relative_url }}), and [layers]({{ '/doc/layer-field-guide' | relative_url }}) are described on their respective field guide pages.
You can also hover over the names of each checkbox to make a brief tooltip description appear.

Layers that have [sub-interval alignments]({{ '/doc/layer-typology#alignment-and-horizontal-peers' | relative_url }}) (shown with the {% include labbcat-icon.html src="alignment-2.svg" %} icon) or [vertical peers]({{ '/doc/layer-typology#vertical-peers' | relative_url }}) (shown with the {% include labbcat-icon.html src="vertical-peers.svg" %} icon) will also display numeric boxes when you select them.
This box allows you to choose the number of related annotations to include.

For layers with [vertical peers]({{ '/doc/layer-typology#vertical-peers' | relative_url }}) {% include labbcat-icon.html src="vertical-peers.svg" %}, the additional annotations will be annotations that occupy an identical timespan *if there are any*.
If there are less vertical peers in the layer for the match than the number specified in the numeric box, then the `.csv` will still contain the number of columns you specified but the columns will be empty.

{: .try-it }
> 1. Go to the [<span class="apls-page">Search</span> page](https://apls.pitt.edu/labbcat/search).
> 1. Enter `polish` into the orthography input field.
> 1. Click the _Search_ button.
> 1. Click the ▼ button next to _CSV Export_ and select <span class="layer">dictionary_phonemes</span>.
> 1. Enter `3` into the numeric field for <span class="layer">dictionary_phonemes</span>.
> 1. Click the _CSV Export_ button and download the `.csv`.
> - If you view the "Target dictionary_phonemes" columns of the `.csv`, you will see that there are entries in the first 2 columns but the third column is empty.
>   This is because the <span class="layer">dictionary_phonemes</span> layer only has two vertical peer annotations for the word "polish".


For layers with [sub-interval alignment]({{ '/doc/layer-typology#alignment-and-horizontal-peers' | relative_url }}) {% include labbcat-icon.html src="alignment-2.svg" %}, the additional annotations will be the other sub-interval annotations for that word *if there are any*.
If there are less sub-interval annotations in the layer for the match than the number specified in the numeric box, then the `.csv` will still contain the number of columns you specified but the columns will be empty.

{: .try-it }
> 1. Go to the [<span class="apls-page">Search</span> page](https://apls.pitt.edu/labbcat/search).
> 1. Enter `wouldn't` into the orthography input field.
> 1. Click the _Search_ button.
> 1. Click the ▼ button next to _CSV Export_ and select <span class="layer">part_of_speech</span>.
> 1. Enter `3` into the numeric field for <span class="layer">part_of_speech</span>.
> 1. Click the _CSV Export_ button and download the `.csv`.
> - If you view the "Target part_of_speech" columns of the `.csv`, you will see that there are entries in the first 2 columns but the third column is empty.
>   This is because the <span class="layer">part_of_speech</span> layer only has two sub-interval annotations for the word "wouldn't".


Sub-interval alignment {% include labbcat-icon.html src="alignment-2.svg" %} layers will also display lock {% include labbcat-icon.html src="lock-unlocked.svg" %} icons on the sides of the annotation count selector.
These lock icons let you anchor the data exported for that layer to the start or end of the match target.

{:.note .no-collapse}
> The lock icons will restrict the exported data to _only_ the annotation at the start or end of the match target.
>
> This means that regardless of the number of annotations specified in the numeric box, using either of the lock icons will cause that layer to only export data for one annotation.
> Selecting _both_ lock icons will cause that layer to export data only for annotations that do not have any [horizontal peers]({{ '/doc/layer-typology#alignment-and-horizontal-peers' | relative_url }}).

## Exporting transcript fragments containing matches

Clicking the _Utterance Export_ button will download the utterances containing the selected matches in a transcript format of your choice.

The default option for _Utterance Export_ is to export Praat TextGrid's containing the <span class="layer">utterance</span> and <span class="layer">word</span> layers.
This will export a TextGrid for the utterance of each selected match with tiers for the <span class="layer">utterance</span> and <span class="layer">word</span> layers.

Clicking the ▼ button next to _Utterance Export_ allows you to select the exported file format, whether [prefix names](#prefix-names) should be added to matches, whether [targets should be tagged](#tag-targets), and the layers you would like to include.

The [_export formatted ▼_]({{ '/doc/view-transcript#export-formatted-' | relative_url }}) section of the [Viewing a transcript]({{ '/doc/view-transcript' | relative_url }}) doc page contains more information about the different transcript file types and selecting layers to include in the transcript.

##### _Prefix names_

Toggling the _Prefix names_ checkbox on will cause the file names of the exported transcripts to have the match number of each match added to the beginning of the file name.

This option additionally ensures that utterances containing multiple matches will have separate files for each match.
When _Prefix names_ is not toggled on, utterances containing multiple matches will only export a single transcript for that utterance.

<!-- the location for `prefix names` has been changed in apls-dev to be in the expandable menu for this export option -->

##### _Tag targets_

The _Tag targets_ checkbox is toggled on by default.
_Tag targets_ creates an additional "Target" tier in the exported transcript file with intervals identifying the specific match token(s). 
At least one of the layers in your search pattern must be selected in the "Layers to export" menu for _Tag targets_ to create the additional "Target" tier.

{:.note}
> _Tag targets_ only applies to transcript formats that support tiered annotations.

## Exporting audio excerpts containing matches

Clicking the _Audio Export_ button will download the utterances containing the selected matches as `.wav` audio files.

Clicking the ▼ button next to _Audio Export_ allows you to select if the exported audio files should have prefixed names with the _Prefix names_ checkbox.

Toggling the _Prefix names_ checkbox on will cause the audio files to have the match number of each match added to the beginning of the file name.
This option additionally ensures that utterances containing multiple matches will have separate files for each match.
When _Prefix names_ is not toggled on, utterances containing multiple matches will only export a single audio file for that utterance.

<!-- the location for `prefix names` has been changed in apls-dev to be in the expandable menu for this export option -->

## Exporting a list of matching words or annotations

Clicking the _Dictionary Export_ button will download information about all the results of the search as a `.txt` file.

The default option for _Dictionary Export_ is _[just orthography, no entries]_, which creates a `.txt` file containing the <span class="layer">orthography</span> layer spelling for every **unique** item matched by the search without additional information from other layers.

{: .try-it }
> To find all unique words that follow the word "not" in APLS:
> 1. Go to the [<span class="apls-page">Search</span> page](https://apls.pitt.edu/labbcat/search).
> 1. Enter `not` into the orthography input field.
> 1. Click the `+` button on the right side of the input field to make the search one word wider.
> 1. Enter `.*` into the second orthography input field.
> 1. Click the _Search_ button.
> 1. Click the _Dictionary Export_ button and download the `.txt` to view the unique matches for the search.

Clicking the ▼ button next to _Dictionary Export_ allows you to select the [layer]({{ '/doc/layer-field-guide' | relative_url }}) information that you would like to export in the `.txt` file.

These [layer]({{ '/doc/layer-field-guide' | relative_url }}) options will include the information that is **present** for that layer.
This means that if there is not any information in the selected layer for your search matches, then the _Dictionary Export_ `.txt` will not include that match in the file.

{: .try-it }
> To find words that start with "cranberry" and have a custom DISC pronounciation on the <span class="layer">pronounce</span> layer:
> 1. Go to the [<span class="apls-page">Search</span> page](https://apls.pitt.edu/labbcat/search).
> 1. Enter `cranberry.*` into the orthography input field.
> 1. Click the _Search_ button.
> 1. Click the ▼ button next to _Dictionary Export_ and select <span class="layer">pronounce</span>.
> 1. Click the _Dictionary Export_ button and download the `.txt` to view the unique matches for the search that have information on the <span class="layer">pronounce</span> layer.
> - The `.txt` file should not have entries for words like "cranberry" or "cranberry's" because those words don't have a custom DISC pronounciation in APLS.

{% include linklist.html %}
