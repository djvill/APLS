---
title: Exporting data
contributors: [Dan Villarreal, Jack Rechsteiner]
permalink: /doc/export-data
parent: How to use APLS
nav_order: 60
has_toc: no
last_modified_date: 2026-10-27T13:21:38-04:00
---

# {{ page.title }}
{:.no_toc}

After you've explored APLS, conducted a search, and found data you're interested in, the next thing you'll probably want to do is export that data out of the corpus for further analysis.

This page is meant to help you understand what you can export and how you can export it after you've conducted a [search]({{ '/doc/search' | relative_url }}) or have a [search results `.csv` file](#csv-export).
If you're unfamiliar with searching APLS, you should start with the [Searching the corpus]({{ '/doc/search' | relative_url }}) documentation and return here after you've completed a search.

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
- The <span class="keyterm">header</span> (highlighted in **blue**{:.hl-2} above). This is where you can...
  - [View metadata on your search](#viewing-metadata-on-your-search)
- The <span class="keyterm">context selector</span> (highlighted in **green**{:.hl-3} above). This is where you can...
  - [Browse matches](#browsing-matches)
- The <span class="keyterm">"more matches" buttons</span> (highlighted in **purple**{:.hl-4} above). This is where you can...
  - [Browse matches](#browsing-matches)
- The <span class="keyterm">export menu</span> (highlighted in **orange**{:.hl-5} above). This is where you can...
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

## Viewing metadata on your search

## Browsing search results

The header at the top of the screen displays the search that was conducted.
The syntax for these searches is the layer that was searched followed by the pattern that the layer was searched for.

The first piece of information below the search header is the number of match results and the total duration of the utterances containing the matches.

Below the total results information are two options:
- A checkbox to de-select all results (all results are selected by default)
- A drop-down menu allowing you to select how much context to show before/after the match
  - The context for a match will never extend beyond the utterance that contains the match.
    For example, if a match occurs at the end of an utterance, then the context options will never show words that come after the match (even if there is an utterance after the utterance containing the match).

{:.note .no-collapse}
> These options affect what is included in your data export, in addition to affecting what is displayed on the <span class="apls-page">Search results</span> page.
  
Below these options are rows for each match, which contain a few different pieces of information.

{% include screengrab.html src="matches/rows1.png" %}

Each match is given a row number to identify that match.
Individual matches can be selected using the checkbox next to the match if you de-select the _Select all results_ checkbox.

The heading of each row contains the name of the transcript containing the match, followed by the speaker of that utterance.
Search results are grouped by transcript first and speaker second.

Below the row heading is the match for the search highlighted in yellow, with the surrounding words displayed on both sides of the match (if there are surrounding words to display).
Clicking the text of the match will take you directly to the location for that match in the transcript that contains it.

If you search has more than 20 matches, the <span class="apls-page">Search results</span> page will initially only display the first 20 matches.
You can display more results by clicking the `n More Matches` or `n Remaining Matches` buttons at the bottom of the results list.

## Viewing matches in-context in their transcript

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
