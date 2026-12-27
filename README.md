# render

Runs a private content engine on GitHub's public runners. This repo holds only workflows: each one checks out the
engine's own (private) code at run time with a token. Run logs print nothing of the engine: renders and clips are
named by a hash only, and the engine's runs say only whether they finished. Their output is kept privately.
