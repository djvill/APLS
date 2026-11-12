---
synced:
  layer_id: 89
  short_description: The word's part(s) of speech
  alignment: sub-interval
  project: syntax
  parent: word
  peers: yes
  vertical_peers: no
  data_type: text
  layer_manager: StanfordPosTagger
  scope: word
  transcripts_exportable: yes
  matches_exportable: yes
  searchable: regex
  search_numValidLabels: 42
  search_targetable: word
  transcript_selectable: yes
  export_includeCounts: yes
  export_includeAnchorSharing: yes
  color_hex: '#7efe6d'
  num_annotations: 538135
  extra: (none)
last_sync_modified_date: 2026-02-09T12:37:57-0500
notation:
  primary: NLP4J part-of-speech tags
  missing: Word is redacted or an incomplete word
inputs:
  - input: orthography
    type: layer
  - input: Stanford POS Tagger
    type: algorithm
segment_dependent: no
versions:
  first_appeared: 0.1.1
  last_updated: 0.1.2
color: light green
last_modified_date: 2026-11-12T09:24:46-05:00
---


{% comment %}
### How it's generated

1. The {{ page.inputs[1].input }} is run on all <span class="layer">{{ page.inputs[0].input }}</span> annotations in a single <span class="layer">turn</span>, **excluding** redacted speech (`___`) and incomplete words (ending with `~`)
   - Version 4.2.0, with the "english-caseless-left3words-distsim.tagger" model
{% endcomment %}
