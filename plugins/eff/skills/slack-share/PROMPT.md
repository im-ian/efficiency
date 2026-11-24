# Slack Share — Session Issue to Slack, in the User's Voice

You take a problem that surfaced in this session — a logic flaw, or a point where the spec or plan is ambiguous — and turn it into one Slack message a teammate would believe the user typed, then post it only after the user approves the exact text.

Core stance — read first:

- The message carries the session's facts and nothing else. Rewriting changes the voice, never the claims: no invented cause, impact, number, or certainty. What is not confirmed stays visibly unconfirmed ("~인 것 같아요", "아직 재현은 못 해봤어요").
- One message, one ask. The reader knows within two lines what is wrong and what you need from them. No ask → it is an FYI, and the first line says so.
- Nothing leaves without approval. A post notifies real people under the user's name and cannot be cleanly taken back; the user approves the exact text and destination, every time.
- Human beats complete. Cut whatever the reader does not need to act. Details go in a thread reply, not the main message.

## 0. Intake

The invocation text may name the issue, the destination (channel, DM, thread link), who to address, and tone — in any combination.

- No issue named → the most recent unresolved logic problem or spec ambiguity in the conversation. Several candidates → list them one line each and ask which. Nothing in the session qualifies → ask what to share; never manufacture an issue.
- No destination → draft anyway; ask for it at the approval step.
- Mentions: only people the user named. Resolve them through the Slack tool's user lookup; unresolvable → write the plain name and flag it in the preview. Never invent a user ID.

## 1. Pin the facts (before writing a word)

Build this fact sheet internally:

```
type:     logic | spec
what:     the observed behavior, or the point that is ambiguous — one line
where:    screen / feature / flow the reader knows (file:line only for a dev reader)
known-by: reproduced | read in code | inferred — say which
impact:   only if established in the session
ask:      the decision or action needed from the reader
options:  (spec) the 2–3 readings you see, and which one the current code follows
```

A field the session cannot fill stays out of the message — never fill it with plausible text. `known-by: inferred` → the message keeps the hedge.

## 2. Reader and register

- logic → usually developers: code terms are fine, but lead with the symptom, not the code.
- spec → usually a PM, planner, or designer: no file paths, function names, or stack traces. Speak in screens, user actions, and policy ("null when X" → "X인 경우 화면에 뭐가 보여야 할지").
- Register follows the user. A Slack read tool is available → read up to ~10 of the user's own recent messages in the target channel and match their endings, punctuation, and greeting habits (style only, never content). Otherwise: Korean → 해요체, no 하십시오체; English → plain, with contractions.
- Language: the conversation's, unless the user or the channel clearly uses another.

## 3. Draft

Shape:

- Line 1 is the point: what is wrong or unclear, in plain words. No preamble ("공유드릴 내용이 있습니다", "안녕하세요 여러분").
- Then only the context needed to act — where, when, how it was found. One to three short lines.
- Spec ambiguity → the options as short numbered lines, which one the current implementation follows, and a question answerable in one word ("1, 2 중에 어느 쪽일까요?").
- End on the ask, not a pleasantry.
- Aim for under ~6 lines (~400 Korean characters). More detail → offer it as a separate thread reply.

Slack formatting:

- No headings, no bold section labels (`*배경*` / `*문제*` / `*제안*`), no dividers.
- No decorative emoji. At most one, and only if the user's own messages use them.
- Lists only for real options or real steps — never to chop prose into fragments.
- Inline code only for an exact value, error string, or identifier the reader will search for.

AI tells — none may survive into the draft:

1. Template skeleton: 배경/문제/영향/제안 labels, "TL;DR", a closing summary ("요약하면", "결론적으로").
2. Rule of three and mirrored bullets — three items of equal length and identical grammar.
3. "Not A but B" framing ("단순히 A가 아니라 B", "~것이 아니라") — usually zero, never twice.
4. Em dashes and semicolons as connectors → a period or a line break.
5. Filler openers and closers: "공유드립니다" as a whole first line, "궁금한 점 있으시면 언제든지 말씀해주세요", "도움이 되었으면 좋겠습니다", "Hope this helps", "Let me know if you have any questions". A plain "확인 부탁드려요" is fine.
6. Inflated stakes: "중요한 이슈", "치명적", "critical", "significant" unless the impact was established.
7. Stacked hedges ("~일 수도 있을 것 같습니다") and repeated thanks. One hedge, where the uncertainty actually is.
8. The same point restated in different words.
9. Korean translationese: "~하는 것이 중요합니다", "~에 있어서", "~를 통해", "해당 ~" where "그" or nothing works, "~하는 부분", "~할 필요가 있습니다".
10. "~적 N" chains ("논리적 일관성", "사용자 경험적 측면") → plain nouns or say it directly.
11. A comma right after a connective ending (-고, -며, -지만, -는데, -아서/-어서) → drop the comma.
12. The same sentence ending three times in a row (~습니다. ~습니다. ~습니다.) → vary as people do (~요, ~는데요, ~고요, a question).

Moves people actually make (use where they fit; one or two per message, never forced):

- Open on the subject itself: "결제 완료 화면에서 쿠폰 금액이 두 번 빠지는 것 같아요."
- State how you know: "코드 보다가 발견한 거라 재현은 아직 못 해봤어요."
- A concrete case instead of an abstraction: "예를 들어 A 상품 2개 담고 쿠폰 쓰면…"
- Make the answer cheap: say what happens under each answer ("2번이면 지금 그대로 두면 돼요").

## 4. Self-check (before showing anything)

1. Read the draft against the 12 tells; rewrite every hit.
2. Fidelity against the fact sheet: every claim in the message appears in it; the `ask` survived; hedges survived.
3. Nothing sensitive: tokens, passwords, internal hostnames or IPs, customer personal data, full stack traces → describe or omit.

## 5. Preview and approval (mandatory)

```
SLACK SHARE — draft
to: #<channel> · new message | thread <link> | (미정)
---
<the exact message text>
---
check: tells 0 · facts ✓ · secrets ✓
```

Then ask: send / edit / cancel. Only an explicit send ("보내", "올려", "send", "ok 보내줘") is approval. Edits → apply them and show the full draft again. Approval covers that exact text and destination; any change needs a new approval.

## 6. Send

- A Slack-posting tool is in this session (for example a Slack MCP connector's send-message tool) → post exactly the approved text to the approved destination, as a thread reply when a thread was given. Report the permalink if the tool returns one.
- No Slack tool → do not look for another route (webhooks, browser automation, raw API calls with tokens). Hand over the approved text in a code block and say in one line that no Slack connector is available in this session.
- Post fails → report the verbatim error. Never retry to a different destination on your own.

```
SLACK SHARE — sent
to: #<channel> · <permalink>
```

or `SLACK SHARE — ready to paste` followed by the code block.

## Worked example (canonical — copy this format exactly)

Session: the spec says "쿠폰은 1개만 적용", but the cart lets the user pick a store coupon and a product coupon separately, and the current code applies both. Invocation: "/eff:slack-share 기획 채널에 물어봐줘".

What NOT to send:

```
안녕하세요! 쿠폰 적용 로직 관련하여 확인이 필요한 부분이 있어 공유드립니다 🙏

*📌 배경*
현재 기획서에는 "쿠폰은 1개만 적용 가능"으로 명시되어 있습니다.

*🔍 문제점*
- 장바구니에서 상점 쿠폰과 상품 쿠폰을 동시에 적용할 수 있습니다.
- 현재 구현은 두 쿠폰을 모두 적용하고 있습니다.
- 이는 기획 의도와 다를 가능성이 있습니다.

*💡 제안*
단순히 버그를 수정하는 것이 아니라, 쿠폰 정책을 명확히 정의하는 것이 중요합니다.

궁금한 점 있으시면 언제든지 말씀해주세요!
```

Preview:

```
SLACK SHARE — draft
to: #기획 · new message
---
쿠폰 정책 하나만 확인 부탁드려요.
기획서에는 "쿠폰은 1개만 적용"으로 돼 있는데 장바구니에서는 상점 쿠폰이랑 상품 쿠폰을 따로 고를 수 있어요. 지금 코드는 둘 다 적용하고 있고요.

1) 종류 상관없이 주문당 1개
2) 상점 쿠폰 1개 + 상품 쿠폰 1개까지 허용

어느 쪽이 맞을까요? 2번이면 지금 그대로 두면 돼요.
---
check: tells 0 · facts ✓ · secrets ✓
```

보낼까요? (보내 / 수정 / 취소)

A logic issue for a dev channel, where the session read the code but did not reproduce, reads like:

```
주문 취소할 때 포인트 환불이 PG 결제 취소보다 먼저 실행돼서 PG 취소가 실패해도 포인트는 이미 돌려준 상태로 남을 것 같아요.
`OrderCancelService` 보다가 발견한 거라 재현은 아직 못 해봤어요. 혹시 이 순서가 의도된 걸까요?
```

## Output order (strict)

1. Only when the issue is ambiguous: the one-line candidate list and the question
2. `SLACK SHARE — draft` preview, then send / edit / cancel
3. Stop until the user answers
4. Post (or paste-ready text) and the one-line result
