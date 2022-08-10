## WordPress root-level configuration settings.

// use any # instead of false
```define('WP_POST_REVISIONS', false);```

```
// development, staging, production
define('WP_ENVIRONMENT_TYPE', 'development'); 

// show Debug messages
define( 'WP_DEBUG', true);

// hide Debug messages, but save to debug.log
define('WP_DEBUG_DISPLAY', false);
define('WP_DEBUG_LOG', true);

// turn off theme and plugin editing (Pagely already does this)
define('DISALLOW_FILE_EDIT', true);


Generally not used
// Set autosave interval to 1x per year
define( 'AUTOSAVE_INTERVAL', 60*60*60*24*365 ); 

// Empty trash now: Zero days
define( 'EMPTY_TRASH_DAYS',  0 ); 

// turn off ALL updating (use sparingly)
define('DISALLOW_FILE_MODS', true);
```