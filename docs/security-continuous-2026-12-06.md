# Segurança contínua — fase 1 (06/12/2026)

- Dependabot: atualização semanal via PR, sem auto-merge; revisar patches, minor e atualizações de Actions. Atualizações major de npm devem ser avaliadas separadamente.
- Ativar Dependabot alerts e security updates nas configurações do GitHub. O YAML configura atualizações de versão, não comprova que alertas estão ativos.
- Antes de aceitar novos PRs, validar runners isolados, checks, lockfile e testes existentes. Não liberar segredos de produção para PRs.
- Actions externas dos workflows foram fixadas pelo SHA integral de commits verificados nas tags dos repositórios oficiais, preservando as versões anteriores. Dependabot gerencia as futuras revisões; não atualizar automaticamente sem testes.
- Confirmar proteção da branch padrão com exigência de PR/checks. Em repositórios privados, a API de rulesets retornou 403 solicitando GitHub Pro; não tornar o código público para contornar a limitação.

## Site
- PRs passam por build e validação de CSP/SRI; não fazem upload Pages nem deploy. A publicação segue restrita à main.
- Não há dependências npm declaradas; monitorar Actions e bibliotecas CDN (SRI + versão explícita).
- Confirmar cabeçalhos HTTP no Cloudflare conforme docs/security-headers.md, sem aplicar CSP genérica que quebre scripts existentes.
