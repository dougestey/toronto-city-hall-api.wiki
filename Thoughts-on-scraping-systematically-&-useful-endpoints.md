To get the status of meetings, we can possibly scrape this endpoints for X many days in the past and future, to find out in more real-time when new agendas are published for future meetings, and minutes/votes published for past:

> `CalendarDay`
>
> http://app.toronto.ca/tmmis/meetingCalendarView.do?function=calendarCellView&date=3&month=11&year=2015

If we don't want to blindly scrape dates, I suppose we could hit here, but it's much less clean:

> `CalendarMonth List`
>
> http://app.toronto.ca/tmmis/meetingCalendarView.do?function=meetingCalendarView&view=List&selectedMonth=10&selectedYear=2015

Note that the month starts at zero (ie. December is 11) :/

From there, we can get the meeting ID (ie. PW1.2) for each meeting, and feed it into one of these urls for the simplest page of a full agenda:

> `AgendaItemSummary List`
>
> http://app.toronto.ca/tmmis/viewAgendaItemList.do?function=getAgendaItems&meetingId=9707

> `AgendaItemSummary List (Print)`
>
> http://app.toronto.ca/tmmis/viewAgendaItemList.do?function=getAgendaItems&print=Y&meetingId=9707

We might be able to get global metadata for the event (ie. not specific to any one item) from these endpoints:

> `FullAgenda`
>
> http://app.toronto.ca/tmmis/viewPublishedReport.do?function=getAgendaReport&meetingId=10172

> `FullAgenda (Council)`
>
> http://app.toronto.ca/tmmis/viewPublishedReport.do?function=getCouncilAgendaReport&meetingId=7907

(Note that council agendas seem to have their out type, but it might just be the header.)

Then from there, ~~we can just scrape the whole agenda item page~~ (EDIT: See random note below about agenda items being dynamic based on amended text. We should scrape directly from published agenda for unaltering text):

> AgendaItem
>
> http://app.toronto.ca/tmmis/viewAgendaItemHistory.do?item=2015.PW3.6

## Random notes

* Search filter dropdowns can probably give us an idea of all the possible values for certain fields, so we can explictly map them all the OCD standard-ish values.

* On the committee page, which we may or may not want to use, there is actually member info visible:

  > `Committee`
  >
  > http://app.toronto.ca/tmmis/decisionBodyProfile.do?function=doPrepare&decisionBodyId=1205

  Scraping without JS though, the contact info, meeting data, and members are not accessible. In fact, only the meeting dates are easy to grab, from these lines:

        September 10, 2015 - 2:00 PM - Meeting 5 - Complete

  Having said that, there is an endpoint to get members of committees:

  > `CommitteeMembers`
  >
  > http://app.toronto.ca/tmmis/decisionBodyProfile.do?function=doGetMembers&decisionBodyId=1205&showLink=true

  This seems to work via committee for current session, but archived sessions instead offer this endpoint by `meetingId` instead of `decisionBodyId`, which is a little odd.

  EDIT: Interestingly, the `showLink` parama makes the councillor names into links. It's disabled on past years, as apparently the links might be dead, but even just the presence of dead links will help us immensely (ie. knowing who is a councillor and who is a public citizen).

* This is the best place for pulling event data. Can pull CSVs. Note that it doesn't update with rescheduled meetings, so the daily calendar will be more accurate on status.

> `Events`
>
> http://app.toronto.ca/tmmis/getAdminReport.do?function=prepareMeetingScheduleReport

* Unfortunately, it seems that direct links to agenda items are dynamic objects that change as the item moves through committees and actions. For instance, amendments catalogued at the bottom, of [this item](http://app.toronto.ca/tmmis/viewAgendaItemHistory.do?item=2015.EX10.11) are also altered in the body text. The original text must be fetched from the previous full agenda of each meeting.
  * EX10.11 in [Agenda](app.toronto.ca/tmmis/viewPublishedReport.do?function=getAgendaReport&meetingId=9793) is original.
  * EX10.11 in [Decisions Report](http://app.toronto.ca/tmmis/viewPublishedReport.do?function=getDecisionDocumentReport&meetingId=9793) is amended.
  * EX10.11 in [Meeting Minutes](http://app.toronto.ca/tmmis/viewPublishedReport.do?function=getMinutesReport&meetingId=9793) is amended.
  * [EX10.11 Agenda Item](http://app.toronto.ca/tmmis/viewAgendaItemHistory.do?item=2015.EX10.11) is amended.


## Outstanding questions:

* Agenda items seem to get used across multiple events. For instance, subcommittees vote to send agenda items to execute committee. Not sure how that will mesh with the OCD standard, so we'll need to investigate whether we'll have to create dups.

## Order of Operations

* Scraping all the committees ("organizations" in OCD parlance) seems to be first priority. In Toronto, they seem to exist in two systems (there are some nice json endpoints in the latter):
  * City Council committee listings
    * http://app.toronto.ca/tmmis/decisionBodyList.do?function=prepareDisplayDBList
    * http://app.toronto.ca/tmmis/findAgendaItem.do?function=doPrepare (dropdown filter might be helpful)
    * These seem to be anything that a council member participates in. (Some have participants who are public citizens, but all seem to have at least some council participation.)
  * Agencies, Committees & Corporations listings:
    * https://secure.toronto.ca/pa/agencies.do
    * https://secure.toronto.ca/pa/search/agencies.do
    * Seems to be some duplication of committees with the city system. Different internal IDs are used, so I suspect its a different system. This one seems to only have committees that citizens participate in. Helpfully, they expose data on exact start and end dates of the appointments (great for building OCD "membership" objects).
    * Oddly, its seems some committees have differing names between systems (ie. the zoo-related committee).
      * http://app.toronto.ca/tmmis/decisionBodyProfile.do?function=doPrepare&decisionBodyId=1205
      * https://secure.toronto.ca/pa/decisionBody/23.do
      * https://secure.toronto.ca/pa/search/appointments.do (search "zoo" with start date of today for current membership, which matches the city council committee site)