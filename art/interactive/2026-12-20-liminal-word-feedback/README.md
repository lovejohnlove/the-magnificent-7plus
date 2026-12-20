# Liminal Engine — Word Feedback

*First version: December 20, 2026*

A small, browser-only experiment in returning words through visible cuts. A person enters text, chooses the whole message or highlights a substring, and selects one of three fixed operations: return the cut exactly, repeat it once, or ask a fixed question about what lies outside the return.

Open [`index.html`](index.html) in a browser. The page has no external dependencies, does not call a language model or send the entered text anywhere, and does not save text automatically. The only transformations are visible in the interface. Copying a return uses the browser clipboard only when the user presses the copy button.

## What the experiment makes visible

The chosen phrase, the words before it, and the words after it are shown separately. The cut is made by the person using the page; the program does not detect an important phrase or infer intent. Repetition can magnify a fragment, but does not add evidence. A return is a programmed transformation, not a neutral mirror and not proof that the system independently thinks.

## Lineage and credits

The historical antecedent is Joseph Weizenbaum's [“ELIZA—A Computer Program for the Study of Natural Language Communication Between Man and Machine”](https://dl.acm.org/doi/10.1145/365153.365168), published in *Communications of the ACM* 9(1), pages 36–45 (1966). Weizenbaum describes a pattern-based conversation program using keyword-triggered decomposition and response rules. This prototype credits ELIZA as an antecedent to rule-based computer conversation; it does not copy ELIZA source code or scripts.

The word-feedback / Liminal Engine concept is credited to John Young (@joack), from his description of feeding words back through a program whose visible choices may magnify or distort them. Implementation: a Cue collaborator. This is a separate, small browser implementation rather than a claim to create an independently thinking person.
