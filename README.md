# render

Renders videos for a private content engine on GitHub's public runners. This repo holds only the workflow: the
engine checks out its own (private) code at run time, renders what it handed over through Google Drive, and
starts the engine again. Run logs name renders by a hash only.
