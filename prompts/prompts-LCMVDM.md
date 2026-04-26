# Prompts

## 2026-04-26

1. please save all my prompts including this in folder prompts/prompts.md.
2. make a commit for each prompt using conventional commits
3. move prompts from backend folder to root folder, commit will be a fix
4. add files pending to commit and create a commit for the setup of the project (it should have been the first commit)
5. just run git add . and then git commit with a conventional commit for the initial setup of the project (first migration)
6. save skipped prompts
7. You are an experte in OpenSpec and Claude Code. I have to implement this exercise: "Tu misión en este ejercicio es actualizar la base de datos con las nuevas entidades que nos permitan operar el flujo completo de aplicación para diversas posiciones. Usando la IA procede a convertir el ERD en formato mermaid que te proporcionamos, a un script SQL. Analiza la base de datos del código actual y el script SQL y expande la estructura de datos usando las migraciones de Prisma. Recuerda aplicar buenas practicas, como la definición de Indices y la normalización de la base datos, ya que el ERD proporcionado no cuenta con ello." Be aware you have a MCP to connect Postgresql. Propose me what skills to use and if you find it necessary any subagent. Remember to save this prompt and Commit all changes we implement using conventional commits.
8. add a condition to the specs: be careful with destructive migrations that could break frontend. Assume the database and api it's only used by this project.
9. also add to the commit the rest of changes in the repo, and don't forget to update prompts-LCMVDM.md
10. [ERD provided — mermaid diagram with COMPANY, EMPLOYEE, POSITION, INTERVIEW_FLOW, INTERVIEW_STEP, INTERVIEW_TYPE, CANDIDATE, APPLICATION, INTERVIEW entities and their relationships]
11. add prompts to file, please
12. create a readme.md file explaining what we did
