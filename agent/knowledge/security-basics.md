# Fundamentos de Segurança da Informação

## 1. O que é segurança da informação?

Segurança da informação é a prática de proteger dados e sistemas contra acessos não autorizados, alterações indevidas e interrupções.

## 2. Tríade CIA

A segurança da informação possui três princípios fundamentais:

- **Confidencialidade:** garantir que somente pessoas autorizadas tenham acesso às informações.
- **Integridade:** garantir que os dados não sejam alterados indevidamente.
- **Disponibilidade:** garantir que sistemas e informações estejam acessíveis quando necessário.

## 3. Vulnerabilidades

Uma vulnerabilidade é uma falha em um sistema, aplicação ou configuração que pode ser explorada e comprometer sua segurança.

Exemplos:
- SQL Injection.
- Cross-Site Scripting (XSS).
- Senhas fracas.
- Falhas de autenticação.
- Sistemas desatualizados.
- Configurações incorretas.

## 4. SQL Injection

SQL Injection é uma vulnerabilidade que ocorre quando entradas fornecidas pelo usuário são inseridas indevidamente em consultas SQL.

Uma das formas de prevenção é utilizar consultas parametrizadas, evitando que entradas sejam interpretadas como comandos SQL.

## 5. Avaliação de riscos

A análise de vulnerabilidades deve considerar:

- **Impacto:** consequência que a exploração pode causar.
- **Probabilidade:** possibilidade de a falha ser explorada.
- **Severidade:** nível geral de risco associado à vulnerabilidade.

## 6. Boas práticas de segurança

- Utilizar senhas fortes e autenticação multifator.
- Manter sistemas e aplicações atualizados.
- Validar entradas fornecidas pelos usuários.
- Utilizar consultas parametrizadas.
- Aplicar o princípio do menor privilégio.
- Realizar testes de segurança em ambientes autorizados.
- Monitorar atividades suspeitas.

## 7. Referências

- OWASP: https://owasp.org/
- CWE: https://cwe.mitre.org/
- MITRE ATT&CK: https://attack.mitre.org/

## 8. Uso responsável

Toda análise prática deve ocorrer em sistemas próprios ou com autorização explícita. O objetivo é identificar riscos, compreender vulnerabilidades e orientar correções seguras.