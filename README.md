Lab: Windows Server 2022 – Active Directory & Gestione Utenti Aziendali

Simulazione pratica della configurazione e amministrazione quotidiana di un dominio Active Directory (AD DS) su Windows Server 2022 in ambiente virtualizzato (VirtualBox), orientata alle attività operative di Help Desk IT di 1°/2° livello.

Obiettivi del Laboratorio

• Configurare un Domain Controller (DC01) con indirizzamento IP statico (192.168.100.10) su rete interna dedicata e servizio DNS integrato.
• Creare e gestire il dominio aziendale lab.local.
• Organizzare l'infrastruttura tramite Unità Organizzative (OU) e Gruppi di Sicurezza secondo le best practice aziendali.
• Eseguire operazioni quotidiane di supporto utenti: creazione account, gestione criteri password, reset password e controllo accessi alle cartelle condivise.

Attività Svolte

1. Setup di Rete & Ruolo AD DS: Configurazione scheda di rete interna (192.168.100.10/24), installazione dei ruoli Active Directory Domain Services e DNS Server, promozione a Domain Controller della foresta lab.local.
2. Struttura Organizzativa (OU): Creazione della OU ufficio_amministrazione per isolare utenti e risorse del reparto amministrativo.
3. Gestione Utenti & Help Desk: Creazione dell'utente aziendale (mario rossi), test di reimpostazione password e verifica stato blocco account.
4. Gruppi di Sicurezza & File Sharing: Creazione del gruppo GRP_Amministrazione, assegnazione dell'utente al gruppo e configurazione della cartella condivisa Dati_Amministrazione rimuovendo Everyone e abilitando permessi granulari esclusivamente al gruppo di reparto (Least Privilege).

Evidenze

• Screenshot 2026-12-17 172833.png – Struttura dominio lab.local, OU ufficio_amministrazione e procedura di reimpostazione password.
• Screenshot 2026-12-17 173305.png – Configurazione autorizzazioni di condivisione basate su gruppo di sicurezza (LAB\GRP_Amministrazione).
