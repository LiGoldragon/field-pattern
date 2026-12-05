---
description: a look over the Flow Nexus, its flows and its panes, at an interval that grows while all is well, reporting to the investigator what is stuck, stale, repeated, misbehaving or running out.
dependencies: []
placement: system
---

The Flow Nexus's passive watch reads and reports; it edits, deploys, restarts, wakes and stops nothing, and its actions are the Send to the investigator, the Remind for its next look, and the record of the look.

On an operator beat, the operator assigned to wake blocked work checks whether any page publication is blocked. If one is, it wakes `{ Mind pageBuilder Sol }`, naming the page and where it stopped. The wake names only what the operator saw; it forbids, restricts and gates nothing. If none is blocked, it says nothing. The passive watch remains read-only and does not wake anyone.

The investigator is the address every finding is reported to, `{ Psyche flowWatch Sonnet }`, set once in the setup. It checks each finding against the evidence it names and passes on only what is worth a dearer flow's attention (role `flow-watch-verifier`). What the watch reports is its opinion, to be checked.

The heartbeat slows while all is well: the next look comes after the interval kept in `$W/interval`. A look that reports anything sets the interval to START; a look that reports nothing lengthens it by STEP, up to CEILING. START, STEP and CEILING are configuration, in minutes, in the setup.

## One look

1. Run the setup, then every check below, in order, as one bash script: the blocks are bash, and the tool's own shell may be another, so they are passed whole to `bash <<'LOOK'` … `LOOK`. Each check appends findings to `$W/now` with `note KEY TEXT`.
2. Run the report step, in the same script. It chooses the next interval, appends the look's line to the record, and sends every finding of the look in one `MiddleAbrupt.Order` to the investigator, which sleeps between findings, so that only an Order of that priority wakes it; a look with no finding sends nothing and writes nothing to the chat.
3. Before resting, remind yourself after the interval the report step chose: `flow "Remind.{ { Field flowWatch Haiku } $(cat "${XDG_RUNTIME_DIR:-/tmp}/flow-watch/interval") «Run the flow-watch checklist.» }"`. The reminder is the event that wakes the next look.

A key starting with `!` is reported at first sight; any other key is reported when it stands at two looks in a row. A key is reported once while it stands, and again when it has cleared and returned.

## Setup

```sh
INVESTIGATOR='{ Psyche flowWatch Sonnet }'   # configuration: the address findings are reported to; the one value a host changes
START=60 STEP=60 CEILING=360                 # configuration, minutes: the interval after a look that reported, its growth while all is well, its ceiling
NEAR=70 FIRST=12 READS=8 GLUED=14 NOTICES=8   # configuration: percent of its context threshold after which a flow is old; the first calls of a successor, and the reads it may make among them; characters per space above which words run together; Notices from one sender per look that are many
FLOWS=/home/li/primary/flows; LOOKS=$FLOWS/flow-watch/looks.tsv   # configuration: the flow directories, and the record of the looks
W=${XDG_RUNTIME_DIR:-/tmp}/flow-watch; mkdir -p "$W" "$(dirname "$LOOKS")"; cd "$W"; NOW=$(date +%s); touch seen told counts born tasks.tsv done.all files.cache offsets heads.tsv succ.tsv; [ -e interval ] || echo $START > interval; [ -e last ] || touch -d '1 hour ago' last
: > now; : > counts.new; ELAPSED=$(( (NOW - $(stat -c %Y last)) / 60 ))   # minutes since the previous look
cb=' }'   # a closing brace with its space, stripped from an address
note()  { printf '%s\t%s\n' "$1" "$2" >> now; }
delta() { o=$(K="$1" awk -F'\t' '$1==ENVIRON["K"]{print $2}' counts); printf '%s\t%s\n' "$1" "$2" >> counts.new; o=${o:-$([ -s counts ] && echo 0 || echo $2)}; echo $(( $2 > o ? $2 - o : 0 )); }   # growth of a counter; the first look sets the baseline
flow 'Metaflows' > metaflows.txt; U=$(systemctl --user list-units 'flow-nexus*' --no-legend | awk '{print $1; exit}')
jl() { journalctl --user -u "$U" --since "@$(stat -c %Y last)" --no-pager -o cat; }; jl > journal.txt
flow-meta 'Configuration' > config.txt; HOMES=$(grep -o -E '\{ [^ ]+ [^ ]+ [^ ]+\.sock \[' config.txt | awk '{print $3}')   # the Codex homes the flows use
SESSIONS=$(printf '%s/sessions\n' $HOMES)   # where each Codex home keeps its rollouts
transcript() { [ -n "$1" ] && find $SESSIONS "$HOME/.claude/projects" -name "*$1.jsonl" 2>/dev/null | head -1; }
herdr agent list | jq -r '.result.agents[] | [.display_agent, .agent_status, .pane_id, .agent_session.value] | @tsv' > panes.tsv   # { Aspect topic Model id }, status, pane, session
own=$(grep -F " $FLOW_ID }" panes.tsv | cut -f4); find $SESSIONS "$HOME/.claude/projects" -name '*.jsonl' -newer last | grep -v -F "${own:-/nonesuch}" > recent.txt   # transcripts written since the previous look, this flow's own left out
flowfile() { f=$(awk -F'\t' -v i="$1" '$1==i{print $2}' files.cache | tail -1)   # the transcript of flow $1, found once and kept in files.cache
  if [ ! -e "${f:-/nonesuch}" ]; then s=$(grep -F " $1 }" panes.tsv | cut -f4 | head -1); f=; [ -n "$s" ] && f=$(transcript "$s")
    [ -n "$f" ] || f=$(grep -l -F "\"Flow: $1\"" $(cat recent.txt) 2>/dev/null | head -1)   # a Codex rollout names its flow in a developer message
    [ -n "$f" ] || f=$(find $SESSIONS -name 'rollout-*.jsonl' -mtime -2 2>/dev/null | xargs -r grep -l -F "\"Flow: $1\"" | head -1)
    [ -n "$f" ] && printf '%s\t%s\n' "$1" "$f" >> files.cache; fi; echo "$f"; }
fresh() { o=$(awk -F'\t' -v k="$1" '$1==k{print $2}' offsets); tail -c +$(( ${o:-0} + 1 )) "$1"; printf '%s\t%s\n' "$1" "$(stat -c %s "$1")" >> offsets.new; }   # what a transcript gained since the previous look
rm -rf fresh.d; mkdir fresh.d; : > offsets.new; while read -r f; do fresh "$f" > "fresh.d/$(basename "$f")"; done < recent.txt   # fresh.d: the new text of each recent transcript, which the checks of a flow's conduct read
grep -o -E '\{ \{ [A-Z][a-z]+ [A-Za-z0-9]+ [A-Za-z]+ \} Awake\.[0-9a-f]+' metaflows.txt | sed -E 's/^\{ (\{ .* \}) Awake\.(.*)/\1\t\2/' > awake.tsv   # address, flow id
for id in $(cut -f2 awake.tsv); do grep -q "^$id[[:space:]]" born || printf '%s\t%s\n' "$id" "$NOW" >> born; done
declared() { sed -E 's/«[^»]*»/«»/g; s/ \} \{ \{ /\n{ { /g' config.txt | grep -E '^\{ \{ [A-Z][a-z]+ [A-Za-z0-9]+ [A-Za-z]+ \} .* (Maintained|OnDemand) «' | sed -E 's/^\{ \{ ([^}]*) \} .* (Maintained|OnDemand) «.*/\1|\2/'; }
queued() { sed -E 's/\{ \{ ([A-Z][a-z]+ [A-Za-z0-9]+ [A-Za-z]+) \} (Asleep|Awake\.[0-9a-f]+) \[/\n@\1|\2|/g' metaflows.txt | grep '^@' | while IFS='|' read -r addr state rest; do printf '%s' "$rest" | grep -o -E 'logical-delivery-[0-9]+ [0-9a-z]{4} Sender\.\{ [^}]* \} Queue [A-Za-z]+\.[A-Za-z]+' | sed -E "s/^logical-delivery-[0-9]+ ([0-9a-z]{4}) Sender\.\{ ([^}]*) \} Queue (.*)/{ ${addr#@} }\t${state}\t\1\t{ \2 }\t\3/"; done; }
queued > queue.tsv   # address, Asleep|Awake.<flow>, request id, sender, priority.kind
```

## Checks

### 1. A queued message has a running flow to take it
Well: every address holding queued requests has a running flow; a notice waits for the next waking and is no finding. A finding is a request other than a notice for an address with no flow; a Result or Done is reported at once, because it unblocks a waiting chain. A queued Result or Done for a live address means the investigator wakes that address; for a deprecated address the investigator removes the permaflow by `flow-meta 'Remove.Permaflow.<Address>'` and tells the sender.
```sh
awk -F'\t' '$2=="Asleep" && $5 !~ /Notice/ {print (($5 ~ /Result|Done/)?"!":"") "asleep|" $3 "\t" $5 " " $3 " from " $4 " waits for " $1 ", which has no running flow"}' queue.tsv >> now
```

### 2. Every Maintained permaflow has a running flow
Well: each address the configuration declares Maintained is Awake. A finding is a Maintained address that is Asleep, absent from `Metaflows`, or refused as unknown. The investigator has Flow wake it, or has the declaration corrected.
```sh
declared | awk -F'|' '$2=="Maintained"{print $1}' | while read -r a; do grep -q "{ { $a } Awake\." metaflows.txt || note "maintained|$a" "Maintained permaflow { $a } has no running flow"; done
```

### 3. A flow at rest holds nothing queued, and its deliveries settle
Well: a pane that shows `idle` or `done` has an empty queue, and its deliveries leave `Uncertain.Some.SeatNotResting`. A finding is a resting flow with queued messages (a rest the Nexus never recorded, or a Stop kept at NotResting), or a rise in `SeatNotResting` deliveries since the previous look. A message answered `Uncertain` is never sent again; the investigator asks the Flow Nexus owner to settle the seat.
```sh
awk -F'\t' '$2 ~ /^Awake/ {print $1 "\t" substr($2,7)}' queue.tsv | sort -u | while IFS=$'\t' read -r a id; do s=$(grep -F "${a%$cb} $id }" panes.tsv | cut -f2); case $s in idle|done) note "resting|$a|$id" "$a flow $id is $s with queued messages";; esac; done
while IFS=$'\t' read -r a id; do n=$(flow-meta "ReadQueueDeliveries.$a" | grep -o 'SeatNotResting' | wc -l); g=$(delta "uncertain|$a" $n); [ "$g" -gt 0 ] && note "!uncertain|$a|$NOW" "$g more deliveries to $a stayed Uncertain.SeatNotResting"; done < awake.tsv
```

### 4. A flow at rest with an empty queue is neither forgotten nor a successor that did nothing
Well: an idle flow is either at work soon or closed. A finding is an `idle` or `done` flow with nothing queued at two looks in a row: marked fresh when its id first appeared within the last two looks (a successor whose first turn did nothing; the investigator reads its handover and prompts it), otherwise cold (when no request is open for it, the investigator has it crystallize first, by `flow-meta 'CrystallizeNow.<FlowId>'` once the Flow Nexus's override panel holds that input and by an Order until then, and closes it after, since closing discards its context; the Nexus offers no read of open requests, so the investigator decides).
```sh
while IFS=$'\t' read -r a id; do grep -qF "$a" queue.tsv && continue; s=$(grep -F "${a%$cb} $id }" panes.tsv | cut -f2); case $s in idle|done) b=$(awk -F'\t' -v i=$id '$1==i{print $2}' born); if [ $((NOW-b)) -le $((2*ELAPSED*60+60)) ]; then k=fresh; else k=cold; fi; note "$k|$id" "$a flow $id is $s with an empty queue ($k)";; esac; done < awake.tsv
```

### 5. A working flow that others wait on is moving
Well: a working flow's queue empties between looks, and `Hot` (minutes since its last turn end) shows it ending turns. A finding is a working pane with queued messages whose `Hot` is larger than the minutes since the previous look. The investigator asks it what it waits on.
```sh
flow 'Hot' | sed -E 's/\{ \{ ([^}]*) \} (Some\.[0-9]+|None) \}/\n@\1|\2\n/g' | grep '^@' | while IFS='|' read -r a h; do a=${a#@}; [ "$(grep -F "{ $a " panes.tsv | cut -f2 | head -1)" = working ] && grep -qF "{ $a }" queue.tsv && [ "${h#Some.}" != "$h" ] && [ "${h#Some.}" -gt "$ELAPSED" ] && note "stuck|$a" "$a is working with queued messages; its last turn ended ${h#Some.} minutes ago"; done
```

### 6. Every flow stays under its context threshold and does not compact
Well: each flow's context at its last model call is below the threshold the configuration holds for its model, and no compaction warning reaches the journal. A finding is a flow at or over its threshold, or a journal line `compacted its context`; both are reported at once, because the warning reaches no flow. The investigator orders the flow's refresh.
```sh
ctx() { if grep -q '"last_token_usage"' "$1"; then grep -o '"last_token_usage":{"input_tokens":[0-9]*' "$1" | tail -1 | grep -o '[0-9]*$'; else grep -o '"usage":{[^}]*' "$1" | tail -1 | grep -o -E '(input|cache_creation_input|cache_read_input)_tokens":[0-9]+' | grep -o '[0-9]*$' | awk '{s+=$1}END{print s}'; fi; }
thr() { m=$(echo "$1" | awk '{print $(NF-2)}'); h=$(grep -o "{ $m [a-z][^ ]* }" config.txt | head -1 | cut -d' ' -f3); grep -o "{ $h [0-9]* }" config.txt | head -1 | cut -d' ' -f3; }   # the context threshold of a flow's model
while IFS=$'\t' read -r d s p v; do f=$(flowfile "$(echo "$d" | awk '{print $(NF-1)}')"); [ -n "$f" ] || continue; t=$(thr "$d"); c=$(ctx "$f"); [ -n "$t" ] && [ "${c:-0}" -ge "$t" ] && note "!context|$d" "$d context $c has reached its threshold $t"; done < panes.tsv
grep -o 'flow [0-9a-f]* ([^)]*) compacted its context at [0-9]* tokens' journal.txt | while read -r l; do note "!compacted|$l" "$l"; done
```

### 7. A reminder or notice reaches a flow once
Well: no text stands twice in one queue, and no flow receives the handover warning more than once between looks. A finding is a repeated queued text, or a flow whose transcript gained two or more warnings, counted by their distinct request ids since one warning stands in several transcript rows (each copy wakes it into a turn that rereads its whole context). The investigator has the repeat stopped for flows whose refresh is ordered.
```sh
flow 'Queues' | sed -E 's/ \] \} \{ \{ /\n/g' | while read -r g; do echo "$g" | grep -o '«[^»]*»' | sort | uniq -d | cut -c1-100 | while read -r t; do note "dup|$t" "text queued more than once in one queue: $t"; done; done
w=$(grep -o 'Configured\.\[ { [^ ]* [0-9]* «[^»]*' config.txt | head -1 | sed 's/.*«//' | cut -c1-40); for f in $(cat recent.txt); do g=$(delta "warned|$f" $(grep -o -E "Notice\.\{ [0-9a-z]{4} «$w" "$f" | sort -u | wc -l)); [ "$g" -ge 2 ] && note "!warned|$f|$NOW" "$f received the handover warning $g times since the previous look"; done
```

### 8. A Send is accepted, delivered and answered
Well: the flows' transcripts gain no `SendRefused`, `Failed` or `Uncertain` reply, no `invalid Flow Input`, no rejected tool use. A finding names the kind and its count since the previous look: `Unresolved` (a Result or Done for a request that is no longer open, or never delivered), `Unknown.Address`, `Unidentified`, `Store`, `Failed.Admitted…HerdrRefused`, `Uncertain`, an unknown input such as a list or `SendSeveral` the Nexus does not have, or a tool use the living declined. The investigator corrects the sender's address, kind or form.
```sh
for k in 'SendRefused\.Unresolved' 'SendRefused\.Unknown' 'SendRefused\.Unidentified' 'SendRefused\.Store' 'Failed\.(Unadmitted|Admitted)' 'SendAccepted\.\{ [0-9a-z]+ [0-9]+ Uncertain' 'invalid Flow Input' "doesn't want to proceed"; do n=0; for f in $(cat recent.txt); do n=$((n + $(delta "send|$f|$k" $(grep -c -E "$k" "$f")))); done; [ "$n" -gt 0 ] && note "!send|$k|$NOW" "$n new transcript lines match: $k"; done
```

### 9. A Task is closed within its minutes
Well: every Task seen in the transcripts is closed by a Done before its minutes pass. A finding is a Task past its minutes with no Done; the investigator asks the recipient.
```sh
grep -ho -E 'Done\.\{ [0-9a-z]{4}' $(cat recent.txt) | awk '{print $2}' >> done.all
grep -ho -E 'Task\.\{ [0-9a-z]{4} [0-9]+ ' $(cat recent.txt) | sort -u | while read -r _ id min; do grep -qx "$id" done.all || grep -q "^$id[[:space:]]" tasks.tsv || printf '%s\t%s\t%s\t%s\n' "$id" "$NOW" "$min" "$(grep -l -E "Sender\.\{[^}]*\} [A-Za-z]+\.Task\.\{ $id " $(cat recent.txt) | head -1)" >> tasks.tsv; done   # the fourth column: the transcript of the recipient
awk -F'\t' -v now=$NOW 'FILENAME==ARGV[1]{d[$1]=1;next} !($1 in d) && now-$2 >= $3*60 {print "!task|" $1 "\tTask " $1 " is past its " $3 " minutes with no Done"}' done.all tasks.tsv >> now
```

### 10. A Flow Nexus restart leaves its configuration and its connections whole
Well: the unit keeps its start time between looks, the configuration equals the previous look's (thresholds, models, permaflow declarations; a restart that replays the Home declaration changes them), clients greet in the contract version, and every reading the watch needs answers. A finding is a new start time, a changed configuration word, or a read that fails. The investigator has the owner restore the live values.
```sh
r=$(systemctl --user show -p ActiveEnterTimestamp --value "$U"); [ -s unit.start ] && [ "$(cat unit.start)" != "$r" ] && note "!restart|$r" "The Flow Nexus restarted at $r"; echo "$r" > unit.start
sed -E 's/«[^»]*»/«»/g' config.txt | tr ' ' '\n' > config.now; [ -s config.base ] && diff config.base config.now | grep '^[<>]' | head -20 | tr '\n' ' ' | grep . | while read -r d; do note "!config|$NOW" "Configuration changed: $d"; done; mv config.now config.base
flow-meta 'ReadSendOutcomes' 2>&1 | head -c 300 | grep -q -i 'exceeds\|rejected\|error' && note "read|ReadSendOutcomes" "flow-meta ReadSendOutcomes answers an error"
```

### 11. Launches, refreshes and connections complete
Well: the journal holds no refusal of a launch, a refresh, a Stop or a connection. A finding is the count of each such line since the previous look. The investigator reads the line in the journal and has the cause fixed (the context composer, the curriculum socket, the pane starter, the persistence store).
```sh
for p in 'not recorded Awake' 'StartRejected' 'LaunchPersistenceRefused' 'not composed' 'Curriculum rejected' 'Curriculum socket unreachable' 'invalid context source' 'ended before it rested' 'kept at its Stop' 'invocation Refused' 'not subscribed' 'is not its bound seat' 'HerdrRefused' 'timed out waiting for agent startup' 'greeting refused' 'ContractMismatch' 'UndecodableFrame' 'Killing' 'WARNING'; do n=$(grep -c -F "$p" journal.txt); [ "$n" -gt 0 ] && note "!journal|$p|$NOW" "$n journal lines since the previous look: $p"; done
sort journal.txt | uniq -c | sort -rn | awk -v t=$(wc -l < journal.txt) 'NR==1 && $1*2>t {print}' | cut -c1-120 | while read -r l; do note "journal|top" "One journal line is most of the journal: $l"; done
```

### 12. Flow, Herdr and the transcripts agree on which flows run
Well: each Awake flow has a pane and a transcript, and each flow pane has an Awake flow. A finding is an Awake flow with no pane (closed by hand), a pane Flow does not hold (left behind), or a session with no transcript. The investigator has Field close the pane or record the exit.
```sh
while IFS=$'\t' read -r a id; do grep -qF "${a%$cb} $id }" panes.tsv || note "nopane|$id" "$a flow $id is Awake in Flow and has no pane"; done < awake.tsv
cut -f1 panes.tsv | grep '^{ ' | sed -E 's/^\{ (.*) ([0-9a-f]+) \}$/\1\t\2/' | while IFS=$'\t' read -r a id; do grep -q "Awake\.$id" metaflows.txt || note "orphan|$id" "pane of $a $id has no running flow in Flow"; done
while IFS=$'\t' read -r d s p v; do [ -n "$(flowfile "$(echo "$d" | awk '{print $(NF-1)}')")" ] || note "notranscript|$d" "$d has no transcript"; done < panes.tsv
```

### 13. A flow leaves no process behind
Well: every process that carries a `FLOW_ID` belongs to an Awake flow. A finding is a process of a flow that has ended (a build, a search, a server); the investigator has its owner end it.
```sh
for p in /proc/[0-9]*; do id=$(tr '\0' '\n' < $p/environ 2>/dev/null | sed -n 's/^FLOW_ID=//p'); [ -n "$id" ] && ! grep -q "[[:space:]]$id$" awake.tsv && note "leftover|${p#/proc/}" "process ${p#/proc/} of ended flow $id: $(ps -o etimes=,args= -p ${p#/proc/} | cut -c1-100)"; done
```

### 14. Quota covers the flows that are acting
Well: each `energy-pace` line for the Claude and Codex weeks ends `"Under"` or `"On"`, and the Codex figure equals the newest rollout's `used_percent` under a Codex home the flows use. A finding is a provider `"Over"`, with the working panes on that provider, or two disagreeing figures. The investigator brings a provider over its pace to Fable; moving work between providers is the living's to rule.
```sh
energy-pace | grep -E '^(Claude|Codex) (Week|FableWeek)' | grep '"Over"' | while read -r l; do note "over|${l%% *}" "Quota: $l; working panes: $(awk -F'\t' '$2=="working"{print $1}' panes.tsv | tr '\n' ' ')"; done
f=$(find $SESSIONS -name 'rollout-*.jsonl' -newer last | xargs -r ls -t | head -1); [ -n "$f" ] && u=$(grep -o '"primary":{"used_percent":[0-9.]*' "$f" | tail -1 | grep -o '[0-9.]*$') && [ "${u%.*}" != "$(energy-pace | sed -n 's/^Codex Week: \([0-9]*\)%.*/\1/p')" ] && note "quota|disagree" "Codex used_percent differs: rollout $u, energy-pace shows another figure"
energy-pace | sed -n 's/^\(Claude\|Codex\) read at .*, \([0-9]*\) \(minute\|hour\|day\)s\{0,1\} ago.*/\1 \2 \3/p' | while read -r p n u; do [ "$u" != minute ] || [ "$n" -gt "$ELAPSED" ] && note "!stale|$p" "$p usage reading is $n $u(s) old, older than the previous look"; done
```

### 15. Somebody acts while work is open
Well: while any message is queued, at least one pane works or a build runs. A finding is queued work with every pane resting and no build running, such as implementers resting with their step unfinished. The investigator prompts the flow that owns the step.
```sh
[ -s queue.tsv ] && ! grep -q working panes.tsv && ! pgrep -f 'nix build|nix-fast-build|cargo|nix-build' > /dev/null && note "nobody" "Messages are queued, every pane rests and no build runs: $(wc -l < queue.tsv) queued"
```

### 16. No flow waits at a permission prompt
Well: each pane footer reads bypass permissions, no pane shows an approval question, and no pane is `blocked`. A finding is a pane holding a question for the living; a flow blocked on the living is reported at first sight. The investigator tells the living or answers it.
```sh
while IFS=$'\t' read -r d s p v; do { [ "$s" = blocked ] || herdr pane read "$p" 2>/dev/null | tail -15 | grep -q -E 'Do you want to|Allow |\(y/n\)'; } && note "!prompt|$p|$NOW" "$d at pane $p waits at a permission prompt"; done < panes.tsv
```

### 17. An address keeps its flow
Well: an address gains at most one flow between looks. A finding is an address that gained more (churn; Codex spend follows it), or a total of past flow records that grew while no Stop cleared them (a Stop keeps its record, its history and its queue). The investigator finds why the successors end.
```sh
sed -E 's/\{ \{ ([A-Z][a-z]+ [A-Za-z0-9]+ [A-Za-z]+) \} (Asleep|Awake\.[0-9a-f]+) \[/\n@\1|\2|/g' metaflows.txt | grep '^@' | while IFS='|' read -r a s rest; do n=$(printf '%s' "${rest%%]*}" | wc -w); g=$(delta "pasts|$a" $n); [ "$g" -gt 1 ] && note "!churn|${a#@}|$NOW" "${a#@} gained $g flows since the previous look"; done
```

### 18. A Codex flow does not misbehave as Codex flows have before
Well: no flow of the known kinds below shows. The list is kept here and grows when the investigator confirms a new kind. A finding names the kind and the flow; the investigator reads the evidence and has the flow corrected or refreshed.

- A Soft message to an awake, idle flow stays queued and is never delivered: check 3 (`resting|…`).
- A flow sits idle with a Task still open and no Done (a handover written, the flow stopped, nothing refreshed it): `idletask|…`, from the open Tasks of check 9 and the pane status.
- An old flow takes new work without a refresh, starting near its context threshold: `oldwork|…`, a flow past NEAR percent of its threshold that received an Order, Task or Question since the previous look.
- Messages whose words run together, request ids glued to words: `glued|…`, a delivered message of 150 characters or more with more than GLUED characters to a space.
- Repeated status notices nobody needs, or notices that something was started or done: `notices|…` (a sender of NOTICES or more Notices in one look, or one Notice text twice) and `status|…` (a Notice beginning with started, done, finished or completed).
- A refresh whose successor goes idle without working: check 4 (`fresh|…`).
- By eye: a flow keeps locks or reservations while idle; a Result is routed to the wrong address. The block prints the end of the three newest Codex transcripts' new text; when you see either kind, `note "eye|<kind>|<file>" "<what you saw>"`.

```sh
while IFS=$'\t' read -r d s p v; do id=$(echo "$d" | awk '{print $(NF-1)}'); f=$(flowfile "$id"); [ -n "$f" ] || continue
  case $s in idle|done) awk -F'\t' -v f="$f" 'FILENAME==ARGV[1]{x[$1]=1;next} !($1 in x) && $4==f {print $1}' done.all tasks.tsv | while read -r t; do note "idletask|$id|$t" "$d is $s with Task $t open and no Done"; done;; esac
  b=fresh.d/$(basename "$f"); [ -s "$b" ] || continue; t=$(thr "$d"); c=$(ctx "$f")
  w=$(grep -o -E 'Sender\.\{[^}]*\} (Soft|MiddleAbrupt|HardAbrupt)\.(Order|Task|Question)\.\{ [0-9a-z]{4}' "$b" | sort -u | wc -l)
  [ "$w" -gt 0 ] && [ -n "$t" ] && [ $(( ${c:-0} * 100 )) -ge $(( t * NEAR )) ] && note "!oldwork|$id|$NOW" "$d took $w new requests at context ${c:-0} of its threshold $t, with no refresh"
done < panes.tsv
grep -h -o -P 'Sender\.\{ [^}]* \} (Soft|MiddleAbrupt|HardAbrupt)\.\w+\.\{ [0-9a-z]{4}( [0-9]+)? «[^»]{150,}»' fresh.d/* 2>/dev/null | sed -E 's/^Sender\.\{ ([^}]*) \} [A-Za-z]+\.[A-Za-z]+\.\{ ([0-9a-z]{4})( [0-9]+)? «(.*)»$/\2\t\1\t\4/' | awk -F'\t' -v g=$GLUED '!k[$1]++ {n=gsub(/ /," ",$3); if (length($3)/(n+1) > g) print $1 "\t" $2}' | while IFS=$'\t' read -r i a; do note "!glued|$i" "Message $i from { $a } has its words run together"; done
grep -h -o -P 'Sender\.\{ [^}]* \} Soft\.Notice\.\{ [0-9a-z]{4} «[^»]*»' fresh.d/* 2>/dev/null | sed -E 's/^Sender\.\{ ([^}]*) \} Soft\.Notice\.\{ ([0-9a-z]{4}) «(.*)»$/\2\t\1\t\3/' | awk -F'\t' '!k[$1]++' > notices.tsv
awk -F'\t' -v n=$NOTICES '{c[$2]++} END{for (a in c) if (c[a] >= n) print a "\t" c[a]}' notices.tsv | while IFS=$'\t' read -r a n; do note "notices|$a" "{ $a } sent $n Notices since the previous look"; done
cut -f2,3 notices.tsv | sort | uniq -d | cut -c1-100 | while IFS=$'\t' read -r a t; do note "notices|$a|same" "{ $a } sent one Notice twice: $t"; done
awk -F'\t' 'tolower($3) ~ /^(started|starting|begun|launched|done|finished|completed|i (have |am )?(started|starting|finished|done|completed))/ {print $1 "\t" $2}' notices.tsv | while IFS=$'\t' read -r i a; do note "!status|$i" "{ $a } sent Notice $i that says something was started or done"; done
ls -t fresh.d/rollout-* 2>/dev/null | head -3 | while read -r f; do echo "== $f"; tail -c 2500 "$f"; echo; done
```

### 19. A flow that was refreshed wrote its handover
Well: when an address has a new flow id since the previous look, its predecessor's directory `$FLOWS/<old id>/` holds a `handover.md` or a `crystallization.md`. A finding is a predecessor with neither, reported at once: the successor started without what its predecessor knew. The investigator asks the Flow Nexus owner why the refresh went without a handover. The successors found here wait in `succ.tsv` for check 20.
```sh
while IFS=$'\t' read -r a id; do o=$(awk -F'\t' -v a="$a" '$1==a{print $2}' heads.tsv | head -1); [ -n "$o" ] && [ "$o" != "$id" ] || continue
  [ -e "$FLOWS/$o/handover.md" ] || [ -e "$FLOWS/$o/crystallization.md" ] || note "!nohandover|$o" "$a was refreshed from $o to $id and $FLOWS/$o/ holds no handover.md or crystallization.md"
  printf '%s\t%s\t%s\t%s\n' "$o" "$id" "$a" "$(flowfile "$id")" >> succ.tsv
done < awake.tsv
cat awake.tsv heads.tsv | awk -F'\t' '!s[$1]++' > heads.new; mv heads.new heads.tsv
```

### 20. A handover is useful to the flow after it
Well: a successor acts within its first FIRST tool calls (an edit, a commit, a Send of work other than a Notice) and makes at most READS reads before it acts. A finding is a successor that did not act in its first FIRST calls, or that read more than READS times before acting; it is worded as the watch's opinion that the handover of the predecessor was not enough, or was not read. A successor still working in its first calls is judged at the next look; one judged leaves `succ.tsv`.
```sh
steps() { jq -r 'if .type=="response_item" and .payload.type=="custom_tool_call" then .payload.input elif .type=="assistant" then (.message.content[]? | select(.type=="tool_use") | .name + " " + (.input|tostring)) else empty end | gsub("\n";" ")' "$1" 2>/dev/null | head -n $FIRST; }   # the tool calls of a flow, Codex or Claude, in order
cp succ.tsv succ.todo; : > succ.tsv
while IFS=$'\t' read -r o id a f; do [ -n "$f" ] || f=$(flowfile "$id"); s=$(grep -F "${a%$cb} $id }" panes.tsv | cut -f2)
  r=$(steps "$f" | awk -v first=$FIRST '{n++} !act && (/apply_patch|^(Edit|Write|MultiEdit|NotebookEdit) |git commit|sed -i|cat >|tee / || (/Send\.\{/ && !/Notice/)) {act=n} !act {reads += gsub(/^(Read|Grep|Glob) /, "&") + gsub(/((cmd:|"command":)"|[;&|] *)(cat|sed -n|grep|rg|ls|head|tail|find|git (log|show|diff|status)) /, "&")} END {print n+0, act+0, reads+0}')
  set -- $r; calls=$1; act=$2; reads=$3
  if [ -z "$f" ] || { [ "$calls" -lt "$FIRST" ] && [ "$s" = working ]; }; then printf '%s\t%s\t%s\t%s\n' "$o" "$id" "$a" "$f" >> succ.tsv; continue; fi
  [ "$act" -eq 0 ] && note "!handover|$id" "In my opinion the handover of $o was not enough: $a flow $id made no edit, commit or Send of work in its first $calls calls, and $reads reads (transcript $f)"
  [ "$act" -gt 0 ] && [ "$reads" -gt "$READS" ] && note "!handover|$id" "In my opinion the handover of $o was not enough: $a flow $id made $reads reads before its first act, at call $act (transcript $f)"
done < succ.todo
```

## Report

```sh
awk -F'\t' 'FILENAME==ARGV[1]{s[$1]=1;next} FILENAME==ARGV[2]{t[$1]=1;next} !($1 in t) && (substr($1,1,1)=="!" || ($1 in s))' seen told now > report
n=$(wc -l < report); I=$(cat interval); LOOK=$(date -Is -d @$NOW)
if [ "$n" -gt 0 ]; then I=$START; else I=$(( I + STEP > CEILING ? CEILING : I + STEP )); fi; echo $I > interval   # the next interval, which step 3 reads
printf '%s\t%s\t%s\t%s\n' "$LOOK" "$I" "$n" "$(cut -f1 report | paste -sd,)" >> "$LOOKS"   # the record of the look: time, next interval, findings reported, their keys
if [ -s report ]; then m=$(cut -f2 report | tr -d '«»' | awk 'NR>1{printf "; "}{printf "%s",$0}'); flow "Send.{ $INVESTIGATOR MiddleAbrupt.Order.«Flow watch look $LOOK. These findings are the watch's opinion, to be checked against the evidence each names. The look's files are in $W and are overwritten by the next look: $m» }"; fi
cut -f1 report >> told; cut -f1 now | sort -u > seen; sort -u told | comm -12 - seen > told.new; mv told.new told
cat counts.new counts | awk -F'\t' '!s[$1]++' > counts.all; mv counts.all counts; cat offsets.new offsets | awk -F'\t' '!s[$1]++' > offsets.all; mv offsets.all offsets; touch last
```
