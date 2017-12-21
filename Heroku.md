I am seriously considering learning how to deploy this app with Heroku.  This page tracks my thoughts towards that goal.  I am also considering doing deployment with BuildBot, though it is questionable if that's even necessary.  BuildBot would watch, what, the GitHub repo and deploy whenever there appeared a new release tag?  Figure that out.

Also document it.

Heroku requires a little additional structure in the repository, but not much.  There's also a `heroku local` command for running your processes on your dev box.  This might be desirable.

For secrets management, I might write a [Vault](https://www.vaultproject.io/docs/index.html) dyno.  Vault may not be happy to run on a dyno, however, since dynos are cycled daily and that probably requires the vault to be unsealed each time.

To keep the front-end processes front-end focused, some kind of message queue driving workers that do the actual work might be indicated.  Or we might want to wait for the work to be done; I don't really anticipate any of them taking long enough for it to be worthwhile.