# Testes no Thunder Client (ordem recomendada)

1. POST http://localhost:8080/api/professores
   {"nome":"Maria Silva","email":"maria@isced.ao","especialidade":"Informática"}
2. POST http://localhost:8080/api/disciplinas
   {"nome":"Programação VI","cargaHoraria":60,"professor":{"id":1}}
3. POST http://localhost:8080/api/estudantes
   {"nome":"João Pedro","matricula":"2026001","email":"joao@isced.ao"}
4. POST http://localhost:8080/api/classificacoes
   {"nota":16.5,"observacao":"Bom","estudante":{"id":1},"disciplina":{"id":1}}
5. GET  /api/classificacoes/estudante/1
6. Erros: GET /api/professores/99 (404) | POST com nota 25 (400)

# Git / GitHub (commits semânticos)
git init
git add . && git commit -m "chore: estrutura inicial do projeto Spring Boot"
git add src/main/java/com/escola/api/model && git commit -m "feat: adiciona entidades JPA"
git add src/main/java/com/escola/api/repository && git commit -m "feat: adiciona repositories"
git add src/main/java/com/escola/api/exception && git commit -m "feat: tratamento global de excepções"
git add src/main/java/com/escola/api/service && git commit -m "feat: adiciona services com regras de negócio"
git add src/main/java/com/escola/api/controller && git commit -m "feat: adiciona controllers REST"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/api.git
git push -u origin main
