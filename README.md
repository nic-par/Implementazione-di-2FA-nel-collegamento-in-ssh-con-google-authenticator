# Implementazione-di-2FA-nel-collegamento-in-ssh-con-google-authenticator

In questa repo voglio mostrare come con pochi comandi è possibile rendere il collegamento in ssh a un server linux più sicuro rispetto all'accesso tramite credenziali di sistema

1. dopo aver attivato il servizio ssh sul server linux creiamo in cmd windows una chiave pubblica e privata e la salviamo in un file con nome a vostra scelta, successivamente disabiliteremo l'accesso in ssh , dai file di linux, tramite credenziali di sistema e attiveremo l'accesso a 2FA con le chiavi e con google authenticator
```powershell
    ssh-keygen -t ed25519
```

2. procediamo con il passaggio della chiave pubblica dal client al server linux tramite scp
```powershell
   scp %USERPROFILE%\.ssh\id_ed25519.pub utente@indirizzo_ip:~/
```

3. ora dal nostro server linux procediamo con la modifica dei permessi, creazione delle directory, registrazione e messa in sicurezza della chiave pubblica(in questo caso farò le modifiche direttamente nel server ma è possibile farlo da cmd collegandosi in ssh con le credenziali di sistema al server e fare le modifiche da lì), la modifica dei permessi è fondamentale per la sicurezza e il funzionamento del servizio dato che openssh rifiuterà le chiavi se esse sono accessibili ad altri utenti del sistema
```bash
   mkdir -p ~/.ssh
   cat ~/id_ed25519.pub >> ~/.ssh/authorized_keys
   rm ~/id_ed25519.pub
   chmod 700 ~/.ssh
   chmod 600 ~/.ssh/authorized_keys
   ```

4. successivamente procediamo con l'installazione del servizio google authenticator, avvieremo il servizio e sarà mostrato nel terminale un qr code da scansionare da telefono tramite l'app mobile (saranno forniti degli emergency skratch da salvare in un luogo sicuro), saranno poste delle domande di alcune impostazioni opzionali (in questa configurazione ho abilitato tutte le voci opzionali tranne la voce "Increase time skew window" per una sicurezza più efficace
```bash
   sudo apt update && sudo apt install libpam-google-authenticator -y
```
```bash
   google-authenticator
```

5. fatto ciò andremo a configurare il file pam(accesso con permessi necessario) in cui commenteremo la riga nel modulo iniziale standard unix authentication aggiungendo un # a "@include common-auth" in modo che non sarà richiesta la password dell'account dopo la verifica della chiave e aggiungeremo in fondo la riga che ci permetterà di sfruttare google authenticator
```bash
   sudo nano /etc/pam.d/sshd
```
 a fine file aggiungiamo 
```plaintext
   auth required pam_google_authenticator.so
```

6. adesso procederemo con la modifica del demone ssh, accediamo al suo file(accesso con permessi necessario) e andremo ad abilitare PAM, disabilitare l'accesso con password, e abilitare l'accesso con chiavi e tramite servizi interattivi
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


7. fatto ciò ci basterà collegarci dal nostro client in ssh e verrà richiesta per prima la password della chiave(se scelta) e successivamente il codice prodotto da google authenticator
