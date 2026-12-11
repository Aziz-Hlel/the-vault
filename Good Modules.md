

- **Purpose :** the reason i made this not is that a lot of the times i would make a good module (good based on the current level i'm on) in a proejct then i forgt about it and when i start a new one or something or when trying to update one from another proejct i forget where i made that module and since my current approach for module are almost never in the base-mono because i refactor every 15 mns this note is mafe to track my lastest updates


	- frontend : almost all in sanabor
	- migration to bun : fessummit
	- db : sanabor
	- socket : sanabor
	- auth : sanabor
	- packages/contracts : sanabor
	- docker : fessummit
	- envs : fessummit
	- infiscal : fessummit
	- monorepo tsconfigs : sanabor
	- socket : sanabor
	- infiscal : sanabor
	- media : sanabor
	- cors : sanabor
	- cicd : sanabor with caveat like fix the API_PORT and SERVER_PORT it kinda look like duplicate , you need to get rid of one, and if i m not mistaken the ports get exposed to the local machine in the instance since i need those ports exposed in local to test the stage working, removed the need for github access key and replaced it with the cicd own temporarly one instead
	- 







--- 

- Some erros in the base monorepo : 
	- add crash-handler.ts file and import in at the top of the index , because bun doesnt print the cause of an error when it s uncaught
	- cors change the '*' to true 
	- ALLOWED_ORIGIN_PATTERNS zod schema 
	- remove CORS_ORIGIN from the env if exists and the env schema
	- new corsSchema, take it from sanabor
	- cicd : sanabor with caveat like fix the API_PORT and SERVER_PORT it kinda look like duplicate , you need to get rid of one, and if i m not mistaken the ports get exposed to the local machine in the instance since i need those ports exposed in local to test the stage working
	- 