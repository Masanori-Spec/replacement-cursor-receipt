# ReplacementCursorReceipt

[配布ZIPをダウンロード](./ReplacementCursorReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline, bounded Java Matcher replacement migration review. A refactor from a manual find/appendReplacement/appendTail loop to replaceFirst or replaceAll can preserve visible text while changing the matcher's append position, capture state or the caller's builder. A failed replacement does not always leave that builder unchanged. Compare a whole sequence and find the minimum authorized policy changes keeping explicitly selected observations.

## Run

Python 3 standard library and trusted installed OpenJDK **21.0.13.1** source launcher (verified Linux, Python 3.12.16). No packages, network, credentials, arbitrary regular expressions, arbitrary templates, real documents, parser security testing, detection/evasion, or safety claims. Only fixed synthetic ASCII text, fixed pattern and template identifiers, and one local Matcher/StringBuilder. Not a general-purpose replacement tool. Other JVM versions, timeouts or model/native differences HOLD.

    python3 -B replacement_cursor.py plan examples/01-append-cursor-retains-prefix.json --out receipt.json --export replay
    python3 -B replacement_cursor.py check examples/01-append-cursor-retains-prefix.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir rerun

Exit 0 certified/checked; 3 HOLD; 2 invalid input or I/O. Choose fresh paths. Check recomputes the entire receipt. Export includes its own Python replay, fixed Java source, recipe, trace, observations and per-fixture .final/.evidence.json. .final is canonical ASCII JSON of core state followed by LF, not just replaced text. Explicitly protect buffer or result_text to preserve text. No external source is executed.

## Contract

Version 1, 1..12 sequential steps, each old operation and 1..5 unique permitted choices (choice 0 initial candidate), 1..4 named fixtures, 1..60 views. Synthetic text length <=16 using a..j, x, !, space, 0, 1. Prefix empty or bang (builder starts with !). Pattern identifiers: literal=a; pair=(a)(b?); named=(?<head>a)?(?<tail>b); empty=(); star=(a*); ten=(a)(b?)(c?)(d?)(e?)(f?)(g?)(h?)(i?)(j?). The actual patterns are compiled only from bundled literals.

Operations find, reset, clear (external builder only), tail, noop use arg=none. append, first, all, quote use fixed template identifiers, qappend/qfirst/qall apply Matcher.quoteReplacement before the corresponding call. See TEMPLATES in replacement_native.py and the complete examples for all 23 IDs. Examples: literal=X; whole=<$0>; one=<$1>; two=<$2>; ten=$10; leading=$01; zeroes=$00; twenty=$20; named uses head/tail named captures; raw contains a dollar reference and a backslash; escapes contains escaped dollar/backslash/x; badnum, badnumlate, baddollar, badslash, missing, badname, unclosed, badletter, numericfirst deliberately test fixed synthetic error cases. No arbitrary pattern or template interpretation from input.

The append step copies text between current append position and newest match start, expands the replacement, and moves append position to match end on success. Numeric references consume subsequent digits only while a valid group number can be formed; group zero is whole match. A nonparticipating group contributes no text and is [-1,-1,null]; a participating empty group contributes no text but has equal nonnegative endpoints and "". Tail copies the suffix without moving the position, so a repeated tail may duplicate it. Reset resets match/append state, not the external builder; clear resets the builder, not the Matcher. Bulk first/all reset Matcher, return a separate string and leave the external builder unchanged. A malformed template is not evaluated if a bulk search has no hit.

## Pinned-runtime observations, not portable guarantees

On the tested JVM, an out-of-range numeric group can leave the copied prefix and already expanded fragments in the external StringBuilder, without advancing append position. Syntax or unknown-name errors roll back the builder; retrying after partial numeric failure may duplicate prefix. Repeated append of a nonempty match with position past match start throws before interpreting the replacement. A zero-width match at terminal boundary can be followed by find=false with an unusual state: start()/end() retain the prior endpoint, while indexed group(0)/start(0)/end(0) show null/-1/-1. A subsequent append can still act on those endpoints in this runtime. Do not rely on that state across JVM versions or treat it as a valid match. These behaviors are observed diagnostics; a mismatch HOLD, no general guarantee of transactional output, security or validity. StringBuffer overload, callback replacements, region/index find, Unicode, concurrency and arbitrary user text are excluded.

Each stage exposes status, ready, pattern, group_count, groups (indexed triples), span (unindexed start/end), append_position (inferred by measuring a fresh appendTail builder, no internal reflection), tail, buffer, result (void/boolean/text/exception), match_state (none/matched/stale_terminal), matched_text, unmatched_groups, empty_groups, buffer_delta, buffer_changed, cursor_changed, copied_prefix, partial_error, repeated_tail (nonempty tail copy without advancing, even first invocation), buffer_length, result_text, size/output_hex and diagnostic. A matched modeled exception is a certified observation, not a failed tool run. V1 .final includes core fields pattern/group_count/groups/span/append_position/tail/buffer/result. Initial matcher state is undefined for groups/span.

Views specify id, fixture, stage (0 initial, then 1..N), metric, target (old/candidate as hard exact equality, soft secondary objective). At least one hard view. Metrics above plus state. Objective: minimize edited steps relative to candidate 0, then number of changed views (including soft), then lexicographic choice index. Exhaust full first feasible edit depth; cap <=10000 vectors, incomplete proof or any encountered native discrepancy HOLD. No claim outside finite declared choices and fixtures.

## Verification

    python3 -B tests/oracle.py
    for i in 0 1 2 3; do python3 -B tests/matrix.py --shard "$i" > "matrix-$i.json"; done
    python3 -B tests/matrix_merge.py .
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

The planner uses a fixed pattern model and a replacement grammar. An independent oracle enumerates match intervals without regex, expands an independent token table for each template, and exhausts every choice combination. Both are checked against actual JVM calls with state snapshots including a separate tail probe. Model differences never become a successful receipt.

Primary sources: [Java SE 21 Matcher](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/regex/Matcher.html), [Pattern](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/regex/Pattern.html). Native API provides replacement; the tool provides explicit comparison, finite minimum repair and replay evidence. Prior MatcherRegionReceipt compares region/offsets and excludes replacement; RegexCursorReceipt concerns JavaScript exec/test. See VALIDATION.md. MIT with inherited notices; JDK is not bundled.
