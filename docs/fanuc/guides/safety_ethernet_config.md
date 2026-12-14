# Configurazione Safety Ethernet/IP

PLC (Scanner) - Robot (Adapter)

## 1. Definire le Opzioni Robot
- FANUC R713 – EtherNet/IP Safety.
- FANUC R784 – EtherNet/IP Adapter.

## 2. Configurazione Ethernet/IP standard
1. Il robot deve avere scaricata l'opzione Ethernet/IP Adapter.
2. Selezionare la porta #2 (la porta 2 è ottimizzata per Ethernet/IP) e configurare indirizzo IP, con maschera 255.255.255.0 nella sezione:
```text
MENU
→ SETUP
→ Host Comm
```
3. Fare un Cycle Power (riavvio controllore) per applicare le modifiche.
4. Sempre in Host Comm, verificare la connessione con il PLC inserendo l'indirizzo del PLC nella tabella Host (Host Name (LOCAL) - Internet Address) e premendo PING.



## 3. Configurazione DCS CIP Safety (DCS: Dual Check Safety)
5. Configura con ENABLE, CIP Safety Input e Output Size coerentemente con il PLC (8bytes di solito), Config Signature Date/Time con FIXED (se si usa il metodo AOP) o con ACTUAL (se si usa lo standard module):
```text
MENU
→ SYSTEM
→ DCS
→ CIP Safety
```
6. Fare un Cycle Power (riavvio controllore) per applicare le modifiche al DCS.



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


## 6. DCS Safety Signature
Per comunicazione con Rockwell Automation PLC modificare il valore in esadecimale (Hex):
```text
MENU
→ SYSTEM
→ DCS
→ Signature Number
```
Il codice esadecimale legato al Total andrà inserito nella configurazione lato PLC. 
Se si era selezionato Time FIXED, basterà inserire il codice, altrimenti con ACTUAL, bisognerà anche specificare la data e l'orario considerando il fuso orario usato dal Safety Network Configuration Tool e aggiungendone l'offset.


# Configurazione Safety Ethernet/IP lato PLC



CONFIGURAZIONE Ethernet/IP
Vendor ID: 356
Device Type: 12
Product Code: 2
Configuration Assembly: 100
Configuration Size: 0
Communication Format: Data - INT
Input Assembly: 101 (slot 1) oppure 102 (slot 2) oppure 103 (slot 3)...
Output Assembly: 151 (slot 1) oppure 152 (slot 2) oppure 153 (slot 3)...



=======================================================================
MAPPATURA tag PLC ai segnali CSI
=======================================================================
MENU>SYSTEM>DCS>Safe I/O Status>[DATA]>CSI e CSO 
scegliere quali segnali usare
CSI: usati per i segnali safety in ingresso al robot
CSO: usati per i segnali safety in uscita dal robot


=======================================================================
ASSOCIAZIONE segnali CSI alle funzioni DCS
=======================================================================
MENU>SYSTEM>DCS>Safe I/O Connect>[DATA]>Associare i segnali CSI agli SSO
SSO[1]:C_SVOFF (richiesta Servo OFF controllata) sarebbe SS1
SSO[2]:C_FENCE (funzione Fence)
SSO[3]:C_EXEMG (arresto di emergenza esterno) sarebbe SS0
SSO[4]:C_SVDISC (Servo Disconnect)
SSO[5]:C_NTED (funzione relativa al dispositivo di abilitazione)
N.B.: la funzione di arresto associata si attiva quando SSO=OFF.


Scaricare AOP destinato al corretto controllore FANUC.




====================================================================
CONFIGURAZIONE PLC ROCKWELL
====================================================================
https://techtransfer.fanucamerica.com/tech-transfer/configure-robot-eip-safety-to-plc-using-add-on-profile

https://techtransfer.fanucamerica.com/tech-transfer/configure-robot-eip-safety-to-plc-using-generic-module


Informazioni safety interne al robot:
SSI[3] Stato della catena di emergenza
SSI[6] Stato emergenza pannello/Teach Pendant
SSI[7] AUTO
SSI[8] T1
SSI[9] T2
SSI[10] MCC – alimentazione servo

Corrispondenza Staubli-FANUC
USIA CSI[1] SSO[3] Richiesta di arresto di emergenza cella
USIB CSI[2] SSO[1] Richiesta arresto di protezione in manuale
USIC CSI[3] SSO[1] Richiesta arresto di protezione in automatico
USID CSI[4] SSO[1] Richiesta arresto di protezione in entrambi i modi

USOA CSO[1] Stato arresto di emergenza
USOB CSO[2] SSI[7],SSI[8],SSI[9] Modalità manuale/automatica
USOC CSO[3] SSI[10] Stato potenza servo
