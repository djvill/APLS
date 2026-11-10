---
title: Coding tokens
permalink: /doc/code-tokens
parent: How to use APLS
nav_order: 65
has_toc: false
last_modified_date: 2026-11-10T10:26:35-05:00
---

# {{ page.title }}
{:.no_toc}

The linguistic subfield of language variation and change studies <span class="keyterm">linguistic variables</span>: speakers' choices between multiple linguistic forms that exist in the same linguistic environment.
For example, some speakers of Pittsburgh English pronounce the /aw/ vowel (the vowel sound in words like _out_ and _downtown_) more like "ah" (stereotyped as "_aht_" and "_dahntahn_").
The multiple forms of the /aw/ variable ("aw" and "ah") are known as <span class="keyterm">variants</span>.
In order to research this variable, a researcher has to listen to every token of /aw/ and manually identify whether the speaker pronounced it as "aw" or "ah".
This process, which is called <span class="keyterm">coding</span>, is often tedious and time-consuming.

Fortunately, APLS makes coding much easier and faster.
On this page, we'll discuss three common coding scenarios:

- Variables for which codes can be [extracted from annotations](#coding-tokens-by-extracting-annotations) without you needing to manually code tokens
  - In some cases, you may need to [categorize or relabel annotations](#categorizing-and-relabeling-annotations)
- Variables that can be coded based on the [text of the transcript](#coding-tokens-by-reading-context) alone
- Variables for which you need to [listen to transcript audio](#coding-tokens-by-listening-to-audio) in order to code them
  
  {: .note .no-collapse}
  > This is often the most challenging of the three coding scenarios.
  > To make it easier and faster, we've created a program, [`CodeTokens.praat`]({{ '/doc/codetokens-praat-script' | relative_url }}).

While this page focuses mosly on coding variants, these scenarios can also apply to [predictors](#coding-predictors).
Not covered on this page is [measuring tokens' acoustic properties]({{ '/doc/extract-acoustics' | relative_url }}), which you might want to do instead of (or in addition to) coding them.

{: .note .no-collapse}
> If you haven't yet, read the documentation section on [searching the corpus]({{ '/doc/search' | relative_url }}) and the page on [exporting data]({{ '/doc/export-data' | relative_url }}) before reading this page.

{% include page_toc.html collapsible=true %}

## The coding workflow

The coding (and data analysis) workflow usually looks something like this:

1. Create a [search]({{ '/doc/search' | relative_url }}) where each match is one token of the variable you're interested in, for the participants and/or transcripts in your sample.
   - This can take some trial and error!
1. [Export search results to CSV]({{ '/doc/export-data#exporting-matches-to-csv' | relative_url }}).
   - If [coding by listening to audio](#coding-tokens-by-listening-to-audio), export [utterances as Praat TextGrids]({{ '/doc/export-data#exporting-utterances-containing-matches' | relative_url }}) and [audio files]({{ '/doc/export-data#exporting-utterance-audio-files-containing-matches' | relative_url }}) as well.
1. If needed, enter codes in a new CSV column.
   - CSVs can be read and edited in spreadsheet programs like Microsoft Excel, Numbers for Mac, or Google Sheets.
   - If coding by listening to audio, you can use the [`CodeTokens.praat` Praat script](#codetokens_praat) to make this much faster.
1. If needed, [code predictors](#coding-predictors) (aka independent variables or constraints) in new CSV columns.
   
   At this point, you should have a CSV file that has:
   - One row per token of the variable you're interested in
   - One column with variant codes
   - One column per predictor you want to use in your analysis
   - Any other columns you want
   
   This will enable you to:
1. Use a program like Excel or R for statistical modeling and/or data visualization.


## Coding tokens by extracting annotations

In this scenario, annotations that are already in APLS provide the codes.
This works well for many lexical variables (like _slippy_ vs. _slippery_), morphological variables (like _don't_ vs. _doesn't_), and syntactic variables (like _will_ vs. _going to_ vs. _gonna_).
In each of those cases, you can export annotations that are on the <span class="layer">orthography</span> layer.

{: .note}
> If you want to use <span class="layer">orthography</span> annotations for your codes, consult the [APLS transcription convention]({{ '/doc/transcription-convention#spelling' | relative_url }}) to understand which distinctions the <span class="layer">orthography</span> layer does or doesn't make.
> For example, transcribers were permitted to use some [colloquial spellings]({{ '/doc/transcription-convention#colloq-spellings' | relative_url }}), such as _gonna_;
> as a result, you can extract _will_ vs. _going to_ vs. _gonna_ codes from <span class="layer">orthography</span> annotations.
> However, transcribers were [**not** permitted]({{ '/doc/transcription-convention#dict-form' | relative_url }}) to use "eye dialect" spellings like _warsh_ or _jumpin'_, so you can't get those distinctions from <span class="layer">orthography</span> annotations.

In some cases, you still might need to categorize or relabel exported annotations into variants in order to get your codes.
For example, if you're looking at a set of "Pittsburghese" lexical items, you might need to create a new CSV column that categorizes some <span class="layer">orthography</span> annotations as `Pittsburgh` (such as _slippy_, _nebby_, _sweeper_) and others as `non-Pittsburgh` (such as _slippery_, _nosey_, _vacuum_).
This is easier to do if you use a formula in a spreadsheet program like Excel or a programming language like R, as [discussed below](#categorizing-and-relabeling-annotations).

With these variables, the tricky thing isn't coding, it's figuring out which forms are actual tokens of the variable vs. unrelated forms.
This description of which forms count as tokens of the variable is known as the <span class="keyterm">variable context</span> or envelope of variation.
In some cases, you can encode the variable context in your search pattern.
For example, if you're investigating English future-tense variation (_will_ vs. _going to_ vs. _gonna_), you'll want to exclude forms that aren't in the future tense (like "a strong will" or "going to the store").
In this particular example, you can use the <span class="layer">part_of_speech</span> layer to only include _will_ tokens that are modal verbs (<span class="layer">part_of_speech</span> `MD`) and _going to_ tokens where the _to_ is an infinitival marker (<span class="layer">part_of_speech</span> `TO`).

In other situations, you might have to consult the [context of the words in the transcript](#coding-tokens-by-reading-context) to manually include or exclude matches.
For example, let's say you're investigating variation in how speakers mark 3rd-person singular present-tense verbs (such as _he wants_ vs. _he want_).
For this variable, tokens of _want_ with non-3rd-person-singular subjects (like _you want_) are outside of the variable context, because these don't vary with _wants_ (that is, speakers who say _he want_ don't also say _you wants_).
Because APLS doesn't currently have a layer that encodes the subject of a verb, you'll need to read the transcript to see which tokens of _want_ actually have a 3rd-person singular subject.

### Not for phonological variables

This scenario generally **doesn't** apply to phonological variables (like [ɪŋ] vs. [ɪn] endings in words like _working_ or _something_).
Instead, these variables need to be coded by [listening to audio](#coding-tokens-by-listening-to-audio).

This is because annotations on [phonological layers]({{ '/doc/layer-typology#data-type' | relative_url }}) like <span class="layer">segment</span> are **phonemic, not phonetic**.
To generate the <span class="layer">segment</span> layer, APLS first uses [<span class="keyterm">pronouncing dictionaries</span>]({{ '/doc/custom-dictionary' | relative_url }}) to match each word's <span class="layer">orthography</span> annotation to a phonemic representation (like /ˈwɝɹkɪŋ/ for _working_, /ˈsʌmθɪŋ/ for _something_), then uses the [HTK] algorithm to find the start and end time of each of these sounds.
While some <span class="layer">orthography</span> annotations have multiple phonemic representations in the dictionary, this is restricted to homophones (like _desert_ as /dəˈzɝt/ vs. /ˈdɛzɚt/) or reduced vs. unreduced pronounciations of highly common words (like _to_ as /tə/ vs. /ˈtu/).
As a result, _working_ and _something_ are always represented in APLS as ending with /ɪŋ/, regardless of whether the speaker said [wɝɹkɪ**ŋ**] or [wɝɹkɪ**n**].

{% comment %}
#### Why not phonetic representations?
{: .no_toc}

While this "phonemic, not phonetic" principle may seem inconvenient, it has several benefits:

- It's easier to search for patterns. If you're interested in where speakers could have chosen one form or another, it's easier to search for a single phonemic form rather than several possible phonetic forms. This is especially the case where one form involves deletion. For example, <!-- CSD: how do you tell the difference between words that have an underlying cluster vs. don't? -->
  - <!-- Principle of Accountability -->
- <!-- Using phonetic representations would mean we need to create a 'variant dictionary'. This has been investigated via individual variables, but there are many possible variables and accounting for them all at the same time is hard. By sticking to phonemes, we don't have to exhaustively define all the possible variables or their variants ahead of time -->
  - <!-- The variants point is especially crucial. We might not know variants ahead of time, and even if we do, different users will have different levels of granularity. Variants != narrow phonetic transcriptions. By going with phonemes, we say "we're not worried about narrowness" -->
- <!-- For vowels, this wouldn't be compatible with how sociophonetics is currently done. While older approaches would've coded /aw/ as different narrow phonetic transcriptions, nowadays you just measure the formants for /aw/ -->
- <!-- It's not clear how well these work. See my NWAV 2024 presentation. -->
- <!-- Simplifies the task of transcription by separating 'coding while transcribing' -->
- <!-- APLS isn't meant to be static. Codes can be contributed by users to save future users' effort -->
- <!-- Representing narrow transcriptions would require a different notation system than DISC -->
{% endcomment %}

### User-contributed codes

{% assign user_contrib = site.layers | where_exp: "item", "item.synced.project == 'user_contrib'" %}

APLS currently contains {{ user_contrib.size }} layer{% if user_contrib.size > 1 %}s{% endif %} that consist{% if user_contrib.size == 1 %}s{% endif %} of user-contributed annotations: {% for layer in user_contrib -%}
<span class="layer">{{ layer.path | remove: "_layers/" | remove: ".md" }}</span>
{%- if forloop.length == 2 and forloop.rindex == 1 %} and {% endif -%}
{%- if forloop.length > 2 and forloop.rindex > 1 %}, {% endif -%}
{%- if forloop.length > 2 and forloop.rindex == 1 %}, and {% endif -%}
{%- endfor %}.
{% if user_contrib.size > 1 %}These layers{% else %}This layer{% endif %} can be found in the `user_contrib` [project]({{ '/doc/layer-typology#project' | relative_url }}).
However, don't just take these codes at face value;
they may represent different decisions than you (or other researchers) would have made about which tokens to include in the variable context, how many variants there are, coding criteria, and even the codes of individual tokens.
If you want to use a user-contributed layer, carefully read its description in the layer field guide (linked above), and consider recoding a randomly selected subset of codes to check your agreement with the original coder(s).

## Coding tokens by reading context

In this scenario, coding is done manually by looking at the context of the words in the transcript.
In the previous scenario, the codes come from the **form** of the token (that is, the annotation);
in this scenario, the codes come from the **meaning or function** of the token.
This works well for variables such as _like_, which can be a verb on its own ("I would like that"), part of the quotative verb _be like_ ("she was like, 'what do you mean?'"), a preposition ("things like that"), a subordinating conjunction ("like I said"), or a discourse particle ("my like role model").

On the <span class="apls-page">Search results</span> page, you can use the [context selector]({{ '/doc/export-data#context-selector' | relative_url }}) to view the entire text of the <span class="layer">utterance</span> that contains each token.
Here's what that looks like for a simple search for `like` on the <span class="layer">orthography</span> layer (with the _Only include matches from the main participant in a transcript_ [match option]({{ '/doc/search-filters-and-options#match-options' | relative_url }}) selected):

{% include screengrab.html src="matches/context-utterance.png" %}

Then you can enter codes in a new column in your results CSV file.
If you're using Windows, you can use [Snap](https://support.microsoft.com/en-us/windows/snap-your-windows-885a9b1e-a983-a3b1-16cd-c531795e6241) to put your browser and CSV file side-by-side:

{% include screengrab.html src="matches/coding-side-by-side.png" %}

You might also find it convenient to hide columns in the CSV file ([Excel instructions](https://support.microsoft.com/en-us/office/hide-or-show-rows-or-columns-659c2cad-802e-44ee-a614-dde8443579f8)) so you can make sure you're coding the correct row:

{% include screengrab.html src="matches/coding-side-by-side-hide.png" %}

{: .note}
> Don't delete columns---you might want them later!
> Hide them instead.

Since the `Before Match`, `Text`, and `After Match` columns show the same search context that's on the <span class="apls-page">Search results</span> page, you can use only the CSV file if you don't want to use multiple windows.
This can be useful if you have a lot of tokens to code and can't count on internet access the whole time.
That said, it does take some tweaking of the display settings to look nice.
Here's what it looks like in Excel when you hide all columns except those three and the coding column, adjust the column widths, select [Wrap text](https://support.microsoft.com/en-us/office/wrap-text-in-a-cell-in-excel-2a18cff5-ccc1-4bce-95e4-f0d4f3ff4e84) so the whole context is visible when it's long, and adjust row heights so they're not too tall:

{% include screengrab.html src="matches/coding-just-in-csv.png" %}

{: .note}
> If you want to return to the <span class="apls-page">Search results</span> page interface after you've closed APLS, you can reupload your CSV file to the <span class="apls-page">Extract data based on search results</span> page (<https://apls.pitt.edu/labbcat/matches/upload>).
{%- comment %}TODO point this to the relevant page/section once it's built{% endcomment %}


### Viewing tokens on the <span class="apls-page">Transcript</span> page

In some cases, you may need more context than is available on the <span class="apls-page">Search results</span> page or in the `Before Match`/`After Match` CSV columns.
For example, the third _like_ search result is ambiguous without knowing what comes after "like at home here".
Clicking on a <span class="keyterm">match link</span> on the <span class="apls-page">Search results</span> page will open the <span class="apls-page">Transcript</span> page in a new tab and highlight/scroll to that token.
Here's what it looks like when you click the third _like_ match link:

{% include screengrab.html src="transcript/matches.png" %}

As you can see, the _like_ in "like at home here" has been highlighted in yellow.
The next _like_ token (in "like this is home") has been highlighted in green, and if you scroll elsewhere in the transcript, you'll see other _like_ tokens highlighted in green too.
If you're working with a CSV, you can access these links in the `URL` column.

{: .under-the-hood}
> Like on the <span class="apls-page">Search results</span> page, the CSV `URL` links open the <span class="apls-page">Transcript</span> page, scroll to that token, and highlight it in yellow.
> However, other tokens aren't highlighted in green.
> This is because of the same reason that [the <span class="apls-page">Search results</span> page can't be permalinked]({{ '/doc/export-data#the-search-results-page-cant-be-permalinked' | relative_url }}).
> Highlighting other tokens requires APLS to save stored data on <span class="keyterm">search tasks</span>, and once a user closes the <span class="apls-page">Search</span> or <span class="apls-page">Search results</span> page, APLS cleans out the stored search task data to save server space.

Occasionally, even reading tokens on the <span class="apls-page">Transcript</span> page may not be enough to tell the difference between two functions of _like_, and you need to hear the speaker's intonation and speech rhythm to code a token.
In that case, you can listen to the token in context by playing the utterance audio from the [word menu]({{ '/doc/view-transcript#listening-to-the-transcript' | relative_url }}).

## Coding tokens by listening to audio

In this scenario, coding is done manually by listening to how speakers produce tokens of a variable.
This is known as <span class="keyterm">auditory coding</span>.
Auditory coding works well for phonological variables (like [ɪŋ] vs. [ɪn] endings in words like _working_ or _something_) and suprasegmental variables (like creaky voice vs. modal voice).
In other words, auditory coding is necessary for coding variables where the different variants don't correspond to annotations in APLS and can't be determined from reading the transcript.
(See above for [why phonological annotations are phonemic, not phonetic](#not-for-phonological-variables).)

One way to do auditory coding in APLS would be to [open each search result on the <span class="apls-page">Transcript</span> page](#viewing-tokens-on-the-transcript-page) and use the [word menu]({{ '/doc/view-transcript#listening-to-the-transcript' | relative_url }}) to play just the utterance that contains the token.
But we've created a faster way: `CodeTokens.praat`.
`CodeTokens.praat` is a program (running within [Praat]) that makes coding faster and easier by seamlessly integrating with the APLS <span class="apls-page">Search results</span> page, playing tokens one-at-a-time, providing a graphical user interface for selecting variants, and writing your codes to a CSV file:

{% include screengrab.html src="code-tokens/coding-screen.png" %}
{% comment %}TODO make this a gif{% endcomment %}

To learn more, visit the [`CodeTokens.praat` documentation page]({{ '/doc/codetokens-praat-script' | relative_url }}).


## Coding predictors

The same token-coding scenarios discussed above apply to coding predictors (aka independent variables or constraints):

- Coding predictors by [extracting annotations](#coding-tokens-by-extracting-annotations). Works well when the predictor can come:
  - Directly from annotations on an APLS layer (like <span class="layer">frequency_in_corpus</span>) or attribute (like <span class="participant-attr">gender</span>)
  - From relabeled annotations (like providing nicer labels for <span class="layer">stress</span> markers or <span class="layer">part_of_speech</span> tags)
  - From categorized annotations (like categorizing <span class="layer">morphemes</span> annotations into `past tense` vs. `non-past tense`, or putting <span class="layer">speech_rate</span> annotations into bins like `fast`, `medium`, and `slow`)
  
  {: .note}
  > Unlike coding tokens, this scenario **can** apply to phonological predictors, as long as the predictor is defined on the level of [phonemes rather than surface representations](#not-for-phonological-variables).
  > For example, in American English, the vowel /u/ (as in _goose_) is often pronounced with the tongue further forward in the mouth when the preceding sound is a coronal consonant like /t/ than a non-coronal consonant like /p/.
  > You can get this information by categorizing <span class="layer">prec_segment</span> annotations into `coronal` vs. `non-coronal`.
  
- Coding predictors by [reading context](#coding-tokens-by-reading-context). Works well for predictors that are difficult to extract from APLS annotations, on the level of:
  - Discourse (like topic or [stance](https://doi.org/10.1093/acprof:oso/9780195331646.003.0008)) <!-- Alternatively https://web.stanford.edu/~eckert/PDF/kiesling2009.pdf -->
  - Syntax (like the subject of a verb)
- Coding tokens by [listening to context](#coding-tokens-by-listening-to-audio). Works well for predictors that require listening on the level of:
  - Segmental phonology (like whether the vowel in the _-ing_ ending is [ɪ] or [i])
  - Suprasegmentals (like creaky voice vs. modal voice)
  - Discourse (like whether a speaker is being sarcastic)
- Measuring predictors by [extracting acoustic properties]({{ '/doc/extract-acoustics' | relative_url }}) of each token. Works well for measurable predictors like pitch

## Categorizing and relabeling annotations

As mentioned above, some variables or predictors can be coded by extracting annotations directly from APLS;
while some of these can be used as-is, others need to be categorized or relabeled.
Here are some examples:

- Categorizing: Labeling <span class="layer">orthography</span> annotations as either `Pittsburgh` (such as _slippy_, _nebby_, _sweeper_) or `non-Pittsburgh` (such as _slippery_, _nosey_, _vacuum_)
- Categorizing: Putting <span class="layer">speech_rate</span> annotations into bins like `fast` and `slow`
- Relabeling: Replacing <span class="participant-attr">education</span> annotations (such as `HS`, `BA`, and `> BA`) with longer descriptions (such as `high school`, `undergraduate`, and `graduate`).

All of these tasks can be accomplished more quickly and easily with a spreadsheet program like Excel or a programming language like R.

To illustrate these processes, we'll search the <span class="layer">orthography</span> layer for the pattern `slippy|nebby|sweeper|slippery|nosey|vacuum`, with the _Only include matches from the main participant in a transcript_ match option selected.
Then we'll export the CSV with all pre-selected metadata fields/attributes/layers, plus <span class="participant-attr">education</span>, participant <span class="participant-attr">speech_rate</span>, and phrase <span class="layer">speech_rate</span>.
Here's what that CSV looks like in Microsoft Excel:

{% include screengrab.html src="code-tokens/csv-pre-relabeling-categorizing.png" %}

{: .note}
> We'll demonstrate these relabeling and categorizing steps in Microsoft Excel, but the steps are very similar in other spreadsheet programs.
> In particular, the Excel functions that we describe (`SWITCH`, `IF`, and `ISBLANK`) all exist in Google Sheets and Numbers for Mac.

### Relabeling annotations

To relabel the `participant_education` column (column `N` in the above screenshot), we'll first add a new column to its right.
In Excel, you can click on the column header `O`, then press either `Ctrl Shift +` (Windows) or `Cmd Shift +` (Mac) to add a new blank column after `participant_education`.
We'll add a new column name in cell `O1`: `education_labeled`.
Here's what that looks like:

{% include screengrab.html src="code-tokens/csv-new-column-o.png" %}

At this point, we'll also [hide columns](https://support.microsoft.com/en-us/office/hide-or-show-rows-or-columns-659c2cad-802e-44ee-a614-dde8443579f8): all but `Speaker`, `participant_education`, and `education_labeled`.
This is just for demonstration purposes;
you don't have to do this when you relabel or categorize columns.
Here's what that looks like:

{% include screengrab.html src="code-tokens/csv-hide-columns.png" %}

Then we can use a [formula](https://support.microsoft.com/en-us/excel/get-started/overview-of-formulas-in-excel) to tell Excel how to fill in the values of the new `education_labeled` column.
In particular, we'll tell the [`SWITCH` function](https://support.microsoft.com/en-us/excel/functions/switch-function) to look in the `participant_education` column and how to relabel the codes in that column.
Here's what it looks like if you select cell `O2` and type `=SWITCH(N2, "HS", "high school", "BA", "undergraduate", "> BA", "graduate", "")`:

{% include screengrab.html src="code-tokens/csv-relabel-formula-1.png" %}

As you can see, cell `N2` is highlighted in blue because it's being referred to in the formula.
If you press `Enter`/`Return`, Excel will evaluate the formula in cell `O2`, returning `undergraduate`:

{% include screengrab.html src="code-tokens/csv-relabel-formula-2.png" %}

As you can see, cell `O2` shows `undergraduate`;
when `O2` is highlighted, the formula bar (above the column headers) shows the `=SWITCH(...` formula.
You can edit this formula as needed and press `Enter`/`Return` to have Excel re-evaluate it.

If you select `O2` again and double-click the small square in the bottom-right corner (the [fill handle](https://www.datacamp.com/tutorial/fill-handle-excel)), it will apply this formula to the rest of the cells in the column:

{% include screengrab.html src="code-tokens/csv-relabel-formula-3.png" %}
{% comment %}TODO retake this after double-clicking O3 to show that the formula has automatically adjusted the row. Or maybe don't, because it's obvious that the formula does what we expect in that regard!{% endcomment %}

{: .note .no-collapse}
> While you can use formulas to edit CSV files while Excel is open, only the evaluated **values** are saved, **not the formulas**.
> As a result, if you close Excel and reopen the CSV file, you'll only be able to see the values.
> For example, cell `O2` now shows just `undergraduate` in both the cell and the formula bar:
>
> {% include screengrab.html src="code-tokens/csv-just-value.png" %}
>
> If you want to save the formulas as well as the values, do one of the following:
> - Save the CSV file as an `.xlsx` file instead, which preserves formulas.
>   - If you want to [re-upload the file to APLS]({{ '/doc/extract-with-csv' | relative_url }}), you'll need to convert it back to CSV.
> - Keep a "README" file on your computer, along with the other files for your project, that describes the steps needed to reproduce your data preparation and analysis.
>   - In our opinion, this is the better option! If you have two files, both named `results`, it's easy to lose track of which one is the "real" one. Always remember [your most important collaborator](https://statmodeling.stat.columbia.edu/2014/12/31/closest-collaborator-cant-talk/).

### Categorizing annotations

Now, let's categorize <span class="layer">orthography</span> annotations as either `Pittsburgh` (such as _slippy_, _nebby_, _sweeper_) or `non-Pittsburgh` (such as _slippery_, _nosey_, _vacuum_) in a new `word_localness` column.
Like we did with [relabeling](#relabeling-annotations-in-excel) <span class="participant-attr">education</span>, we can use the `SWITCH` function.
Here's what it looks like if you select `V2` and type `=SWITCH(U2, "slippy", "Pittsburgh", "nebby", "Pittsburgh", "sweeper", "Pittsburgh", "slippery", "non-Pittsburgh", "nosey", "non-Pittsburgh", "vacuum", "non-Pittsburgh", "")`:

{% include screengrab.html src="code-tokens/csv-categorize-formula-1.png" %}

And here's what it looks like if we press `Enter`/`Return`, then double-click the fill handle to apply the formula to the rest of the column:

{% include screengrab.html src="code-tokens/csv-categorize-formula-2.png" %}

Another example of categorizing is taking continuous measurements from a [numeric layer]({{ '/doc/layer-typology#data-type' | relative_url }}) and putting them into a smaller number of categories (also called "binning").
Sometimes, binning a continuous measure can be useful for analyzing and/or visualizing patterns in data.
In this case, we'll create a `relative_speech_rate` column by comparing the <span class="layer">speech_rate</span> of the <span class="layer">utterance</span> in which each token was found to the participant's overall <span class="participant-attr">speech_rate</span> across all their utterances.
If the utterance <span class="layer">speech_rate</span> is greater (faster) than the participant's overall <span class="participant-attr">speech_rate</span>, we'll say the `relative_speech_rate` is `fast`;
otherwise, we'll say it's `slow`.

First, we'll create a new `relative_speech_rate` column to the right of `speech_rate`.
Then, we'll create a formula using the [`IF` function](https://support.microsoft.com/en-us/excel/functions/if-function), which fills in one of two values based on a true-false statement (one value if the statement is true, the other if it's false).
Specifically, we'll select cell `R2` and type `=IF(Q2 > P2, "fast", "slow")`:

{% include screengrab.html src="code-tokens/csv-categorize-formula-3.png" %}

As you can see, Excel is using two different colors to highlight the two cells that the formula refers to: `P2` and `Q2`.

Here's what it looks like if we press `Enter`/`Return`, then double-click the fill handle to apply the formula to the rest of the column:

{% include screengrab.html src="code-tokens/csv-categorize-formula-4.png" %}

<!-- In row 13, 4.7855 is fast for CB06, but would've been slow for CB01. This is actually pretty useful; we want to capture speech rate relative to the speaker's baseline. -->

However, we've got a bit of a problem here.
The token in row `10` is being marked as `slow` even though there's no `speech_rate` in cell `Q10`.
This is because the statement "this token's `speech_rate` is greater than its `participant_speech_rate`" (`Q10 > P10`) is false---even though the **reason** it's false is that this token doesn't **have** a `speech_rate`.
In other words, Excel doesn't have the situational awareness to know that the comparison `Q10 > P10` is meaningless because `Q10` is blank.

{: .note}
> As a [segment-dependent layer]({{ '/doc/layer-typology#segment-dependency' | relative_url }}), <span class="layer">speech_rate</span> has missing annotations for any utterance without <span class="layer">segment</span> annotations.

To deal with blanks, we need Excel to compare `speech_rate` to `participant_speech_rate` only if `speech_rate` is not blank.
We do this by **wrapping** the original `IF(...)` statement (without the leading `=`) in another `IF`;
within this "wrapper" `IF`, we use the [`ISBLANK` function](https://support.microsoft.com/en-us/excel/functions/is-functions) to check for a blank `speech_rate`.
Putting it all together, the formula is `=IF(ISBLANK(Q2), "", IF(Q2 > P2, "fast", "slow"))`:

{% include screengrab.html src="code-tokens/csv-categorize-formula-5.png" %}

As you can see, in all the rows with blanks in the `speech_rate` column are also blank for `relative_speech_rate`.

{: .note}
> Let's say instead of putting `relative_speech_rate` into two bins, you wanted to just calculate a ratio of utterance <span class="layer">speech_rate</span> to participant <span class="participant-attr">speech_rate</span>.
> In this case, you would just replace the inner `IF` with an arithmetic expression: `=IF(ISBLANK(Q2), "", Q2 / P2)`.

{% include linklist.html %}
