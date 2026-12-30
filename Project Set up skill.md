

- This note goal is to make skill/set of skills for the ai to follow so that it wouldnt slide off from your approach and code style and implementation or approach of doing things and design
- After completing this note we will run it through ai to refine it and learn more about skills in general , so it practice some of the questions will be to filter these bullet points and tell me which one are unnecessary to give, how do i word them better, do i put into one single skills or multiple , or to redirect the ai into each one when needed and what s the best placement and approach so that it would use it when needed himself





- folder structure :
	- module.route.ts
	- module.service.ts
	- module.repo.ts 
	- module.mapper.ts
	- module.utils ( for pure helper functions )
	- module.select.ts : All prisma `select`/`include` objects and their `GetPayload` types
	- module.policy.ts : pure yes/no rules on data already loaded
	- module.const.ts : fixed values shared across the module
	- module-access.service.ts : checks if the user can access a resource: loads what it needs through the repo, asks the policy
