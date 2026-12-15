# Configurazione Safety Ethernet/IP

PLC funge da Ethernet/IP SCANNER (Master), il robot funge da Ethernet/IP ADAPTER (Slave).

## 1. Scaricare le Opzioni Robot
- A05B-2600-J567 ! DCS Pos./Speed check
- A05B-2600-R784 ! Ethernet/IP Adapter
- A05B-2600-R713 ! EtherNet/IP Safety (include la A05B-2600-J568 ! DCS Safe I/O Connect)

## 2. Configurazione Ethernet/IP standard
1. Il robot deve avere scaricata l'opzione Ethernet/IP Adapter.
2. Selezionare la porta #2 CD38B (la porta 2 è ottimizzata per Ethernet/IP) e configurare indirizzo IP, con maschera 255.255.255.0 nella sezione:
```text
MENU
→ SETUP
→ Host Comm
```
3. Fare INIT.
4. Fare un Cycle Power (riavvio controllore) per applicare le modifiche.
5. Sempre in Host Comm, verificare la connessione con il PLC inserendo l'indirizzo del PLC nella tabella Host (Host Name (LOCAL) - Internet Address) e premendo PING.



## 3. Configurazione DCS CIP Safety (DCS: Dual Check Safety)
5. Configura con ENABLE, CIP Safety Input e Output Size coerentemente con il PLC (4words di solito), Config Signature Date/Time con FIXED (se si usa il metodo AOP) o con ACTUAL (se si usa lo standard module):
```text
MENU
→ SYSTEM
→ DCS
→ CIP Safety
```
6. Fare APPLY delle modifiche alle impostazioni DCS, poi fare un Cycle Power (riavvio controllore).



## 4. Configurazione EtherNet/IP Connection Size
7. Scegliendo la prima connessione disponibile (Connection1), impostare Enable=FALSE e il Type=ADP (Adapter):
```text
MENU
→ I/O
→ EtherNet/IP
```
8. Con Connection1 evidenziata, premere CONFIG per impostare nome connessione, dimensione Input e Output a 4 words (1word=16bit=2bytes)

## 5. Configurazione EtherNet/IP – CIP Safety
9. Tornare indietro con PREV, poi con la connessione ancora evidenziata, premere SAFETY per impostare Ethernet Interface: Port #2 (deve essere la stessa della configurazione Ethernet, la porta 2 è la più ottimizzata per EtherNet/IP).
10. Tornare indietro con PREV e abilitare la connessione con Enable=TRUE.
11. Fare un Cycle Power (riavvio controllore) per applicare le modifiche.
12. A seguito del riavvio del controllore, DI e DO saranno mappati automaticamente su RACK 89.
La mappatura può essere poi modificata in base alle proprie esigenze.
13. Assicurarsi di collegare a terra la schermatura del cavo Ethernet.
14. Stati connessione:
- OFFLINE: disabilitata
- ONLINE: scheda abilitata – in attesa connessione master
- PENDING: in attesa di riavvio, dopo modifica impostazioni
- RUNNING: comunicazione attiva – connessione OK


## 6. DCS Safety Signature
15. Per comunicazione con Rockwell Automation PLC modificare il valore in esadecimale (Hex):
```text
MENU
→ SYSTEM
→ DCS
→ Signature Number
```
Il codice esadecimale legato al Total andrà inserito nella configurazione lato PLC. 
Se si era selezionato Time FIXED, basterà inserire il codice, altrimenti con ACTUAL, bisognerà anche specificare la data e l'orario considerando il fuso orario usato dal Safety Network Configuration Tool e aggiungendone l'offset.




## 7. Tipi di segnali DCS
### CSI e CSO (CIP Safety Input e CIP Safety Output)
Segnali scambiati con la rete EtherNet/IP Safety:
- CSI: usati per i segnali safety in ingresso al robot
- CSO: usati per i segnali safety in uscita dal robot

### SSO (Safe System Output)
N.B.: la funzione di arresto associata si attiva quando SSO=OFF.
Comandi al sistema:
| Segnale | Nome | Funzione quando OFF | Allarme |
|---|---|---|---|
| SSO[1] | C_SVOFF | Decelerazione, arresto e disalimentazione servo | SRVO-406 |
| SSO[2] | C_FENCE | Decelerazione, arresto e disalimentazione servo (in modalità AUTO) | SRVO-407 |
| SSO[3] | C_EXEMG | Disalimentazione servo e arresto immediato | SRVO-408 |
| SSO[4] | C_SVDISC | Disalimentazione servo e arresto immediato | SRVO-409 |
| SSO[5] | C_NTED | Disalimentazione servo e arresto immediato (in modalità T1/T2) | SRVO-410 |
| SSO[6] | C_T1 | Selezione modalità T1 | – |
| SSO[7] | C_T2 | Selezione modalità T2 | – |

- solo SSO[6] ON: modalità T1
- solo SSO[7] ON: modalità T2
- SSO[6] e SSO[7] entrambi OFF: modalità AUTO
- SSO[6] e SSO[7] entrambi ON: Invalid (SYST-037, SRVO-411) 

### SSI (Safe System Input)
Informazioni safety interne al robot dello stato del sistema:
| Segnale | Nome | Funzione | ON | OFF |
|---|---|---|---|---|
| SSI[1] | SVOFF | Stato EGS1/EGS2 | Entrambi i circuiti chiusi | Almeno un circuito aperto |
| SSI[2] | FENCE | Stato EAS1/EAS2 | Entrambi i circuiti chiusi | Almeno un circuito aperto |
| SSI[3] | EXEMG | Emergenza esterna EES1/EES2 | Entrambi i circuiti chiusi | Almeno un circuito aperto o emergenza attiva |
| SSI[4] | – | Non utilizzato | – | – |
| SSI[5] | NTED | Abilitazione uomo presente (Deadman) | Circuiti NTED chiusi e Deadman correttamente premuto | Circuito NTED aperto, Deadman rilasciato o premuto troppo forte |
| SSI[6] | OPEMG | Pulsanti di emergenza operatore e Teach Pendant | Entrambi rilasciati | Almeno uno premuto |
| SSI[7] | AUTO | Modalità automatica | AUTO | Non AUTO |
| SSI[8] | T1 | Modalità manuale T1 | T1 | Non T1 |
| SSI[9] | T2 | Modalità manuale T2 | T2 | Non T2 |
| SSI[10] | MCC | Alimentazione servo | Servo ON | Servo OFF |
| SSI[11] | CSBP | Bypass CIP Safety | Bypass attivo | Bypass non attivo |
| SSI[12] | POSSPD CHECK ENB | Controllo posizione/velocità DCS | Abilitato | Disabilitato |
| SSI[13] | CONF_OK | Validità configurazione DCS | Configurazione valida | Configurazione disabilitata o non valida |
| SSI[14] | F_IPAR_CRC | Controllo CRC PROFINET Safety | Valore diverso da zero | Valore zero |




## 8. Mappatura tag PLC ai segnali CSI e CSO
16. Scegliere quali segnali CSI e CSO usare, dandogli un nome:
```text
MENU
→ SYSTEM
→ DCS
→ Safe I/O Status
→ [DATA]>CSI e CSO
```


## 9. Associazione segnali CSI alle funzioni DCS
17. Associare i segnali CSI/CSO agli SSO/SSI:
```text
MENU
→ SYSTEM
→ DCS
→ Safe I/O Connect
```
Per esempio SSO[2]=CSI[1] oppure CSO[1]=SSI[5] o ancora CSO[2]=CPC[1]

**Ad ogni modifica effettuare l’apply della DCS e riavviare il controllore!!**



# BACKUP INFO
Questi file possono essere ricaricati solo con un CTRL start.
- `SYSCIPS.SV`: include Safety I/O Size, Enable/Bypass setting, e quale interfaccia è configurata per CIP-Safety.
- `DCSIOC.SV`: include la configurazione Safety I/O Connect.
- `SYSHOST.SV`: include le principali informazioni Ethernet, come IP Address, Subnet Mask.




# Corrispondenza Staubli-FANUC
- USIA CSI[1] SSO[3] Richiesta di arresto di emergenza cella
- USIB CSI[2] SSO[1] Richiesta arresto di protezione in manuale
- USIC CSI[3] SSO[1] Richiesta arresto di protezione in automatico
- USID CSI[4] SSO[1] Richiesta arresto di protezione in entrambi i modi

- USOA CSO[1] Stato arresto di emergenza
- USOB CSO[2] SSI[7],SSI[8],SSI[9] Modalità manuale/automatica
- USOC CSO[3] SSI[10] Stato potenza servo





# Configurazione Safety Ethernet/IP lato PLC Rockwell Automation
**Capitolo 11.2.3.1**: GuardLofix safety PLC example using AOP. (Dual Check Safety - Operator's Manual [B-83184EN_14].pdf)



https://techtransfer.fanucamerica.com/tech-transfer/configure-robot-eip-safety-to-plc-using-add-on-profile

https://techtransfer.fanucamerica.com/tech-transfer/configure-robot-eip-safety-to-plc-using-generic-module

Caricare file EDS del robot sul PLC.

