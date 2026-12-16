# gta-bot

Só executa workflows do GitHub Actions. O código, os dados e os registos são privados.

- Cada execução descarrega o repositório privado `letimcook/gta-agendador` com o secret `ESTADO_TOKEN`.
- A saída dos comandos não aparece no registo público: vai encriptada no artefacto `registo`.
- Não aceita contribuições: não há workflows activados por pull requests.
