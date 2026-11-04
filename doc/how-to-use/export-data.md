---
title: Exporting data
contributors: [Dan Villarreal, Jack Rechsteiner]
permalink: /doc/export-data
parent: How to use APLS
nav_order: 60
has_toc: no
last_modified_date: 2026-11-04T14:39:36-05:00
num_matches:
  segment_f: 17777
---

# {{ page.title }}
{:.no_toc}

After you've explored APLS, conducted a search, and found data you're interested in, the next thing you'll probably want to do is export that data out of the corpus for further analysis.

This page is meant to help you understand what you can export and how you can export it after you've conducted a [search]({{ '/doc/search' | relative_url }}) or have a [search results `.csv` file](#exporting-matches-to-csv).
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
  - Let you upload a [search results `.csv` file](#exporting-matches-to-csv) to extract additional information about your search result matches

## What you can do on the <span class="apls-page">Search results</span> page

The <span class="apls-page">Search results</span> page allows you to:

- [View metadata on your search](#viewing-metadata-on-your-search)
- [Browse matches](#browsing-matches)
- [View matches in-context in their transcript](#viewing-matches-in-context-in-their-transcript)
- [Export matches to `.csv`](#exporting-matches-to-csv)
- [Export utterances containing matches](#exporting-utterances-containing-matches)
- [Export utterance audio files containing matches](#exporting-utterance-audio-files-containing-matches)
- [Export a list of matching words or annotations](#exporting-a-list-of-matching-words-or-annotations)

### Page layout {#search-results-page-layout}

Here's what the <span class="apls-page">Search results</span> page looks like when you [search the <span class="layer">orthography</span> layer]({{ '/doc/your-first-search' | relative_url }}) for `hobbies`:

{% include screengrab.html src="matches/overview.png" layout=true %}

- The <span class="keyterm">match list</span> (highlighted in **red**{:.hl-1} above). This is where you can...
  - [Browse matches](#browsing-matches)
  - [View matches in-context in their transcript](#viewing-matches-in-context-in-their-transcript)
- The <span class="keyterm">results header</span> (highlighted in **blue**{:.hl-2} above). This is where you can...
  - [View metadata on your search](#viewing-metadata-on-your-search)
- The <span class="keyterm">export menu</span> (highlighted in **green**{:.hl-3} above). This is where you can...
  - [Export matches to `.csv`](#exporting-matches-to-csv)
  - [Export utterances containing matches](#exporting-transcript-fragments-containing-matches)
  - [Export utterance audio files containing matches](#exporting-utterance-audio-files-containing-matches)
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

You can also reach the <span class="apls-page">Search results</span> page by uploading a previously-downloaded results `.csv` file to the <span class="apls-page">Extract data based on search results</span> page.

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
However, if you're worried about losing access to your matches, [export them to a `.csv` file](#exporting-matches-to-csv).
You can always re-upload the file to the <span class="apls-page">Extract data based on search results</span> page to basically restart the <span class="apls-page">Search results</span> page where you left off.
Similarly, if you want to share matches with a colleague, share the exported `.csv` file, not a <span class="apls-page">Search results</span> page URL.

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
  - This allows you to select which matches you want to include in your exported [`.csv`](#exporting-matches-to-csv), [utterances](#exporting-transcript-fragments-containing-matches), or [utterance audio files](#exporting-utterance-audio-files-containing-matches). By default, all are selected when you load the <span class="apls-page">Search results</span> page.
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

You might have noticed that the match links don't all look the same for this search.
Some are <code>hobbies&nbsp;?</code> with a question mark, some are just `hobbies`.
That's because regardless of which layer(s) you include in your search matrix, the match list will display matches (and context) as they appear in the <span class="layer">word</span> layer.
The <span class="layer">word</span> layer includes punctuation that is useful for when you're [reading the transcript]({{ '/doc/view-transcript#reading-the-transcript' | relative_url }}), such as `.` for short pauses and `?` for questions or question intonation.
However, these bits of punctuation are [not useful for searching]({{ '/doc/your-first-search#search-orthography-display-word' | relative_url }}), so the <span class="layer">orthography</span> layer strips them out.
In short, the difference between <code>hobbies&nbsp;?</code> and `hobbies` is just on the surface---all these words share in common that their <span class="layer">orthography</span> annotation is `hobbies`.

### Matches larger than one word

If your search matrix is [wider than one word]({{ '/doc/search-complex-patterns#searching-multiple-words' | relative_url }}), the matches will be wider than one word, as well.
For example, here's what it looks like when you search the <span class="layer">orthography</span> layer for `not` _followed immediately by_ `many`:

{% include screengrab.html src="matches/orthography_not-many.png" %}

As you can see, the match links are all 2 words wide.

This principle also applies to the _followed up to 1/2 words later by_ options.
Here's what it looks like when you search the <span class="layer">orthography</span> layer for `not` _followed up to 2 words later by_ `many`:

{% include screengrab.html src="matches/orthography_not-2-many.png" %}

As you can see, the match links are 2 (`not many`), 3 (`not too many`, `not very many`), or 4 (`not m~ very many`) words wide.
This reflects how wide the matches themselves are.

{% comment %}
MAYBE TODO matches on span/phrase layers.
MAYBE because there might not be use cases for this right now.
(Though if e.g. stance codes were in the mix, that might be a use case.)
If a span/phrase layer is the targeted layer, the match link only shows the first word.
{% endcomment %}

### Matches smaller than one word

The <span class="apls-page">Search results</span> page displays match links as complete words, even if the matches themselves are **smaller** than one word.
This applies to [searching segments within a word]({{ '/doc/search-segments' | relative_url }}) or searching layers with both [word scope and sub-interval alignment]({{ '/doc/layer-typology#alignment-and-horizontal-peers' | relative_url }}).
For example, here's what it looks like when you search the <span class="layer">segment</span> layer for `f`:

{% include screengrab.html src="matches/segment_f.png" %}

As we would expect, there is one line in the match list for each match, even if there are multiple matches in the same word.
We can see this in matches #6 & 7 above;
both are in the same instance of the word `fifteenth`, which contains 2 /f/s.
Although these lines of the match list look identical, APLS is keeping track of the fact that #6 refers to the first /f/ and #7 to the second.

{: .under-the-hood}
> As mentioned above, the match list displays matches and context as they appear on the <span class="layer">word</span> layer.
> This is why match links are always complete words, even if the matches themselves aren't.

### Viewing more matches

When you first load the <span class="apls-page">Search results</span> page, the match list will show up to 20 matches.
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
For example, in the search for `f` <span class="layer">segment</span>s, match #9 has no before-match context because `for` is the first word in its <span class="layer">turn</span>:

{% include screengrab.html src="matches/segment_f_10-matches.png" %}

The <span class="keyterm">context selector</span> allows you to display more (or less) context: 0 words, up to 1/5/10/20 words, or the entire <span class="layer">utterance</span>.
For example, here's the same match list with _up to 10 words_ selected:

{% include screengrab.html src="matches/segment_f_10-matches-wider.png" %}

{: .note}
> Because a <span class="layer">turn</span> can contain multiple <span class="layer">utterance</span>s, sometimes the larger _up to N words_ options will actually display more words than _the entire utterance_.
> For a refresher on the <span class="layer">turn</span> and <span class="layer">utterance</span> layers, read [this section of "Viewing a transcript"]({{ '/doc/view-transcript#turns-and-utterances' | relative_url }}).

The context selector also affects [`.csv` export](#exporting-matches-to-csv).
The `Before Match` and `After Match` columns contain whatever context is displayed on the <span class="apls-page">Search results</span> page when you click _CSV Export_ (or would be displayed if all matches were visible).

## Viewing matches in-context in their transcript

You can view a match in-context in its transcript (specifically, on the <span class="apls-page">Transcript</span> page) by clicking its <span class="keyterm">match link</span>.
Here's what it looks like when you search the <span class="layer">segment</span> layer for `f`, then click the 4th match link (_informal_):

{% include screengrab.html src="transcript/matches-segment-f.png" %}

As you can see, the word `informal` is highlighted in yellow.
Highlighted in green are other words that contain matches for the same search are highlighted in green: `effort`, `for`, `fifteenth`.
While `fifteenth` [appeared twice in the match list](#matches-smaller-than-one-word) because it has two `f` <span class="layer">segments</span>, there's only one <span class="layer">word</span> to highlight on the <span class="apls-page">Transcript</span> page.

In addition, since this search involved the <span class="layer">segment</span> layer, the <span class="apls-page">Transcript</span> page loaded with <span class="layer">segment</span> pre-selected for display.

{% comment %}TODO "Invalid id" and not permalinking match URLs{% endcomment %}

<!-- Multiple links to a certain transcript always open the same tab. Incl if you have multiple searches, always goes to the same tab. -->

## Exporting matches

As mentioned above, the <span class="apls-page">Search results</span> page gives you several ways to export matches.
Each of these will be discussed below, but they have a few things in common:

- You can click the _CSV/Utterance/Audio/Dictionary Export_ button to download matches using APLS's default options.
  - You can click the small ▼ button next to any of these buttons to open that export's <span class="keyterm">options menu</span>.
  {% comment %}TODO change to "options panel". Also mention it above in a new subsection of "page layout" (like transcript and search) that includes screengrabs of all the option panels{% endcomment %}
- For all but _Dictionary Export_, you can select which matches to download (or not) by selecting (or deselecting) <span class="keyterm">match checkboxes</span> in the [match list](#browsing-matches).
  - When you load the <span class="apls-page">Search results</span> page, it defaults to having all matches selected for export (even those that aren't showing). To select individual results, deselect the _Select all results_ checkbox---but note that in this case, only matches that are selected **and** showing will be included in the export.
- _CSV Export_ and _Dictionary Export_ will always download a single file.
- _Utterance Export_ and _Audio Export_ will usually download a `.zip` folder containing multiple files.
  - If there's only one file to export, _Utterance Export_ and _Audio Export_ will download that file on its own (not in a `.zip` folder).

## Exporting matches to `.csv`

Clicking the _CSV Export_ button will download a `.csv` file with one row per match.
This file will include all the matches whose match checkboxes you've [selected](#exporting-matches).

{: .note}
> `.csv` stands for "comma-separated values".
> It's a standard file format for data that's organized into rows and columns.
> You can use any standard spreadsheet program (e.g., Microsoft Excel, Google Sheets, macOS Numbers) to open, edit, and save `.csv` files.
> It's very likely that your operating system already has a default program for opening `.csv` files.

{% comment %}TODO screengrab of exported csv{% endcomment %}

{% comment %}TODO "As you can see": metadata on search, metadata on matches, what a matchid is; timings{% endcomment %}

{% comment %}TODO screengrab of layer picker{% endcomment %}

Certain information about the matches will be included in the `.csv` by default.
In the options menu (that is, by clicking the ▼ button next to _CSV Export_), you can select what data you would like included in the exported `.csv` file.
You can add metadata, participant and transcript attributes, and layer annotations by clicking the checkbox for the data you would like to include.


The _Fields_ column is unique to the _CSV Export_ layer picker, and it allows you to include information about your search and the relative location for where your search matches were found.
_Database title_, _APLS version_, _Search name_, _Match ID_, and _URL_ are always included in the exported `.csv` file and cannot be toggled off.

{% comment %}TODO mention:
- Layer picker: hidden layers
- Layer picker: attribute prefixes
- Layer picker: "Show export names"
- "Include annotation start/end times" & relationship to peers; _(never)_ means the timing columns aren't even there
- Difference between (e.g.) `orthography` and `Match orthography` columns, when search is wider than one word. (Doesn't apply to word-internal multi-segment match.)
{% endcomment %}

The [participant attributes]({{ '/doc/participant-attributes' | relative_url }}), [transcript attributes]({{ '/doc/transcript-attributes' | relative_url }}), and [layers]({{ '/doc/layer-field-guide' | relative_url }}) are described on their respective field guide pages.
As with layer pickers on other pages, you can also hover over the names of each checkbox to make a brief tooltip description appear.

### Multiple peers

Layers that allow [horizontal peers]({{ '/doc/layer-typology#alignment-and-horizontal-peers' | relative_url }}) or [vertical peers]({{ '/doc/layer-typology#vertical-peers' | relative_url }}) will also display numeric boxes when you select them.
{% comment %}TODO also <span class="layer">segment</span> when the search pattern doesn't include a segment-scope layer{% endcomment %}
This box allows you to choose the number of peers to export, and how many columns they should be in.
Again, horizontal peers divide up a timespan (such as multiple <span class="layer">syllables</span> in a word), while vertical peers occupy an identical timespan (such as multiple possible <span class="layer">lemma</span>s for a word).

{: .note}
> This layer picker hides layer icons by default to save space, but you can click _Show layer icons_ to toggle them on.
> These icons have the same meaning as other APLS pages.
> Layers that allow [horizontal peers]({{ '/doc/layer-typology#alignment-and-horizontal-peers' | relative_url }}) have the {% include labbcat-icon.html src="alignment-2.svg" %} icon;
> layers that allow [vertical peers]({{ '/doc/layer-typology#vertical-peers' | relative_url }}) have the {% include labbcat-icon.html src="vertical-peers.svg" %} icon.

By default, this box displays `all`.
This means that all annotations will be exported in a single column for that layer, with peers separated by a space.

{: .try-it }
> 1. Go to the [<span class="apls-page">Search</span> page](https://apls.pitt.edu/labbcat/search).
> 1. Enter `read` into the <span class="layer">orthography</span> input field.
> 1. Click the _Search_ button and wait for the <span class="apls-page">Search results</span> page to appear.
> 1. In the _CSV Export_ options menu, select <span class="layer">morphemes</span>.
> 1. Click the _CSV Export_ button.
> 1. Open the `.csv` file when it finishes downloading.
>
> The `morphemes` column of the `.csv` will contain `readIRR read` in each row.
> This indicates that each match has two vertical-peer <span class="layer">morphemes</span> annotations: `readIRR` and `read`

If you enter an actual number into the box, APLS will export that many peers, each in their own column.
For example, if you enter `3` for <span class="layer">morphemes</span>, the exported `.csv` will have a `morphemes 1` column with each match's 1st <span class="layer">morphemes</span> vertical peer, a `morphemes 2` column with each match's 2nd, and `morphemes 3` with the 3rd.
If there are fewer peers in the layer for the match than the number in the numeric box, then the `.csv` will still contain the number of columns you specified but the columns will be empty.

{: .try-it }
> 1. Return to the <span class="apls-page">Search results</span> page from the previous try-it.
> 1. If you haven't already, select <span class="layer">morphemes</span> in the _CSV Export_ options menu.
> 1. Enter `3` into the numeric field for <span class="layer">morphemes</span>.
> 1. Click the _CSV Export_ button.
> 1. Open the `.csv` file when it finishes downloading.
>
> There are entries in the `morphemes 1` and `morphemes 2` columns of the `.csv`, but `morphemes 3` is empty.
> This is because the <span class="layer">morphemes</span> layer only has two vertical peers for each instance of the word _read_.

For layers that allow horizontal peers, if you've entered a number into the box, APLS will export **3** columns per peer: the annotation's label, its start time, and its end time.
These columns are named (for example) `part_of_speech 1`, `part_of_speech 1 start`, and `part_of_speech 1 end`.

{: .try-it }
> 1. Go to the [<span class="apls-page">Search</span> page](https://apls.pitt.edu/labbcat/search).
> 1. Enter `wouldn't` into the orthography input field.
> 1. Click the _Search_ button and wait for the <span class="apls-page">Search results</span> page to appear.
> 1. In the _CSV Export_ options menu, select <span class="layer">part_of_speech</span>.
> 1. Enter `2` into the numeric field for <span class="layer">part_of_speech</span>.
> 1. Click _CSV Export_.
> 1. Open the `.csv` file when it finishes downloading.
>
> You should see 6 columns corresponding to the <span class="layer">part_of_speech</span> layer: `part_of_speech 1`, `part_of_speech 1 start`, `part_of_speech 1 end`, `part_of_speech 2`, `part_of_speech 2 start`, and `part_of_speech 2 end`.

Layers that allow horizontal peers will also display unlocked lock icons ({% include labbcat-icon.html src="lock-unlocked.svg" deselected=true %}) on the sides of the annotation count selector.
If you click the lock icon (which changes it to {% include labbcat-icon.html src="lock-locked.svg" %}), APLS will export the annotation(s) for that layer to the start or end of the [targeted annotation]({{ '/doc/search-complex-patterns#searching-multiple-words' | relative_url }}).
You can use this to, for example, only export the last <span class="layer">syllables</span> annotation in each of the words matching your search pattern.

{:.note .no-collapse}
> The lock icons will restrict the exported data to **only** the peer at the start or end of the targeted annotation.
>
> This means that regardless of the number of annotations specified in the numeric box, using either of the lock icons will cause that layer to only export data for one peer.
> Selecting _both_ lock icons will cause that layer to export data only for annotations that do not have any [horizontal peers]({{ '/doc/layer-typology#alignment-and-horizontal-peers' | relative_url }}).
> <!-- Can do a try-it with orthography=`would(n't)?` -->

## Exporting utterances containing matches

Clicking the _Utterance Export_ button will download all the <span class="layer">utterance</span>s that contain the matches whose match checkboxes you've [selected](#exporting-matches).

You can export utterances in a variety of file formats, which all differ slightly in terms of what information they do or don't represent.
The default file format is [Praat] TextGrids (denoted by the icon {% include labbcat-icon.html src="text-praat-textgrid.png" %}).
TextGrids can represent most of the information that you'll likely want to know, and they are widely used by linguists.
You can choose a different file format in the options menu (that is, by clicking the ▼ button next to _Utterance Export_).

{: .note .no-collapse}
> The way that APLS formats exported transcripts and utterances is the same regardless of whether you're exporting them from the <span class="apls-page">Transcript</span>, <span class="apls-page">Transcripts</span>, or <span class="apls-page">Search results</span> pages.
> For more information about what exported transcripts look like and how layers are represented in different file formats, see the ["Viewing a transcript” documentation page]({{ '/doc/view-transcript#exporting-the-transcript' | relative_url }}).
{% comment %}TODO eventually have a subpage to export-data that lays out all the different file formats, and split some (but not all) of the content out from view-transcript#exporting-the-transcript.{% endcomment %}

Here's what it looks like when you search the <span class="layer">segment</span> layer for `f`, select match checkbox #1 & #2, click _Utterance Export_, and open the downloaded TextGrid in Praat:

{% include screengrab.html src="matches/textgrid-segment-f.png" %}

As you can see, there are 4 tiers: `Barbara Johnstone` (which corresponds to the <span class="layer">utterance</span> layer), `word - Barbara Johnstone` (corresponds to <span class="layer">word</span>), `segment - Barbara Johnstone` (<span class="layer">segment</span>), and `target - Barbara Johnstone` (discussed [below](#include-target-tier)).
By default, APLS will export the <span class="layer">utterance</span> and <span class="layer">word</span> layers, plus whichever layer(s) were included in your search pattern (in this case, <span class="layer">segment</span>).
<!-- The exception is <span class="layer">orthography</span>, which is deselected by default even if it's in your search pattern -->
<!-- "Layer(s) included in your search pattern" also means layers that didn't affect the search because you didn't touch their pattern inputs. -->
In the options menu, you can select which layer(s) you would like to include in the exported utterances.

{: .under-the-hood}
> You can select layers with phrase, word, or segment [scope]({{ '/doc/layer-typology#scope' | relative_url }}), but not span layers.
> This is because span layers' timespans can extend beyond a single <span class="layer">utterance</span>.
> If a span layer's annotation was included in the exported file, this might give the mistaken impression that it began or ended at the <span class="layer">utterance</span>'s start or end timepoint.

By default, APLS exports one file per <span class="layer">utterance</span>.
If multiple matches come from the same <span class="layer">utterance</span>, you'll have fewer files than matches.
We saw this in the previous screenshot, which contained two `f` <span class="layer">segment</span>s (in _information_ and _informal_), both of which were in the same file.
This is **not** the case if you select _Add prefixes to file names_.

{% comment %}As of LaBB-CAT 20261012.1814, there seems to be a bug with Utterance Export: If there are multiple participants in an utterance (i.e., overlap), only one will be exported, even if both have matches{% endcomment %}
{% comment %}As of LaBB-CAT 20261012.1814, if the match spans 2 utterances, then only the first utterance will be exported (even if the second word is targeted){% endcomment %}

### _Add prefixes to file names_

Let's say you want to run some automated process that involves comparing data in an [exported `.csv` file](#exporting-matches-to-csv) to exported utterances.
In that case, it might be convenient to have an easy way to match rows in the `.csv` to transcript-fragment files.
This is the purpose of the _Add prefixes to file names_ checkbox, which is deselected by default).

We saw in the previous section what happens when you search the <span class="layer">segment</span> layer for `f`, select match checkbox #1 & #2, and click _Utterance Export_ (**without** clicking _Add prefixes to file names_).
APLS exported 1 utterance: `CB01interview1__4.359-12.529.TextGrid`.
However, if we click _Add prefixes to file names_ then _Utterance Export_, we get a `.zip` folder containing **2** files: `00001-CB01interview1__4.359-12.529.TextGrid` and `00002-CB01interview1__4.359-12.529.TextGrid`.
Here's what the first one looks like when you open it in Praat:

{% include screengrab.html src="matches/textgrid-segment-f-prefix.png" %}

This TextGrid is almost identical to the previous screenshot, except for the `target - Barbara Johnstone` tier.
The previous TextGrid had one small `target - Barbara Johnstone` interval in _information_ and another in _informal_, corresponding to matches #1 & #2.
However, this TextGrid (with the `00001-` prefix) is only for match #1, so it doesn't have the small `target - Barbara Johnstone` interval in _informal_.

{: .note .no-collapse #zero-pad}
> APLS will "zero-pad" the match's result number based on the number of matches returned by that search.
> For example, the prefixes in this particular example have 4 leading `0`s because the search turned up a 5-digit number of matches ({{ num_matches.segment_f }}).

Finally, the _Audio Export_ option menu has an _Add prefixes to file names_ checkbox, too.
These checkboxes are linked, since if you want prefixes for one type of export, you probably want them for the other one, too.
For example, if you select the _Add prefixes to file names_ checkbox in the _Utterance Export_ option menu, APLS will automatically select that checkbox for _Audio Export_ (even if you don't have that option menu open).

### _Include "target" tier_

If the annotations [targeted]({{ '/doc/search-complex-patterns#searching-multiple-words' | relative_url }}) by your search pattern are short (like individual <span class="layer">segment</span>s), finding them visually in an exported utterance can be like reading a [_Where's Waldo?_ book](https://en.wikipedia.org/wiki/Where%27s_Wally%3F).
This is why the _Include "target" tier_ checkbox exists.
When this checkbox is selected, exported TextGrids include an additional `target` tier, in which targeted annotations are marked with an interval that is labeled with the match's result number.
(Like file-name prefixes, result numbers are [zero-padded](#zero-pad) so they're all the same number of digits.)

We've already seen these intervals in the previous two screenshots.
Here's what you'll see if you zoom into the interval marked `information` on the `word - Barbara Johnstone` tier:

{% include screengrab.html src="matches/textgrid-segment-f-zoom.png" %}

As you can see, the `f` in `information` is marked `00001`, meaning it's the targeted annotation within match #1.

_Include "target" tier_ is selected by default when you load the <span class="apls-page">Search results</span> page.
However, this option is currently only available for exporting utterances to the default Praat TextGrid format.

{% comment %}
It _is_ possible to just not specify a targeted annotation, in which case there won't be a target tier.
This can happen pretty easily; orthography's target icon is deselected by default.
However, if you search for a multi-word phrase and don't select an orthography target, it'll tag the first word as the target. Strange!
{% endcomment %}

## Exporting utterance audio files containing matches

Clicking the _Audio Export_ button will download `.wav` audio files for the <span class="layer">utterance</span> containing the matches you've [selected](#exporting-matches).
If there are multiple `.wav` files to export, APLS will package them in a `.zip` folder.

There is only one item in the _Audio Export_ option menu: an _Add prefixes to file names_ checkbox.
This works identically to [the same checkbox](#add-prefixes-to-file-names) in the _Utterance Export_ option menu.
Instead of exporting file names like `CB01interview1__4.359-12.529.wav`, with one file per <span class="layer">utterance</span>, selecting this checkbox exports file names like `00001-CB01interview1__4.359-12.529.wav`, with one file per (selected) match.
As mentioned above, these checkboxes are linked;
if you (de)select one, APLS will automatically (de)select the other.


## Exporting a list of matching words or annotations

Clicking the _Dictionary Export_ button will download a `.txt` (plain text) file containing a word list that is based on the search results, with the option of adding annotations from another layer.
(You can open `.txt` files in any standard text editor, like Windows Notepad or macOS TextEdit.)
The word list consists of every **unique** <span class="layer">orthography</span> annotation included in every match.
<!-- Note match, NOT target -->
For example, let's revisit our [earlier search](#browsing-matches) for `hobbies` on the <span class="layer">orthography</span> layer.
Here's what happens when you click _Dictionary Export_, and open the downloaded file in Notepad:

{% include screengrab.html src="matches/dictionary-orthography.png" %}

As you can see, the file consists of a single line, `hobbies`, since this is the only unique <span class="layer">orthography</span> annotation returned by our search.

{: .try-it }
> To find all unique words that follow the word _not_ in APLS:
> 1. Go to the [<span class="apls-page">Search</span> page](https://apls.pitt.edu/labbcat/search).
> 1. Enter `not` into the orthography input box.
> 1. Click the large {% include labbcat-icon.html src="add.svg" %} button on the right side of the pattern input to make the search one word wider.
> 1. Enter `.*` into the second orthography input box.
> 1. Click the _Search_ button and wait for the <span class="apls-page">Search results</span> page to appear.
> 1. Click the _Dictionary Export_ button and download the `.txt` to view the unique matches for the search.

The default for _Dictionary Export_ is the word list by itself.
However, in the _Dictionary Export_ options menu, you can choose to export a list of all the unique **combinations** of annotations (in both <span class="layer">orthography</span> and another layer) that exist within your search matches.
Here's what it looks like when you search <span class="layer">orthography</span> for `a|the`, click the ▼ button next to _Dictionary Export_, select _phonemes_ from the drop-down, click _Dictionary Export_, and open the downloaded file in Notepad:

{% include screengrab.html src="matches/dictionary-orthography-phonemes.png" %}

As you can see, there are 5 lines, each consisting of an <span class="layer">orthography</span> annotation and a <span class="layer">phonemes</span> annotation (in the [DISC phonemic alphabet]({{ '/doc/phonemic-transcription' | relative_url }})).
From this file, we can conclude that there are 3 different <span class="layer">phonemes</span> annotations for the word _a_ in APLS and 2 for _the_.
These are the only combinations of <span class="layer">orthography</span> and <span class="layer">phonemes</span> matched by this search;
for example, there aren't any instances of _the_ that have `1` (IPA /eɪ/) for their <span class="layer">phonemes</span> annotations.

{: .note}
> The layers that are available for _Dictionary Export_ are those that have word [scope]({{ '/doc/layer-typology#scope' | relative_url }}) and complete interval [alignment]({{ '/doc/layer-typology#alignment-and-horizontal-peers' | relative_url }}).

This example also illustrates one way a word list might be useful: for checking whether you need to refine your search pattern.
The reason _a_ has `Q` (IPA /ɑ/) as a possible pronunciation in APLS is phrases like _a capella_ or _a la mode_.
This suggests that if you're only interested in _a_ as an indefinite article (as in the phrase _a boy_), you might want to add a <span class="layer">part_of_speech</span> condition to your search pattern.
{% comment %}Not the best example? Cursory examinations of the _a_ tokens that have `Q` for phonemes, and of the _a_ tokens that have `DT` for part_of_speech, suggest that both are wrong.{% endcomment %}

These [layer]({{ '/doc/layer-field-guide' | relative_url }}) options will include the information that is **present** for that layer.
This means that if there is not any information in the selected layer for your search matches, then the _Dictionary Export_ `.txt` will not include that match in the file.

{: .try-it }
> To find words that start with _cranberry_ and have a custom DISC pronounciation on the <span class="layer">pronounce</span> layer:
> 1. Go to the [<span class="apls-page">Search</span> page](https://apls.pitt.edu/labbcat/search).
> 1. Enter `cranberry.*` into the orthography input field.
> 1. Click the _Search_ button and wait for the <span class="apls-page">Search results</span> page to appear.
> 1. Click the ▼ button next to _Dictionary Export_ and select <span class="layer">pronounce</span>.
> 1. Click the _Dictionary Export_ button and download the `.txt` to view the unique matches for the search that have information on the <span class="layer">pronounce</span> layer.
> - The `.txt` file should not have entries for words like "cranberry" or "cranberry's" because those words don't have a custom DISC pronounciation in APLS.

Finally, unlike the other export options on the <span class="apls-page">Search results</span> page, _Dictionary Export_ is **not** affected by which match checkboxes are selected or deselected.

{% include linklist.html %}
