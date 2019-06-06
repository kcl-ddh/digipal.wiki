WORK IN PROGRESS: this page contains fragments of instructions that will be reorganised at a later stage.

Level: intermediate

## Prerequisites

Any customisation to the search interface requires you to make modifications to a python dictionary in your local_settings file:

`from digipal.views.faceted_search.settings import FACETED_SEARCH, FacettedType`

# How do I change the label of a column in the faceted search?

`# get the MS type from the FACETED_SEARCH dictionary`
`# https://github.com/kcl-ddh/digipal/blob/master/digipal/views/faceted_search/settings.py#L62`
`manuscripts = FacettedType.fromKey('manuscripts')`

`# get teh field https://github.com/kcl-ddh/digipal/blob/master/digipal/views/faceted_search/settings.py#L90`
`sm = manuscripts.getField('shelfmark')`
`sm['label'] = 'Inv. no.'`
