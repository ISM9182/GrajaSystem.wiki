### RF02
<img width="773" height="361" alt="RF02" src="https://github.com/user-attachments/assets/f4e7a28b-eab5-4a1c-8a28-70606c677858" />

### Descrição: 
O sistema deve autenticar os usuários cadastrados através de login com e-mail e
senha;

#### Atores:
*  Usuário (não autenticado).
#### Pré-condições:
*  O usuário deve já estar cadastrado no sistema;
*  O usuário deve fornecer e-mail e senha;
#### Fluxo principal:
1. O usuário acessa a funcionalidade “Login”;
2. O sistema exibe a tela de autenticação com os campos: E-mail e Senha;
3. O usuário informa e-mail e senha;
4. O sistema valida o formato do e-mail e verifica se os campos foram preenchidos;
5. O sistema consulta no banco de dados se o e-mail e a senha correspondem a um
usuário cadastrado;
6. Caso os dados estejam corretos, o sistema autentica o usuário;
7. O sistema redireciona o usuário para a página inicial do sistema (ou dashboard);
Fluxos Alternativos
* #### ● A1 – Campos em branco:
* ○ Se o usuário deixar e-mail ou senha em branco, o sistema exibe a mensagem:
“Preencha todos os campos obrigatórios” e retorne ao passo 2.
* #### ● A2 – E-mail inválido:
* ○ Se o e-mail informado não estiver em formato válido, o sistema exibe a
mensagem: “Formato de e-mail inválido” e retorna ao passo 2.
* #### ● A3 – Usuário não cadastrado:
* ○ Se o e-mail informado não existir no banco de dados, o sistema exibe a
mensagem: “Usuário não encontrado” e retorna ao passo 2.
* #### ● A4 – Senha incorreta:
* ○ Se o e-mail existir, mas a senha não corresponder, o sistema exibe a
mensagem: “Senha incorreta” e retorna ao passo 2.
* #### ● A5 – Conta bloqueada (opcional):
* ○ Caso a aplicação implemente bloqueio após várias tentativas falhas, o sistema
exibe a mensagem: “Conta bloqueada. Tente novamente mais tarde” e encerra
o fluxo.
