# Widgets that change which passage is displayed
<small>* denotes a new widget</small>
## Hierarchical text navigation
_To be backported from [scaife-viewer/scaife-viewer](https://github.com/scaife-viewer/scaife-viewer)_
- Ancestors
- Children
- Passage Reference (including range support)
## Text Search (intimately tied to search infrastructure)
_TBD_
## Library
_TBD_
## Custom TOC (Reading lists, alternative chunking, publisher-specific metadata)
_TBD_

# Widgets that give further information about a passage
## Generic information:
- CTS URN _(backport from [scaife-viewer](https://github.com/scaife-viewer/scaife-viewer/blob/dev/static/src/js/reader/widgets/WidgetPassageLinks.vue))_
- *Work Metadata (including credits).
  - Currently displays: Work title, work URN.
## Export
- Export Passage _(backport from [scaife-viewer](https://github.com/scaife-viewer/scaife-viewer/blob/dev/static/src/js/reader/widgets/WidgetPassageExports.vue))_

## Text display controls
- ~Text Size _(backport from [scaife-skeleton](https://github.com/scaife-viewer/scaife-skeleton/tree/master/src/components/widgets/text-size))_~
- ~Text Width _(backport from [scaife-skeleton](https://github.com/scaife-viewer/scaife-skeleton/tree/master/src/components/widgets/text-width))_~


## Highlighting / Selection
- Text Mode _(backport from [scaife-viewer](https://github.com/scaife-viewer/scaife-viewer/blob/dev/static/src/js/reader/widgets/WidgetTextMode.vue))_
- Highlight _(backport from [scaife-viewer](https://github.com/scaife-viewer/scaife-viewer/blob/dev/static/src/js/reader/widgets/WidgetHighlight.vue))_

## Selection-based API calls:
- Morphology (_backport from [scaife-skeleton](https://github.com/scaife-viewer/scaife-skeleton/tree/master/src/components/widgets/morpheus)_)

## Passage-based API calls: (note these can be built out for both Perseus Scaife and ATLAS)
- Word List _(backport from [scaife-viewer](https://github.com/scaife-viewer/scaife-viewer/blob/dev/static/src/js/reader/widgets/WidgetWordList.vue))_
- New Alexandria Commentary _(backport from [scaife-viewer](https://github.com/scaife-viewer/scaife-viewer/blob/dev/static/src/js/reader/widgets/WidgetNewAlexandriaCommentary.vue))_
 - *App Crit
- *Other Commentaries
 - *Translations?
 - *Syntax Trees
 - *Audio?
 - *IIIF? (_backport from [scaife-skeleton](https://github.com/scaife-viewer/scaife-skeleton/tree/master/src/components/widgets/image)_)

## Overview / Visualisations
- Birdseye visualisations
