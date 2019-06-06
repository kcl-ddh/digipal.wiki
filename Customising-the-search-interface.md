# Incomplete, WIP

from digipal.views.faceted_search.settings import FACETED_SEARCH, FacettedType

# get the MS type from the FACETED_SEARCH dictionary
# https://github.com/kcl-ddh/digipal/blob/master/digipal/views/faceted_search/settings.py#L62
manuscripts = FacettedType.fromKey('manuscripts')

# get teh field https://github.com/kcl-ddh/digipal/blob/master/digipal/views/faceted_search/settings.py#L90
sm = manuscripts.getField('shelfmark')
sm['label'] = 'Inv. no.'
