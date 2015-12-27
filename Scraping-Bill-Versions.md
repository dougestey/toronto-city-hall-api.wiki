Ok, so it's looking like it's possible to scrape bill versions. Here is the bill history page for an agenda item:
http://app.toronto.ca/tmmis/viewAgendaItemHistory.do?item=2015.ED6.14

That page can be curled, and we can find some inline JS matching the adenda item ids for each action taken on the bill (can also use inspector while opening and closing the accordions):

http://app.toronto.ca/tmmis/viewAgendaItemDetails.do?function=getMinutesItemPreview&agendaItemId=59809

The `function` will vary based on whether the action took place in council or some other committee: `getCouncilMinutesItemPreview` vs `getMinutesItemPreview`

The `MinitesItem` type functions show the marked up and amended items. If this is changed to `AgendaItem` (as in `getAgendaItemPreview`), then we instead see the original proposed text from the pre-published agendas. I haven't checked, but in theory, the "agendaitem" text of one meeting should match the "minutesitem" text of the previous, albeit the latter will have extra unstrucutred details on votes and changes.