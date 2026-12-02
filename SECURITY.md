# Política de segurança

## Reportar uma vulnerabilidade

Abra uma issue marcada como `security` ou contate o mantenedor em https://github.com/modestorafa . Não divulgue detalhes exploráveis publicamente antes da correção.

## Defesas embutidas no arquivo

- Content-Security-Policy: `default-src 'none'`; nenhum script, objeto, iframe ou formulário externo; `connect-src` limitado a `https:` e `http://localhost`.
- Chaves de API cifradas em repouso no `localStorage` com AES-GCM-256, chave derivada de senha-mestre do usuário via PBKDF2-SHA-256 (310.000 iterações, salt aleatório). As chaves descriptografam apenas em memória, no momento do uso; o botão de cadeado limpa memória e campos.
- Migração única automática de chaves legadas em texto plano, com opt-in do usuário.

## Limites conhecidos

Malware no nível do sistema operacional (keyloggers, trocadores de clipboard) está fora do alcance de qualquer aplicativo web. Defesas do lado do usuário: conferir o SHA-256 publicado a cada release antes de executar, manter navegador e sistema operacional atualizados.
