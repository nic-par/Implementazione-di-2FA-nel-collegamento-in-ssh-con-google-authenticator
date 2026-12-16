# Implementazione di 2FA nel collegamento in ssh con Google Authenticator e policy di ban 

In questa repo voglio mostrare come con pochi comandi è possibile rendere il collegamento in ssh a un server linux più sicuro rispetto all'accesso tramite credenziali di sistema

1. Dopo aver attivato il servizio ssh sul server linux creiamo in cmd windows una chiave pubblica e privata e la salviamo, premendo invio, in un file predefinito chiamato id_ed25519 o in un file con nome a vostra scelta (in caso di modifica del nome file modificare anche i comandi della repo con il nome da voi assegnato e utilizzare il secondo comando), successivamente disabiliteremo l'accesso in ssh , dai file di linux, tramite credenziali di sistema e attiveremo l'accesso a 2FA con le chiavi e con google authenticator
```powershell
    ssh-keygen -t ed25519
```
```powershell
    ssh-keygen -t ed25519 -f %USERPROFILE%\.ssh\nome_a_scelta
```
2. Procediamo con il passaggio della chiave pubblica dal client al server linux tramite scp
```powershell
   scp %USERPROFILE%\.ssh\id_ed25519.pub utente@indirizzo_ip:~/
```

3. Ora dal nostro server linux procediamo con la modifica dei permessi, creazione delle directory, registrazione e messa in sicurezza della chiave pubblica(in questo caso farò le modifiche direttamente nel server ma è possibile farlo da cmd collegandosi in ssh con le credenziali di sistema al server e fare le modifiche da lì), la modifica dei permessi è fondamentale per la sicurezza e il funzionamento del servizio dato che openssh rifiuterà le chiavi se esse sono accessibili ad altri utenti del sistema
```bash
   mkdir -p ~/.ssh
   cat ~/id_ed25519.pub >> ~/.ssh/authorized_keys
   rm ~/id_ed25519.pub
   chmod 700 ~/.ssh
   chmod 600 ~/.ssh/authorized_keys
   ```

4. Successivamente procediamo con l'installazione del servizio google authenticator, avvieremo il servizio e sarà mostrato nel terminale un qr code da scansionare da telefono tramite l'app mobile (saranno forniti degli emergency scratch codes da salvare in un luogo sicuro), saranno poste delle domande di alcune impostazioni opzionali, in questa configurazione ho abilitato tutte le voci opzionali tranne la voce "Increase time skew window" per una sicurezza più efficace
```bash
   sudo apt update && sudo apt install libpam-google-authenticator -y
```
lanciare il prossimo comando senza sudo altrimenti il codice 2FA verrà associato all'utente root
```bash
   google-authenticator
```

5. Fatto ciò andremo a configurare il file pam (accesso con permessi necessario) in cui commenteremo la riga nel modulo iniziale standard unix authentication aggiungendo un # a "@include common-auth" in modo che non sarà richiesta la password dell'account dopo la verifica della chiave e aggiungeremo in fondo la riga che ci permetterà di sfruttare google authenticator
```bash
   sudo nano /etc/pam.d/sshd
```
 a fine file aggiungiamo 
```plaintext
   auth required pam_google_authenticator.so
```

6. Adesso procederemo con la modifica del demone ssh, accediamo al suo file(accesso con permessi necessario) e andremo ad abilitare PAM, disabilitare l'accesso con password, e abilitare l'accesso con chiavi e tramite servizi interattivi
```bash
   sudo nano /etc/ssh/sshd_config
```
in questo file devono essere fatte delle modifiche e se necessario aggiungere righe in modo da avere:
```plaintext
   PubkeyAuthentication yes
   PasswordAuthentication no
   KbdInteractiveAuthentication yes
   UsePAM yes
   AuthenticationMethods publickey,keyboard-interactive
```

7. Arrivati a questo punto dopo aver verificato che non ci siano errori di battitura procederemo al riavvio del servizio
```bash
   sudo sshd -t && sudo systemctl restart ssh
```

8. Fatto ciò ci basterà collegarci dal nostro client in ssh e verrà richiesta per prima la password della chiave(se scelta) e successivamente il codice prodotto da google authenticator
 ```bash
    ssh utente@indirizzo_ip
```
9. Il fail2ban è un servizio utilizzato nel nostro caso per bloccare chiunque cerca di collegarsi in ssh al nostro server sia con una chiave errata sia con codice OTP errato
      1. Installazione servizio
         ```bash
         sudo apt update && sudo apt install fail2ban -y
         ```
      2. Creiamo un file di configurazione locale per ssh
         ```bash
         sudo nano /etc/fail2ban/jail.d/sshd.local
         ```
      3. All'interno del file configuriamo la nostra policy ad esempio:
         ```plaintext
         [sshd]
         enabled = true
         backend = systemd
         mode = aggressive
         port = ssh
         maxretry = 3
         findtime = 10m
         bantime = 1h
         ```
     in questo caso ho scelto di bloccare l'ip per 1 ora dopo 3 tentativi falliti in 10 minuti   
    
     4. Abilitiamo e avviamo il servizio
        ```bash
        sudo fail2ban-client -t
        sudo systemctl enable --now fail2ban
        ```

     5. In caso dovessi essere bannato con un client potrai sbloccare l'ip tramite il comando
        ```bash
        sudo fail2ban-client set sshd unbanip INDIRIZZO_IP_WINDOWS
        ```
       
> [!WARNING]
> **N.B. – Evita di rimanere chiuso fuori dal server:** dopo aver eseguito `sudo systemctl restart ssh`, **non chiudere** la sessione SSH attuale (il riavvio del demone riguarda solo le nuove connessioni e non interrompe quella già attiva). Apri invece una **seconda finestra del terminale** su Windows per testare l'accesso con chiave + codice Google Authenticator: in caso di errori di configurazione, potrai ripristinare i file dalla prima sessione ancora aperta.
