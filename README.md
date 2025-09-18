# Synthèse Embedded Security -- Cours 1 : Sécurité et Cryptographie


###  Terminologie

-   **Chiffrer (Encrypt / Encipher)** : transformer un message clair (M)
    en message chiffré (C).\
    `E(M) = C`
-   **Déchiffrer (Decrypt / Decipher)** : récupérer le message clair.\
    `D(C) = M`
-   **Clair (Plaintext)** → **Chiffré (Ciphertext)** via fonction de
    chiffrement E, puis retour via D.
-   **ISO 7498-2** recommande les termes *encipher* et *decipher* plutôt
    que *encrypt/decrypt*.

###  Objectifs de la Sécurité

1.  **Confidentialité**\
    Empêcher un attaquant de lire ou comprendre le message sans la clé.\
    *Exemple : chiffrement des communications HTTPS.*

2.  **Intégrité**\
    Garantir que les données n'ont pas été modifiées à ton insu.\
    *Exemple : utilisation de HMAC ou signatures numériques.*

3.  **Disponibilité**\
    Les données et services doivent être accessibles aux utilisateurs
    autorisés quand nécessaire.\
    *Exemple : protection contre les attaques DDoS.*

4.  **Authentification**\
    Vérifier l'identité de l'expéditeur (ou du récepteur).\
    *Exemple : certificats SSL, challenge-response.*

5.  **Non-répudiation**\
    Empêcher l'expéditeur de nier avoir envoyé un message.\
    *Exemple : signature numérique juridiquement opposable.*

###  Principes de Base

-   **Kerckhoffs** : *La sécurité doit reposer sur la clé, pas sur le
    secret de l'algorithme.*\
-   **Schneier's Law** : tout le monde peut inventer un algorithme qu'il
    ne sait pas casser → ne pas inventer son propre chiffrement.
-   **Sécurité par l'obscurité** (*security through obscurity*) est une
    **mauvaise pratique** : si l'algorithme est compromis, tout le
    système est brisé.

###  Chiffrement Symétrique

-   Même clé pour **chiffrer** et **déchiffrer** (K1 = K2).
-   **Types :**
    -   **Stream ciphers** : chiffrement flux bit/byte à bit/byte.\
        *Exemples : RC4, ChaCha20.*
    -   **Block ciphers** : chiffrement bloc par bloc avec
        permutations/substitutions.\
        *Exemples : DES, 3DES, AES.*

###  Chiffrement Asymétrique (Public-Key Cryptography)

-   Utilise une **paire de clés** : publique (chiffrement) / privée
    (déchiffrement).
-   Si on chiffre avec la clé privée, on obtient une **signature**
    vérifiable avec la clé publique.
-   **Exemples :** RSA, ElGamal, ECC (ECDSA, X25519).
-   Utilisations :
    -   Échange de clés pour un chiffrement symétrique (hybride).
    -   Signature et vérification d'authenticité.

###  Fonctions de Hachage

-   Transforme un message M en une empreinte H de longueur fixe.
-   **Propriétés :**
    -   **Résistance à la préimage** : impossible de retrouver M depuis
        H.
    -   **Résistance aux collisions** : difficile de trouver M1 ≠ M2 tel
        que H(M1)=H(M2).
-   **Exemples :** MD5 (cassé), SHA-1 (déprécié), SHA-2 (standard),
    SHA-3 (Keccak).
-   Utilisation : intégrité, signatures, stockage de mots de passe (avec
    sel).

###  Cryptanalyse (Attaques)

-   **Ciphertext-only attack** : analyse uniquement des textes chiffrés.
-   **Known-plaintext attack** : on connaît des paires clair/chiffré.
-   **Chosen-plaintext / chosen-ciphertext** : on choisit ce qui est
    chiffré/déchiffré pour en déduire la clé.
-   **Rubber-hose cryptanalysis** : extraction de la clé par coercition
    (pression humaine).
-   **Side-channel attacks** : récupération indirecte (temps,
    consommation, cache).

###  Ciphers Historiques

-   **Substitution** :
    -   Monoalphabétique (César),\
    -   Homophonic,\
    -   Polyalphabétique (Vigenère).
-   **Transposition** : permutation des lettres (ADFGVX en WWI).
-   **Rotor Machines** : Enigma → cassée par Alan Turing et l'équipe de
    Bletchley Park.
-   **One-Time Pad (OTP)** : seul système **théoriquement inviolable**
    (mais contraintes lourdes : clé aléatoire, usage unique, même
    longueur que message).

###  Chiffrement par Blocs

-   **Fonctionne par tours** :\
    `C = R3(R2(R1(P)))` avec clés de round dérivées de la clé
    principale.
-   Utilise **S-boxes** (substitutions) + permutations pour diffuser
    l'information.
-   Exemple : **AES** (128-bit block, 10 tours pour clé 128-bit, 12 pour
    192-bit, 14 pour 256-bit).

###  Modes de Fonctionnement

-   **ECB (Electronic CodeBook)** : chaque bloc chiffré indépendamment →
    *fuit les motifs* (à éviter).
-   **CBC (Cipher Block Chaining)** : ajoute un IV aléatoire et chaîne
    les blocs.
-   **CTR (Counter)** : transforme le bloc en flux (parallélisable,
    rapide).
-   **GCM (Galois/Counter Mode)** : AEAD → assure chiffrement +
    authentification (génère un tag).


# Synthèse Embedded Security -- Cours 2 : Threat Modelling

##  Objectif général

L'objectif du *threat modelling* est d'identifier les actifs à protéger,
les attaquants potentiels, les types d'attaques et les contre-mesures
afin de rendre l'attaque **trop coûteuse** pour l'attaquant par rapport
à la valeur de l'actif.

##  Cibles et erreurs classiques

-   Cible = souvent le **bootloader / code de démarrage**.
-   Erreurs fréquentes :
    -   Ne pas signer tout le code.
    -   Mauvaise vérification des entrées (→ attaques par injection).
    -   Vérifications de sécurité incomplètes ou vulnérables au *timing
        attack*.
    -   Utilisation de valeurs statiques au lieu de nombres aléatoires
        (ex: PS3).
    -   Laisser des bus de debug accessibles.

##  Types d'attaquants

-   **Criminalité organisée** : motivation financière, attaques
    scalables.
-   **Concurrence** : espionnage industriel, dégradation de l'image de
    marque.
-   **États-nations** : sabotage, espionnage.
-   **Hackers éthiques** : sensibilisation, recherche.
-   **Individus isolés** : motivation personnelle, peu de moyens.

##  Types d'attaques

1.  **Software sur Hardware**\
    Exploitent le logiciel pour attaquer le matériel ou ses mécanismes
    de sécurité.
    -   **Injection de fautes** : forcer des erreurs pour contourner les
        protections\
        (ex. **clock/voltage glitch**, attaque **CLKSCREW** sur CPU).
    -   **Attaques par canaux auxiliaires** : observation indirecte
        (temps d'exécution, consommation...)
        -   **Timing attacks** (ex. strcmp révèle nombre de caractères
            corrects).\
        -   **Rowhammer** : provoquer des inversions de bits en
            martelant des lignes DRAM.\
        -   **RAMBleed** : variante de Rowhammer qui fuit des
            informations sensibles.
    -   **Attaques micro-architecturales** : exploitent les
        optimisations CPU\
        (ex. **Spectre**, **Meltdown**) pour extraire des données en
        cache.
2.  **Attaques au niveau PCB**\
    Exploitent directement la carte électronique :
    -   Modifier les straps ou fusibles pour désactiver des sécurités.
    -   Lire directement la mémoire flash et contourner les protections
        en lecture seule.
    -   Forcer la puce en mode debug.
3.  **Attaques logiques**\
    Visent le logiciel embarqué ou la configuration :
    -   Accès via interfaces de debug (**JTAG**, **SWD**).
    -   **Fuzzing** : envoi massif de données aléatoires ou spécifiques
        pour déclencher un crash exploitable.
    -   Analyse de firmware (binwalk, décompilation).
4.  **Attaques invasives sur puce**\
    Nécessitent des moyens avancés et coûteux :
    -   **Décapsulation et rebonding** pour exposer le silicium.
    -   **Microscopie** et **reverse-engineering** des couches de métal.
    -   **FIB editing** pour rerouter des connexions.
    -   **Microprobing** pour mesurer ou injecter des signaux.
    -   **Injection optique** pour provoquer des fautes.


##  Actifs et objectifs de sécurité

-   **Code binaire** : confidentialité (IP, éviter vulnérabilités),
    intégrité (empêcher malwares/backdoors).
-   **Clés cryptographiques** : confidentialité, intégrité,
    root-of-trust.
-   **PII (données personnelles)** : nom, adresse, capteurs (ex:
    accéléromètre → identification).
-   **Données capteurs** : critiques pour des systèmes autonomes (ex:
    voitures).

Objectifs : **Confidentialité, Intégrité, Disponibilité** (moins
priorisée).

##  Contre-mesures

-   **Protéger** : chiffrement, randomisation, sécuriser le boot.
-   **Détecter** : surveillance de tension, CRC, canaries de pile.
-   **Réagir** : effacer secrets (carte bancaire), fallback manuel
    (voiture), reboot progressif (console de jeu).

   ### Attaques temporelles sur RSA

- L’attaquant mesure le temps d’exécution de l’opération de signature RSA ou de déchiffrement.

- Différences de temps (selon que certains bits de l’exposant sont utilisés) peuvent révéler la clé privée.

 Contre-mesure :

Introduire un délai aléatoire dans le processus de signature.

Utiliser des implémentations RSA constant-time pour éviter toute fuite d’information via le temps d’exécution.

##  Attack Tree

Méthodologie pour modéliser les attaques : - Identifier l'actif. -
Lister les étapes d'attaque. - Évaluer identification/exploitation. -
Étudier scalabilité et contre-mesures.

##  Scoring des attaques

-   **CVSS** : score d'impact d'une vulnérabilité connue.
-   **CWSS** : score de faiblesses.
-   **JIL** : chemins d'attaque hardware.

Utilisé pour prioriser les risques et orienter la conception ou la
réponse après incident.

##  Divulgation des vulnérabilités

-   Divulgation responsable pour forcer la correction.
-   Risques : exploitation accrue avant correctif.
-   Exemple : ASUSGate (notification obligatoire + audits).
