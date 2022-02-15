* **Open** session: `screen -S <session_name>`
  * Detach: `Ctrl`+`a` followed by `d`
* **List** sessions: `screen -ls`
  * Those marked "attached" are running and have a controlling terminal
* **Resume** "detached" session: `screen -r <session_id>`
* **Resume** "lost" session (e.g. after connection broke): `screen -d -r <session_id>` (detach and reattach)
* **Rename** session:
  1. Attach to the session in question
  1. Press `ctrl` + `a`
  1. Type `:sessionname <session_id>` (yes, the first colon is needed there, no extra spaces)
  1. Type `enter`