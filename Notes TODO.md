


- war stories about not git ignoring the lock file, and always including it in the prod too cuz latest version of a package might break your code , it doesn't matter if you have the ^ in the version to not go to the next version rather just do patches updates, idk but i think not all packages respect that, true story, happened in sema-sim, where the local version totally worker but the prod one didn't all because i didn't copy the lock file when building the image in Dockerfile 
- same thing for pnpm idk if you already make a note for it or not
- 