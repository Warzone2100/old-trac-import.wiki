## Sound Architecture

The basic engine needs the following API:

 * Start menu or in-game music.
 * Stop music.
 * Play sound effect.
 * Pause and resume sound effects.
 * Initialize and shut down sound system.

...

We can assume that the OpenAL implementation can handle at least 16 sources at once, and we should try to utilize these slots intelligently according to some sorting criteria. Currently only one type of sound is played simultaneously (eg only one truck is played at once). We want a mix of continuous sounds, such as engines running and oil wells pumping, and one-off sounds such as shots being fired and clicks being made.

[Category:Development ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Development#)
