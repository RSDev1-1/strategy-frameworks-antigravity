# Boards, the less usual steps

The Strategy Frameworks server lists its frameworks with `list_frameworks` and opens them as boards with `open_framework`. Three more tools open the same boards, each for the frameworks of one kind of work: `market_situation_board`, `strategic_options_board` and `strategy_choices_board`. Response Shift runs no model on a board. The strategist is a consultant at work for a client, or a founder at work on their own venture. They sign in once with a Response Shift account; each account has 60 tool calls an hour and 300 a day. You choose the framework, and the board the strategist submits is their input for what you are working on together.

## Choose and fill

- When the question spans more than one, open more than one. For example, weigh the markets on an options matrix, then list what the winner rests on with bets and assumptions.
- Where Product Wingman or Project Wingman is connected too, the server's instructions say which one opens a board that several of them have.
- Call `open_framework`, or the tool named for that kind of work, with `framework_id`. Add `product_name` (the company, the venture or the offer) or `product_context` only when the strategist gave them.
- On the options matrix the strategist gives each criterion a weight and each option a score, both from 1 to 5, and the board works out the totals and the order as they type. A strategist who wants to weigh the options themselves gets the matrix with the options and criteria filled in and the weights and scores left empty.
- When the strategist asks you to draft the board, you may add entries or estimates of your own. List the text of every one of them in `assumed`, including entries whose numbers are your estimate. The board marks them as yours. Never pass your own estimate off as the strategist's, and do not add entries only to make the board look complete.

## After Submit

- The submission arrives as the strategist's message handing you the board as input for what you are working on together. It carries the board as text, the board data, the facts and checks the board computed, and which entries are still yours.
- Do not review the board or grade it unless the strategist asks. When they ask, review it in your own way.
- The facts and checks are worked out by code from the entries. You do not need to recompute them.
- Entries that are still yours are your own estimates: the strategist has not changed or confirmed them yet.
- Offer to reopen the board with the changes the strategist wants.
- To reopen a submitted board with changes, pass `board` set to the submitted board data, edited. Do not send `prefill` as well. List in `assumed` the entries the submission says are still yours, and any you add.

## No board? Work in text

When a tool ends with the app asking the strategist to sign in, the strategist receives the board in the next turn after signing in, with the entries you pass then. Say that in one line.

If no board appears for another reason, for example in a terminal, work through the framework's sections with the strategist in the conversation, one at a time. The `open_framework` result lists the sections and the checks the board raised; tell the strategist the checks.
