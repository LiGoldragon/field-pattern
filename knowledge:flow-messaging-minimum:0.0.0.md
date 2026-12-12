---
description: A flow must reach another faculty: the flows are listed with their addresses, the faculty's address is found, and the message is sent.
dependencies: []
visibility: start
---

Every faculty has a name, `{ Role Domain }`, and is at an address, `{ Aspect topic Model }`. Text is in «guillemets».

## List the flows

```sh
flow 'MetaflowsWithIds'
flow 'Current.{ Field weaving Opus }'
```

`MetaflowsWithIds` answers `ListedWithIds.[ { { Operation Weaving } Awake.269852 } … ]`: every faculty Flow holds, by its name, with the flow now at it, `Awake.<FlowId>`.

`Current.<address>` answers `Current.Awake.269852` for one address, or `Current.Unknown` for an address Flow does not hold.

## Find the address to reach

The list holds every faculty Flow knows. To read what each is for, one line per faculty, with its address:

```sh
flow-meta 'Configuration' | grep -o '{ { [A-Za-z]* [A-Za-z]* [A-Za-z]* } { [A-Za-z]* [A-Za-z0-9]* } \(Some\|None\)[^«]*«[^»]*»' \
  | sed -E 's/^\{ (\{ [A-Za-z]+ [A-Za-z]+ [A-Za-z]+ \}) (\{ [A-Za-z]+ [A-Za-z0-9]+ \}) .*«([^»]*)»$/\2  \1  \3/'
```

```
{ Direction Code }  { Mind coordinator Sol }  Coordinates Mind work for the Director: gates, releases, launches, retirements and the locks of cut threads.
{ Direction System }  { Psyche direction Opus }  Direction: governs production for the living, directs the faculties, and decides what reaches design.
```

## Send

`<to>` is a name from the list, as `{ Operation Weaving }`, or an address.

```sh
flow 'Send.{ <to> Notice.«The fix is landed.» }'
flow 'Send.{ <to> Question.«Is the build green?» }'
flow 'Send.{ <to> Task.{ 30 «Review the fix.» } }'
```

`SendAccepted.{ 3yi7 209 Queued }` means the message is admitted; `3yi7` is its id. `UnknownFaculty.<name>` or `Down.<address>` means Flow holds no such faculty, and nothing was sent.

The recipient is handed the message with its next tool result, from the sender's address and carrying the same id:

```
Question.{
  { Operation Assistance }
  3yi7
  «Is the build green?» }
```

A Notice asks nothing. A Question is answered with a Result, a Task with a Done, sent to the sender the request names, naming its id:

```sh
flow 'Send.{ <sender> Result.{ 3yi7 «Yes, green.» } }'
flow 'Send.{ <sender> Done.{ q2af «Reviewed.» } }'
```

A message holding an apostrophe goes through a variable:

```sh
m=$(cat <<'END'
Send.{ <to> Notice.«It's landed.» }
END
)
flow "$m"
```

Interrupt and the rest of the commands are in knowledge:flow-messaging:0 and knowledge:flow-control:0.
