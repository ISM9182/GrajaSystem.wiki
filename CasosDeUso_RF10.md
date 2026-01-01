### RF10

<img width="883" height="561" alt="RF10" src="https://github.com/user-attachments/assets/b1919e04-4d2c-4056-ad3a-5edef9e8e9a3" />


#### Atores:
*  Usuário (Administrador);
##### Objetivo: 
Registrar diariamente a quantidade de ovos coletados, informando data (dia, mês e
ano) e salvando os dados no sistema para controle da produção e identificação de possíveis
picos de postura;
#### Pré-condições:
*  O sistema deve estar funcionando;
#### Fluxos Alternativos
*  ##### Data informada inválida:
1. O sistema detecta uma data inválida (ex.: 31/02, ano negativo, etc.).
2. O sistema exibe erro:
“Data inválida. Favor preencher corretamente.”
3. O sistema retorna ao passo referente ao campo incorreto.
*  ##### Quantidade inválida:
1. O usuário informa quantidade negativa, zero ou texto inválido.
2. O sistema alerta:
“Quantidade inválida. Informe apenas números positivos.”
3. O fluxo retorna ao passo 7.
*  ##### Falha ao salvar os dados:
1. O sistema tenta salvar e ocorre erro.
2. O sistema informa:
“Erro ao salvar. Tente novamente.”
3. O fluxo volta ao passo 8 (confirmação).
