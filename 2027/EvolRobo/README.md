# Evolutionary robotics, spring 2027: course site

Live at https://mec-lab.github.io/teaching/2027/EvolRobo/

| To change | Edit |
|---|---|
| Class dates, lecture names, readings | `data/schedule.json` |
| How lectures are grouped into segments | `data/lectures.json` |
| The coding tree, session names, CS5060 names | `data/coding.json` |
| One coding session's instructions | `sessions/NN.json` (two digits, e.g. `sessions/05.json`) |
| How the page looks or behaves | `index.html` |
| The schedule table (built from the same `data/` files; only the final-presentations row is written in it) | `schedule.html` |

A session with no file shows "Instructions for this session are not posted yet."
A session file holds: `draft`, `picture`, `parts` and `quizIntro`. Each part is one piece of
the program: a `concept` (`term`, `text`) or a `title`, then the lists `build`, `run`
and `questions` (shown as Quiz), in that order. Optional `grad`: a whole entry of the same shape,
shown in the CS5060 view.
Text between backticks in an item is shown as something to type.
Items are numbered automatically as session.item (5.9 is session 5, item 9).

Instructions open from a session's name once its class has ended (9:45 am Eastern).
To review drafts, add `?preview` before the `#` in the address: every posted session opens.
To see the page as of some date, add `?asof=2027-02-03` instead.

Rule for editing: one person or agent per file at a time. Pull before you push.
The page loads these files over http, so to view it locally run
`python3 -m http.server` in this folder and open the address it prints.

`glossary.html` is a two-column table of terms and the coding session that first introduces each. The terms are in `data/glossary.json`: add one line per term.
