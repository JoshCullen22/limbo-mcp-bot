# Repository instructions

Follow the repository owner’s review and release rules.

Stage only your changes. Run `git -c core.hooksPath=.githooks commit` to check staged Python and shell comments. The hook uses the Grok Jobs checkout at `${GROK_JOBS_ROOT:-$HOME/grok-jobs}`.
