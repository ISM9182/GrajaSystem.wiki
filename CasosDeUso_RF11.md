### RF11

<img width="867" height="479" alt="RF11" src="https://github.com/user-attachments/assets/47c14cf2-1b31-422b-ade8-0145960efe8f" />


#### Atores:
*  Sistema (processo automático);
*  Usuário (Administrador, como destinatário da notificação);
#### Pré-condições
*  O administrador deve estar autenticado no sistema (para receber as notificações);
*  Deve existir ao menos um lote cadastrado com idade ≥ 16 semanas;
*  Deve existir histórico de registros de produção de ovos (RF10);
*  O sistema deve conhecer a capacidade produtiva máxima esperada para a linhagem do
lote (configurada previamente);
#### Fluxo Principal
1. O sistema monitora continuamente os registros de produção de ovos (RF10) de cada
lote;
2. Para cada lote:
*  O sistema calcula a taxa de postura diária:

Taxa de Postura=Ovos coletados no diaQuantidade de galinhas do
lote×100\text{Taxa de Postura} = \frac{\text{Ovos coletados no
dia}}{\text{Quantidade de galinhas do lote}} \times 100Taxa de
Postura=Quantidade de galinhas do loteOvos coletados no dia×100

3. O sistema compara a taxa com os limites:
○ ≥ 5% → identifica início de postura.
○ ≥ 90% → identifica pico de postura.
4. Quando um dos marcos é atingido, o sistema gera automaticamente uma notificação
ao administrador;
5. O administrador recebe a notificação (ex.: na interface do sistema ou por e-mail/app);
#### Fluxos Alternativos
* ##### FA1 – Sem dados de produção disponíveis:
*  Se não houver registro de produção para o lote no dia, o sistema não realiza
 cálculo e aguarda novos dados.
* ##### FA2 – Taxa abaixo dos limites:
*  Se a taxa de postura estiver abaixo de 5% ou entre 5% e 90% (sem atingir
90%), o sistema apenas continua o monitoramento, sem notificar.
* ##### FA3 – Notificações repetidas:
*  O sistema deve garantir que a notificação de início de postura ou pico de
postura seja enviada apenas uma vez por lote, evitando alertas duplicados.