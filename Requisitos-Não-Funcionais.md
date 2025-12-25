# Requisitos Não Funcionais (RNF)
## Segurança
*  RNF18 - Bloqueio de conta por 15 minutos após 3 tentativas falhas de login;
*  RNF19 - Criptografia de senhas utilizando BCrypt (cost factor ≥ 10);
*  RNF20 - Controle de sessão stateless via JSON Web Token (JWT);
## Desempenho
*  RNF21 - Geração de relatórios de produtividade em no máximo 5 segundos;
Usabilidade
*  RNF22 - Interface mobile-first acessível em menos de 3 cliques para registros diários;
## Confiabilidade
*  RNF23 - Integridade dos dados por 5 anos e backups com recuperação em até 4h