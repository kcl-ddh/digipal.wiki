## Add new types of texts (since version 1.2.2) 

Level: advanced (requires programming skills)

TODO

## The tool bar (since version 2.1.1)

Level: intermediate

When you click the pencil icon on the Text Editor to move to edit mode, a new toolbar appear on top of the text box. It contains additional buttons to mark up selected parts of the text.

To customise the toolbar, open `local_settings.py` (or create it if it doesn't exist yet, it should be located under the /digipal_project folder, alongside settings.py) and edit or add the following settings variable:

`TEXT_EDITOR_OPTIONS_CUSTOM = {`
    'toolbars': {
        'default': 'psclear undo redo pssave | psconvert | psclause | psClauseSecondary | psperson | pslocation | psex pssupplied psdel | code ',
    }
`}`

In that variable, the string:
`'psclear undo redo pssave | psconvert | psclause | psClauseSecondary | psperson | pslocation | psex pssupplied psdel | code '` is a list of buttons. There is a code for each button, for instance psclear is the 'cross' icon that is used to clear a mark up, 'undo' is the undo button, etc. '|' represents a vertical separator to visually group buttons in the toolbar. 

Since version 2.2.1 you can also customise the toolbar for any type of content. For instance, if you only need an undo and redo button in translations, use the following definition:

`TEXT_EDITOR_OPTIONS_CUSTOM = {`
    'toolbars': {
        'default': 'psclear undo redo pssave | psconvert | psclause | psClauseSecondary | psperson | pslocation | psex pssupplied psdel | code ',
        'translation': 'undo redo',
    }
`}`

By default the following content types can be customised: 'translation', 'transcription' (please use lower case).

## Add new buttons (since version 2.2.1)

Level: intermediate

TODO

## The style of the texts (since version 1.2.2)

Level: intermediate

TODO

## Display settings (since version 1.2.2) 

Level: advanced

TODO
