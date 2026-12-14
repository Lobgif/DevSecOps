# Linux — labs & administration système

Tout ce que je **pratique côté OS / administration Linux** : systemd, utilisateurs & permissions,
pare-feu, stockage (partitionnement, LVM, systèmes de fichiers), NFS, Kerberos, SSH, boot, VM.
Les sujets **Docker/conteneurs, CI/CD, cloud et transversaux** restent dans [`DevSecOps.md`](DevSecOps.md).

> **Numérotation** : chaque fichier a sa propre numérotation de sections. Un renvoi vers l'autre fichier
> est préfixé (ex. `DevSecOps.md §57`). Un renvoi sans préfixe pointe une section de **ce** fichier.

> **Format d'une entrée :** date → ce que j'ai fait → **pourquoi** → les **commandes** avec chaque
> **option** expliquée → pièges rencontrés → sources dans la section Ressources.

---

## Sommaire

1. Clés SSH : emplacement, permissions, config, EC2
2. La chaîne de démarrage Linux (7 étapes) + noyau installé ≠ actif
3. systemd : piloter les services (cœur RHCSA/LFCS)
4. Utilisateurs, groupes et permissions
5. Pare-feu : ufw (Debian/Ubuntu)
6. Accéder en SSH à une VM VirtualBox (NAT) + piège WSL
7. Niveaux CPU x86-64 (v1→v4) & kernel panic en VM
8. Partitionnement, systèmes de fichiers & LVM
9. RHEL et ses rebuilds (AlmaLinux, Rocky) : compatibilité
10. Installer un OS : VM (ISO) vs clé USB bootable (bare-metal)
11. Vagrant : des VM reproductibles en code
12. Les 3 couches de l'automatisation (carte mentale)
13. autoinstall / preseed / Kickstart / cloud-init (install non interactive)
14. Liens : physique (hard) vs symbolique
15. Gestion de fichiers : apt vs /opt, et le mythe /tmp
16. Systèmes de fichiers : classiques, union (Docker), CoW, spécialisés
17. NFS : partage réseau, exports, le piège `no_subtree_check`, Swarm/K8s
18. `dd` : copie d'octets bas niveau (bench, images disque)
19. Bits, octets & caractères : encodage et compression
20. NFS + Kerberos (`sec=krb5p`) de bout en bout : AlmaLinux (KDC+serveur) ↔ Ubuntu (client)
21. Samba (SMB3 durci & chiffré) : serveur AlmaLinux ↔ client Ubuntu
22. iSCSI : stockage bloc distant (target LIO + initiator open-iscsi, CHAP)
23. udev : nommage des périphériques & règles
24. LLDAP : annuaire LDAP léger (Ubuntu + équivalents AlmaLinux)
25. SSSD : authentifier des utilisateurs Linux sur LLDAP en LDAPS (client AlmaLinux)
26. SELinux : durcissement (contextes, booléens, ports, dépannage)
27. Durcissement du noyau avec `sysctl` (réseau, noyau, fichiers)
28. NAT et port forwarding avec `nftables`
29. Mettre un service en production : tout doit revenir au reboot (checklist)

---

## 1. Clés SSH : emplacement, permissions, config, EC2

**Date :** 2026-10-23

### 1.1 Le piège de l'emplacement

`ssh-keygen` sauve la clé **là où tu réponds au prompt**. Si tu tapes un nom seul
(`id_ed25519_gitlab`) au lieu d'un chemin complet, la clé atterrit dans le **dossier
courant**, pas dans `~/.ssh/`.

```bash
# ✅ chemin complet → va dans ~/.ssh/
ssh-keygen -t ed25519 -C "mail@ex.com" -f ~/.ssh/id_ed25519_github
```

### 1.2 Permissions (et pourquoi)

| Cible | Droits | Pourquoi |
|---|---|---|
| Dossier `~/.ssh/` | `700` (`rwx------`) | Un dossier a besoin de `x` pour qu'on « entre » dedans ; personne d'autre |
| Clé **privée** | `600` (`rw-------`) | Secret absolu ; SSH **refuse** une clé privée trop ouverte |
| Clé **publique** | `644` (`rw-r--r--`) | Faite pour être partagée, aucun risque |

Lecture : chaque chiffre = `r(4)+w(2)+x(1)`, pour **propriétaire · groupe · autres**.

### 1.3 Config multi-hôtes (`~/.ssh/config`)

```
Host gitlab.com
    User git
    IdentityFile ~/.ssh/id_ed25519_gitlab
    IdentitiesOnly yes

Host github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_github
    IdentitiesOnly yes
```

`IdentitiesOnly yes` force SSH à n'essayer **que** la clé indiquée pour cet hôte (évite
le « Too many authentication failures » quand tu as plusieurs clés). ⚠️ Ne jamais éditer
ce fichier avec `sudo` : il appartiendrait à root et SSH l'ignorerait.

### 1.4 Se connecter à une VM EC2 (AWS)

| Point | Détail |
|---|---|
| Clé | AWS fournit un `.pem` (clé privée) ; `chmod 400` obligatoire |
| Utilisateur | `ubuntu` (Ubuntu), `ec2-user` (Amazon Linux), `admin`/`debian` (Debian) |
| IP publique | Visible dans la console EC2 (**Public IPv4**) ; **change à chaque stop/start** |
| IP fixe | Attacher une **Elastic IP** (gratuite tant qu'attachée à une instance active) |
| Échec `Permission denied (publickey)` | Clé non fournie (`-i`), mauvaise clé, ou mauvais utilisateur |
| Échec `timed out` | Security Group : port 22 fermé, ou instance stoppée |

```bash
ssh -i ~/.ssh/ma-cle.pem ubuntu@13.37.224.250
```

### 1.5 Copier une clé de Windows vers WSL

```bash
cp /mnt/c/Users/lahig/.ssh/<cle> ~/.ssh/ && chmod 600 ~/.ssh/<cle>
```
Voir [[docs-two-journals]] et la section 19 : WSL et Git Bash ont des `~/.ssh/` séparés.
`gh` n'est pas installé dans WSL (il l'est côté Windows) → on peut appeler `gh.exe`
depuis WSL, ou installer `gh` via le dépôt officiel.

### 1.6 Durcir le serveur sshd : `sshd_config.d` (ordre lexical, **1ʳᵉ valeur gagne**) et `sshd -T`

Durcissement minimal attendu (ex. RHCSA/CIS) :
```
PermitRootLogin no
PasswordAuthentication no
```

⚠️ **Piège vécu (capstone AlmaLinux).** Sur un serveur récent, `/etc/ssh/sshd_config` se termine par `Include /etc/ssh/sshd_config.d/*.conf`. Les fichiers y sont lus par **ordre lexical** (`00-…` avant `99-…`) et, pour la plupart des directives, **sshd garde la PREMIÈRE valeur lue** (les suivantes sont ignorées). Donc écrire un `99-hardening.conf` avec `PermitRootLogin no` **ne s'applique pas** si un `00-…conf` lu avant contient déjà `PermitRootLogin yes`.

| À faire | Pourquoi |
|---|---|
| `sudo sshd -T \| grep -Ei 'permitrootlogin\|passwordauthentication'` | **seule source de vérité** : config **effective**, pas le fichier qu'on vient d'écrire |
| `grep -r 'PermitRootLogin\|PasswordAuthentication' /etc/ssh/` | repérer **qui** fixe la valeur en premier (le fichier au numéro le plus bas) |
| corriger **dans le fichier prioritaire** (le `00-…`) ou renommer le sien pour qu'il **passe avant** | la 1ʳᵉ valeur gagne |
| `sudo systemctl restart sshd` puis re-`sshd -T` | valider après coup |

> 🔁 **Contraste à mémoriser** : `sshd_config.d` = **PREMIÈRE valeur gagne** ; `sysctl.d` = **DERNIER fichier gagne** (§27.2). Deux logiques **opposées** — ne pas les confondre.
> Vérifier aussi l'écoute réseau d'un service : un `python3 -m http.server` **sans port écoute sur 8000** (défaut), pas 8080 → toujours contrôler avec `ss -tlnp`. Pour un port non standard sous SELinux enforcing : `semanage port -m -t http_port_t -p tcp 8080` (§26), sinon le `bind` échoue avec une erreur de « permissions » trompeuse.

---

## 2. La chaîne de démarrage Linux (7 étapes) + noyau installé ≠ actif

**Date :** 2026-11-08

### 2.1 Les 7 étapes

1. **Firmware (BIOS / UEFI)** : initialise le matériel, puis lance le chargeur. Avec **Secure Boot**
   (UEFI), il **vérifie la signature** du chargeur/noyau avant de l'exécuter (chaîne de confiance au
   boot — l'esprit de cosign, appliqué au démarrage).
2. **Chargeur (GRUB2 / systemd-boot)** : menu + choix du noyau ; charge en RAM **vmlinuz** (noyau
   compressé) **+ initramfs**.
3. **Décompression + init du noyau** : vmlinuz se décompresse, détecte le matériel, prend le CPU. Ne
   monte **pas encore** le vrai `/`.
4. **initramfs** : mini-FS en RAM avec les **pilotes** (RAID, LVM, chiffrement) pour **atteindre et
   préparer** la vraie racine. Sans lui, le noyau ne saurait pas lire un disque LVM/chiffré.
5. **switch-root** : la vraie `/` accessible → le noyau quitte l'initramfs et **bascule** sur le FS
   réel (cousin de `pivot_root`, sec. 43).
6. **PID 1 = systemd** : premier process sur la vraie racine ; il gère tout le reste.
7. **Services + cible par défaut** : systemd lit ses unités (`.service`/`.target`/`.socket`) et
   démarre selon les dépendances. Cible par défaut : `multi-user.target` (serveur) vs
   `graphical.target` (bureau).

### 2.2 Noyau installé ≠ noyau qui tourne (cas vécu EC2)

Trois sources, trois réponses possibles :
```bash
ls /boot/vmlinuz*                          # noyaux INSTALLÉS sur le disque
readlink /boot/vmlinuz                      # le LIEN symbolique (souvent le + récent)
uname -r                                    # le noyau qui TOURNE réellement
grep -o 'BOOT_IMAGE=[^ ]*' /proc/cmdline    # le noyau que GRUB a BOOTÉ (autorité)
```
Cas vécu : lien → `1016`, `uname -r` → `1014` → noyau installé mais **pas actif**.

**Piège :** `/boot/vmlinuz` (le lien) **ne décide pas** du boot — **l'autorité, c'est la config
GRUB** (`/boot/grub/grub.cfg`). Même après reboot, GRUB peut rester par défaut sur l'ancien. Fix :
```bash
sudo update-grub   # régénère grub.cfg, met le + récent par défaut
sudo reboot
uname -r            # doit maintenant montrer le nouveau
```

### 2.3 L'insight conformité

> Une **maj de sécurité du noyau n'a aucun effet tant que la machine n'a pas redémarré**.

Les outils de conformité distinguent **« corrigé »** (paquet installé) de **« redémarré »** (noyau
actif). Réflexe : après une maj noyau, **reboot + vérifier `uname -r`**.

---

## 3. systemd : piloter les services (cœur RHCSA/LFCS)

**systemd = le PID 1 d'une vraie machine** : le premier programme lancé après le noyau, qui
démarre, surveille et ordonne tous les services. Même rôle que le PID 1 d'un conteneur, mais en
beaucoup plus complet (dépendances, surveillance, logs centralisés).

### 3.1 Vocabulaire

- **unit** : objet piloté par systemd. Type le plus courant = **`.service`** (un programme à faire tourner).
- Exemples : `ssh.service`, `nginx.service`, `docker.service`.

### 3.2 Les commandes `systemctl`

```bash
systemctl status ssh          # état du service
sudo systemctl start ssh      # démarrer maintenant
sudo systemctl stop ssh       # arrêter
sudo systemctl restart ssh    # redémarrer
sudo systemctl enable ssh     # démarrer AU BOOT
sudo systemctl disable ssh    # ne plus démarrer au boot
sudo systemctl enable --now nginx   # enable + start en une fois
```

**Distinction testée en certif :** `start` = **maintenant** (perdu au reboot) ≠ `enable` = **à chaque démarrage**. Un service peut être *enabled mais pas started*, ou l'inverse.

États lus dans `status` : `active (running)` ✅ · `inactive (dead)` · `failed` ❌ · `enabled`/`disabled`.

### 3.3 Logs : `journalctl`

```bash
journalctl -u ssh        # logs d'un service
journalctl -u ssh -f     # suivre en direct (≈ docker logs -f)
journalctl -b            # logs depuis le dernier démarrage
journalctl -p err        # erreurs seulement
```

### 3.4 Diagnostic rapide

```bash
systemctl list-units --type=service --state=running   # ce qui tourne
systemctl --failed                                    # services plantés
journalctl -b -p err                                  # erreurs au boot
```

### 3.5 Targets (ex-runlevels) : mode de démarrage

Un **target** = un **mode de démarrage** (regroupement d'units à atteindre). Remplace les anciens
*runlevels*. Les deux principaux :

| Target | Démarre… |
|---|---|
| `graphical.target` | **avec le bureau** (GUI) |
| `multi-user.target` | **en mode texte**, sans interface (= un vrai serveur) ⭐ |

```bash
systemctl get-default                       # target par défaut au boot
sudo systemctl set-default multi-user.target  # passer en mode texte (puis reboot)
sudo systemctl set-default graphical.target   # revenir au bureau
systemctl list-units --type=target          # targets actifs
sudo systemctl isolate multi-user.target    # basculer MAINTENANT sans reboot
```

**Cas vécu :** l'install unattended de VirtualBox installe GNOME par défaut. Pour obtenir un serveur
sans interface, **pas besoin de réinstaller** : `set-default multi-user.target` + reboot. Le bureau
reste installé mais ne se lance plus (réversible). Un serveur DevOps est **toujours** en
`multi-user.target`.

---

## 4. Utilisateurs, groupes et permissions

### 4.1 Lire son identité : `id`

```
uid=1000(user) gid=1000(user) groups=...,27(sudo),4(adm),989(docker),...
```

- **uid** : identifiant utilisateur. Convention : **< 1000 = comptes système**, **≥ 1000 = humains** (1000 = 1er humain créé).
- **gid** : groupe principal.
- **groups** : groupes secondaires = **les permissions**.

### 4.2 Groupes qui donnent des pouvoirs

| Groupe | Autorise |
|---|---|
| `sudo` | exécuter des commandes en root via `sudo` |
| `adm` | lire les logs (`/var/log`) sans être root |
| `docker` | piloter Docker sans sudo — **⚠️ équivalent root** |
| `kvm` / `libvirt` | lancer des VM |

> **⚠️ Insight sécurité :** appartenir au groupe **`docker`** équivaut à un **accès root**. Exemple : `docker run -v /:/host -it alpine chroot /host` monte tout le disque hôte → root de la machine, **sans sudo**. À n'accorder qu'en connaissance de cause. Même logique que les capabilities vues côté conteneurs.

### 4.3 Gérer les utilisateurs

```bash
sudo useradd -m alice          # créer (-m = créer son /home)
sudo passwd alice              # définir son mot de passe
sudo usermod -aG sudo alice    # AJOUTER au groupe sudo
groups alice                   # voir ses groupes
```

**Piège testé en certif :** `usermod -aG` = **a**ppend (ajoute sans écraser). `usermod -G` **sans `-a`** **écrase** tous les groupes existants. Toujours **`-aG`**.

### 4.4 Le groupe privé homonyme (User Private Group)

Dans `id paul`, le **groupe principal** s'appelle `paul`, pas `users` :
```
uid=1001(paul) gid=1001(paul) groupes=1001(paul)
```
C'est le comportement par défaut de **Debian, Ubuntu et RHEL** modernes : `useradd` crée pour chaque compte un **groupe qui porte le même nom** (homonyme) et dont le compte est le **seul membre** (privé). Souvent **même numéro** que l'uid (ici 1001/1001), par convention.

**Pourquoi ça existe — le cloisonnement par défaut.** L'ancien modèle UNIX mettait tout le monde dans un seul `users` :
```
paul  → gid users        marie → gid users
```
Si Paul crée un fichier avec des droits de groupe larges (`rw-rw----`), **Marie peut le lire/écrire** car elle est aussi dans `users` → fuite. Avec un groupe privé, « le groupe » d'un fichier de Paul = `paul`, et **personne d'autre n'est dedans** → aucune fuite, même avec des droits de groupe généreux.

**Lien avec `umask 002`.** Le `umask` décide des droits retirés par défaut :
- `umask 022` (ancien) → `rw-r--r--`, le groupe ne peut pas écrire ;
- `umask 002` (défaut sur ces distros) → `rw-rw-r--`, le groupe **peut** écrire.

`umask 002` serait **dangereux** avec un `users` partagé (tout le monde pourrait écrire les fichiers des autres). Avec le groupe privé homonyme, « le groupe » = toi seul → **sans danger**, tout en restant pratique pour un **dossier d'équipe** (on change juste le groupe du dossier + `chmod g+s`).

**Piloter le comportement :**

| Où | Directive / option | Effet |
|---|---|---|
| `/etc/login.defs` | `USERGROUPS_ENAB yes` | active le groupe homonyme par défaut (réglage global) |
| `useradd -U` / `--user-group` | — | **crée** le groupe homonyme (défaut) |
| `useradd -N` / `--no-user-group` | — | **ne le crée pas** → le compte reçoit le groupe de `GROUP` dans `/etc/default/useradd` (souvent `users`, gid 100) |

**Test rapide (à nettoyer après) :**
```bash
sudo useradd test1 && id test1       # gid=...(test1)  → groupe homonyme
sudo useradd -N test2 && id test2    # gid=100(users)  → pas de groupe homonyme
sudo userdel -r test1 test2
```

### 4.5 root verrouillé (bonne pratique Debian/Ubuntu)

Plutôt qu'un root avec mot de passe (1ʳᵉ cible des attaques SSH par force brute), on **verrouille root** et on passe par `sudo` (traçable). Vérifier / verrouiller :

```bash
sudo passwd -S root    # root L = Locked (bien) · root P = Password (actif)
sudo passwd -l root    # -l = lock
```

### 4.6 Inspecter un processus (3 vues complémentaires)

```bash
pgrep -l sshd          # chercher un processus par nom (vide = aucun ; echo $? → 1)
ps aux | grep sshd     # vue détaillée (user, CPU, mémoire)
systemctl status ssh   # l'état du SERVICE (vue systemd)
```

systemctl = le **service** ; pgrep/ps = le **processus** réel. Philosophie Unix : **pas de sortie = rien trouvé / succès silencieux** (confirmer avec `$?`).

> Note : **WSL ne lance pas systemd** par défaut → les services (ssh, cron) n'y tournent pas automatiquement. La pratique systemd se fait sur une **vraie VM** (Debian/Ubuntu).

### 4.7 Durcir les montages : `nodev`, `nosuid`, `noexec`

Options de montage (génériques, tous FS ; dans `/etc/fstab`) qui **retirent des capacités dangereuses** à toute zone **inscriptible par les utilisateurs** (`/tmp`, `/var/tmp`, `/dev/shm`, partages NFS/Samba, médias amovibles). Principe du **moindre privilège** appliqué au stockage.

| Option | Ce qu'elle fait | Risque bloqué |
|---|---|---|
| `nosuid` | ignore les bits **SUID/SGID** | escalade via un binaire SUID-root déposé par l'attaquant (il tournerait en root) |
| `nodev` | interdit les **fichiers de périphérique** | accès au **disque brut** (contourne les permissions) via un device node forgé ; seul `/dev` doit en avoir |
| `noexec` | interdit d'**exécuter** depuis le volume | lancer un malware déposé dans `/tmp`/uploads |

Exemple combiné pour `/tmp` :
```
UUID=...  /tmp  btrfs  defaults,nodev,nosuid,noexec  0 0
```
> **Piège `noexec`** : il bloque l'exécution **directe** (`./script`), **pas** l'appel via interpréteur (`bash script.sh`, `python x.py` — l'interpréteur lit le fichier comme une *donnée*). C'est une **couche** de défense, pas une barrière absolue.
> **Piège prod** : `noexec` sur `/tmp` peut casser certains installeurs/runtimes (`dnf`/`apt`, Java, snap) qui exécutent des scripts depuis `/tmp` → **tester** avant de figer.

Ces options **s'ajoutent** aux permissions Unix (elles ne les remplacent pas) = défense en profondeur. Recommandation **CIS** standard pour `/tmp`, `/var/tmp`, `/dev/shm` et les montages réseau.

> **→ Renvoi projet capstone DevSecOps** : ces montages durcis sont appliqués **automatiquement** par un playbook **Ansible** (phase « durcissement CIS ») de la plateforme portfolio — à présenter comme *« hardening systèmes conforme CIS, en IaC »*. (Projet capstone, doc à venir.)

### 4.8 ACL (`setfacl` / `getfacl`) : permissions fines au-delà de `chmod`

`chmod` ne gère que **3 entités** (propriétaire / groupe / autres). Dès qu'on veut donner un droit à **un utilisateur ou un groupe précis en plus**, sans toucher aux autres, on utilise les **ACL** (*Access Control Lists*). Elles **s'ajoutent** aux permissions Unix classiques.

**Syntaxe d'une règle : `type:nom:droits`** (pas de mode octal à 3 chiffres comme `755`, mais des lettres) :

| Bloc | Valeurs | Signification |
|---|---|---|
| **type** | `u`/`user`, `g`/`group`, `m`/`mask`, `o`/`other`, préfixe `d:` (default) | cible un utilisateur, un groupe, le masque, les autres, ou une règle **héritée** par les futurs fichiers d'un dossier |
| **nom** | `bob`, `equipe`, `5001`… ou **vide** | l'utilisateur/groupe ciblé ; vide = le propriétaire (`u::`) ou le groupe propriétaire (`g::`) |
| **droits** | `r` `w` `x` `X` `-` (ou 1 chiffre octal : `7`=rwx, `5`=r-x, `0`=---) | `X` = exécution **seulement sur les dossiers** (entrer dedans) sans rendre les fichiers texte exécutables |

**Options de `setfacl` :**

| Option | Action |
|---|---|
| `-m` | **modifier/ajouter** une règle |
| `-x` | **supprimer** une règle précise (sans les droits à la fin : `-x u:bob`) |
| `-b` | **tout** supprimer (retire toutes les ACL **et** le `+` dans `ls -l`) |
| `-R` | récursif (dossier + contenu) |
| `-d` | règle **par défaut** (héritée ; dossiers uniquement) |
| `-k` | supprimer les ACL **par défaut** d'un dossier |

**Exemples :**
```bash
getfacl /srv/rapport.txt                              # LIRE les ACL
sudo setfacl -m u:bob:rw /srv/rapport.txt             # bob : lecture+écriture
sudo setfacl -m u:bob:rw,g:equipe:r-x,o:--- /srv/rapport.txt   # plusieurs règles (virgules)
sudo setfacl -R -m u:bob:rwX /srv/projet             # dossier + contenu existant
sudo setfacl -R -d -m u:bob:rwX /srv/projet          # + héritage pour les FUTURS fichiers
sudo setfacl -x u:bob /srv/rapport.txt               # retirer la règle de bob
sudo setfacl -b /srv/rapport.txt                     # tout effacer
getfacl /srv/rapport.txt | sudo setfacl --set-file=- /srv/autre.txt   # cloner les ACL
```

**3 points à retenir :**
1. **Le `+` dans `ls -l`** (`-rw-r--r--+`) signale qu'au moins une ACL étendue est active.
2. **Le `mask::`** est le **plafond** des droits effectifs pour tous les utilisateurs/groupes **nommés** (et le groupe propriétaire). Si `user:bob:rwx` mais `mask::r--`, bob n'a **que `r--`**. ⚠️ **Piège RHCSA** : un `chmod` sur un fichier avec ACL **modifie le `mask`**, donc peut **réduire silencieusement** les droits ACL. Vérifier avec `getfacl` après un `chmod`.
3. **`chown alice:alice` échoue** si `alice` a `equipe` comme **groupe principal** (gid 5000) → il n'existe pas de groupe `alice`. D'où `chown alice:equipe` qui marche. (Lié au groupe privé homonyme, §4.4 : ici alice **n'a pas** de groupe homonyme car créée avec `equipe` en principal.)

---

## 5. Pare-feu : ufw (Debian/Ubuntu)

Un **pare-feu** filtre le trafic réseau entrant : « **tout bloqué par défaut, on ouvre au cas par cas** »
(*default deny* / *least privilege*). Même rôle que les **Security Groups AWS**, mais à l'intérieur de
la machine.

**`ufw`** (*Uncomplicated Firewall*) = surcouche simple au-dessus de `iptables`/`nftables`. Famille
**Debian/Ubuntu**. Équivalent Red Hat/Rocky/Alma = **`firewalld`** (`firewall-cmd`).

### 5.1 Activer

```bash
sudo ufw allow OpenSSH    # ouvre le port 22 (profil prédéfini = 22/tcp)
sudo ufw enable           # active le pare-feu (maintenant + à chaque boot)
```

### 5.2 ⚠️ L'ORDRE EST VITAL

**Toujours `allow OpenSSH` AVANT `enable`.** Sur une machine **distante** (EC2, serveur loué), on est
connecté **par SSH** : activer le pare-feu avant d'autoriser SSH **coupe sa propre connexion** →
**verrouillage hors du serveur, sans retour**. L'erreur qui enferme le plus d'admins dehors.

### 5.3 Usage courant

```bash
sudo ufw status verbose        # voir les règles actives
sudo ufw allow 80/tcp          # HTTP
sudo ufw allow 443/tcp         # HTTPS
sudo ufw delete allow 80/tcp   # retirer une règle
```

Moins de ports ouverts = moins de **surface d'attaque**. Même philosophie *default deny* que root
verrouillé, `main`/`universe`, et la vérif de signature cosign : **n'accorder que le strict nécessaire**.

### 5.4 Lire `ufw status verbose` (pratique)

```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp (OpenSSH)           ALLOW IN    Anywhere
22/tcp (OpenSSH (v6))      ALLOW IN    Anywhere (v6)
```

| Ligne | Sens |
|---|---|
| `Status: active` | pare-feu en marche |
| `Logging: on (low)` | connexions **bloquées journalisées** (qui tente d'entrer) |
| `Default: deny (incoming)` | 🔑 **tout bloqué en entrée** par défaut ; seules les règles listées ouvrent |
| `allow (outgoing)` | la machine sort librement (apt, web) |
| `New profiles: skip` | un paquet installé **n'ouvre pas** de port tout seul |
| `22/tcp (OpenSSH)` ×2 | seule exception : SSH, en **IPv4 et IPv6** |

`ufw enable` active **et** persiste au boot en une fois (pas le piège start/enable de systemd).
`Rules updated` + `Rules updated (v6)` = règle posée pour IPv4 puis IPv6.

### 5.5 Install par défaut : Debian vs Ubuntu

**Aucun** des deux n'a de pare-feu **actif** par défaut → SSH marche sans toucher ufw. ufw est une
**étape de durcissement** à appliquer **aux deux**. Seule différence : **Ubuntu livre `ufw` préinstallé**
(inactif) ; sur **Debian minimal** il faut d'abord `sudo apt install ufw`. Côté Red Hat (Rocky/RHEL),
l'équivalent `firewalld` est souvent **actif par défaut**.

### 5.6 La pile Netfilter : `nftables` sous `ufw`/`firewalld`, et quand écrire `nft` directement

**La couche réelle, c'est le noyau.** Le filtrage se fait dans **Netfilter** (noyau Linux) ; `nftables` (`nft`) est le **langage/moteur** qui le programme (il a remplacé `iptables`). `ufw` et `firewalld` ne filtrent rien eux-mêmes : ce sont des **frontends** qui traduisent tes commandes en règles `nftables`.
```
toi → ufw / firewalld  (frontend)  →  nftables (nft)  →  Netfilter (noyau) = le filtrage réel
```

**La règle générale : garder le frontend par défaut de la distro** (`ufw` sur Debian/Ubuntu, `firewalld` sur RHEL). Écrire du `nft` **directement** se justifie dans quelques cas :
- **serveur minimaliste / conteneur** où l'on ne veut **aucun démon** supplémentaire ;
- **ruleset versionné en Git** et déployé par **Ansible** ou un script (*infrastructure as code*) ;
- **règles avancées** que les frontends exposent mal : `maps`, priorités de **hooks**, filtrage par **intervalle** ;
- **appliance / passerelle** où tu maîtrises **tout** le trafic.

> ⚠️ **Ne jamais mélanger `nft` direct ET un frontend sur la même machine.** `ufw` et `firewalld` écrivent **leurs propres** tables et chaînes dans Netfilter. Si tu ajoutes des règles `nft` à la main **en plus** d'un frontend actif, les deux se **contredisent silencieusement** (ordre des chaînes, priorités) → comportement imprévisible et très dur à déboguer. **Choisir l'un ou l'autre**, pas les deux.

Commandes utiles pour inspecter la couche réelle (quel que soit le frontend) :
```bash
sudo nft list ruleset        # voir TOUTES les règles réellement chargées dans Netfilter
sudo nft list tables         # les tables présentes (inet filter, ip filter, les tables ufw/firewalld…)
```
> Pratique : même en utilisant `ufw`, `nft list ruleset` montre ce que ufw a **réellement** généré — utile pour comprendre ou déboguer une règle.

---

## 6. Accéder en SSH à une VM VirtualBox (NAT) + piège WSL

### 6.1 Le problème : NAT = VM injoignable depuis l'hôte

En mode réseau **NAT**, la VM reçoit une IP privée (ex. `10.0.2.15`) dans un réseau interne à
VirtualBox. Trafic **VM → Internet** : OK. Trafic **hôte → VM** : **bloqué** → `ssh 10.0.2.15` donne
`No route to host`.

> Parallèle AWS : équivaut à une instance EC2 **sans IP publique** — elle sort, mais n'est pas joignable de l'extérieur.

### 6.2 La solution : redirection de port (port forwarding)

Configuration → Réseau → Interface 1 (NAT) → Avancé → **Redirection de ports** :

| Champ | Valeur | Obligatoire |
|---|---|---|
| Protocole | TCP | oui |
| IP hôte | `127.0.0.1` (toi seul y accèdes ; vide = tout le réseau) | non |
| Port hôte | `2222` | oui |
| IP invité | *(vide → VirtualBox trouve l'IP de la VM seul, robuste si elle change)* | non |
| Port invité | `22` | oui |

Connexion : `ssh -p 2222 debian@127.0.0.1`. VirtualBox relaie `127.0.0.1:2222` (sur l'hôte) vers
`VM:22`. On ne vise jamais `10.0.2.15` directement (injoignable).

### 6.3 ⚠️ Piège WSL : son 127.0.0.1 ≠ celui de Windows

WSL2 a son **propre réseau isolé**. Depuis WSL, `127.0.0.1` = le loopback **de WSL**, pas celui de
Windows où VirtualBox écoute → `Connection refused`. **Lancer le SSH depuis PowerShell (Windows)**,
pas depuis WSL. (Contournement WSL : viser la passerelle `ip route | grep default | awk '{print $3}'`
au lieu de `127.0.0.1`, mais PowerShell est plus simple.)

### 6.4 Lire les messages d'erreur (diagnostic)

| Message | Sens |
|---|---|
| `No route to host` | pas de chemin réseau (NAT sans redirection) |
| `Connection refused` | chemin OK mais **rien n'écoute** sur le port (sshd arrêté, ou mauvais loopback WSL) |
| `Permission denied` | on a **atteint** sshd, mais **auth** échouée (mot de passe/clé) |

Côté VM, garder SSH actif au reboot : `sudo systemctl enable --now ssh` (piège start vs enable, §3.2).
Mot de passe sans caractère spécial (`@`, `/`…) pour éviter les décalages de clavier VM ↔ hôte.

---

## 7. Niveaux CPU x86-64 (v1→v4) & kernel panic en VM

### 7.1 Les niveaux de microarchitecture

Les CPU 64 bits ont des **paliers** de jeux d'instructions. Un OS peut exiger un palier minimum.

| Niveau | Époque | Instructions clés | Exige |
|---|---|---|---|
| v1 | 2003 | base 64 bits | — |
| v2 | ~2009 | SSE4.2 | Debian/Ubuntu, **Rocky/RHEL 9** |
| **v3** | ~2015 | **AVX2** | **Rocky/RHEL 10** ⭐ |
| v4 | ~2017 | AVX-512 | — |

### 7.2 Le piège VirtualBox

VirtualBox **n'a pas de CPU** : il relaie celui de l'hôte. Mais par défaut il présente un CPU
**générique bridé (~v2)**, même si l'hôte est plus récent — **pour la portabilité** (la VM doit pouvoir
tourner sur une machine plus ancienne). Conséquence : **Rocky/RHEL 10** (qui exige v3) plante avec
`Fatal glibc error: CPU does not support x86-64-v3`, alors que Debian/Ubuntu/Rocky 9 (v2) passent sans rien faire.

### 7.3 Correctif : exposer le vrai CPU

VM **éteinte**, dans PowerShell :

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" modifyvm "<nom_vm>" --cpu-profile host
```

`--cpu-profile host` lève le bridage → la VM voit l'AVX2/v3 réel. Contrepartie : la VM devient liée à un
CPU moderne (sans importance pour un lab local). Pour Rocky 10 en VM : penser aussi **4 Go de RAM** (l'installateur
Anaconda plante en OOM avec 2 Go) et **chipset ICH9 + EFI**.

Syntaxe officielle (VM **arrêtée** uniquement) : `VBoxManage modifyvm <vmname> [--cpu-profile=host | ...]`.
Vérifier / lister :

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" showvminfo "<nom_vm>" | Select-String "CPU"
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list cpu-profiles
```

Source : manuel VirtualBox, section *VBoxManage modifyvm* —
https://www.virtualbox.org/manual/topics/vboxmanage.html#vboxmanage-modifyvm

### 7.4 Kernel panic = PID 1 est mort

`Kernel panic - not syncing: Attempted to kill init!` = l'équivalent du BSOD Windows : le noyau s'arrête
car **PID 1 (init/systemd) est mort**. Rappel : **PID 1 ne doit jamais mourir** (même criticité que le
PID 1 d'un conteneur). Causes typiques en VM : RAM insuffisante, exigence CPU non satisfaite.

---

## 8. Partitionnement, systèmes de fichiers & LVM

### 8.1 Les 4 décisions d'une install serveur

1. **Distribution** (Debian/Ubuntu vs Red Hat/Rocky/Alma)
2. **Support d'installation** : ISO branchée en VM, ou **clé USB amorçable** (Rufus/Etcher/`dd`) pour une machine physique
3. **Découpage du disque** (partitions classiques vs **LVM**)
4. **Reproduire l'install** : preseed (Debian), autoinstall (Ubuntu), **Kickstart** (Red Hat), **cloud-init** (cloud/EC2) — le cœur DevOps, pont vers Ansible/Terraform

> En VM, l'ISO se branche directement (lecteur optique virtuel) → pas de clé USB. La clé USB amorçable
> sert à démarrer une **machine physique** vide. Côté cloud, jamais nécessaire (image + cloud-init).

### 8.2 Les partitions de base (install EFI)

| Partition | Rôle |
|---|---|
| **ESP** | démarrage UEFI (contient GRUB), montée sur `/boot/efi` — n'existe qu'en mode EFI |
| **ext4** (`/`) | système de fichiers Linux (OS + données). Debian/Ubuntu = ext4 ; Red Hat = souvent **XFS** |
| **swap** | rallonge de RAM sur disque (quand la RAM est pleine) |

### 8.3 LVM (Logical Volume Manager)

Couche d'abstraction qui rend le stockage **élastique**. Trois étages :

```
Disques physiques ──> PV (Physical Volume) ──> VG (Volume Group, le "pool") ──> LV (Logical Volume)
                                                                                   └─> formaté ext4/xfs, monté sur /, /var...
```

| Terme | C'est quoi |
|---|---|
| **PV** | un disque/partition donné à LVM |
| **VG** | tous les PV réunis en un réservoir |
| **LV** | "partition" élastique taillée dans le VG |

**Superpouvoir : redimensionner à chaud** (sans reboot, sans repartitionner) :

```bash
lvextend -L +5G /dev/vg0/var    # agrandir le volume
resize2fs /dev/vg0/var          # étendre le système de fichiers (ext4 ; xfs_growfs pour XFS)
```

Aussi : **ajouter un disque** au VG pour agrandir le pool, **snapshots** pour sauvegarder avant une
opération risquée. Partitionnement classique = tailles **figées** → `/var` plein = repartitionner (risqué).
LVM = quasi universel en prod, **testé en RHCSA/LFCS**. À l'install : option « Assisté - tout le disque avec LVM ».

---

## 9. RHEL et ses rebuilds (AlmaLinux, Rocky) : compatibilité

### 9.1 Le modèle

**RHEL** (Red Hat Enterprise Linux) = distribution **payante** de référence en entreprise (support +
stabilité 10 ans). Mais Linux est **open source** → Red Hat publie son code. Des **rebuilds** gratuits le
**recompilent** : **AlmaLinux** et **Rocky Linux** = « RHEL, mais gratuit et communautaire ».

### 9.2 Pourquoi la compatibilité est TOUT l'intérêt

Les entreprises font tourner des logiciels **certifiés RHEL** (Oracle, SAP, bancaire). Un clone n'a de
valeur que s'il garantit que ces logiciels tournent **à l'identique**. D'où deux niveaux de promesse :

| Promesse | Signifie |
|---|---|
| **Binairement compatible** | un programme compilé pour RHEL s'exécute **tel quel** (même ABI), sans recompilation |
| **Bug pour bug** | reproduit RHEL **à l'identique, bugs compris** (fidélité maximale) |

### 9.3 Le tournant 2023 et les deux stratégies

En **2023, Red Hat a restreint l'accès au code source** (réservé aux clients) pour freiner les clones.
Réactions divergentes :

| Rebuild | Stratégie | Terme |
|---|---|---|
| **Rocky Linux** | rester une **copie carbone** de RHEL | **bug pour bug** |
| **AlmaLinux** | compatibilité **applicative**, s'autorise à corriger des bugs avant RHEL | **binairement compatible** |

Le vocabulaire reflète donc un **choix stratégique**, pas un détail technique.

### 9.4 Pourquoi ça compte en DevSecOps

- Proposer du **RHEL gratuit** (Alma/Rocky) quand le support officiel n'est pas requis.
- Comprendre les **images de base** de conteneurs (`rockylinux:9`, `almalinux:10`…).
- La compatibilité = **réduction de risque** : les applis certifiées RHEL tournent sans surprise.
- Les deux ISO existent aussi en variante **`x86_64_v2`** (CPU plus anciens) tout en restant la v10 — voir §7.

---

## 10. Installer un OS : VM (ISO) vs clé USB bootable (bare-metal)

### 10.1 Les 4 étapes d'une install bare-metal

1. **ISO** téléchargée + **vérifiée** (SHA-512 + GPG, cf. DevSecOps.md §48)
2. **Écrire l'ISO sur une clé USB** (la rendre bootable)
3. **Booter la machine cible** sur la clé (menu de boot du firmware)
4. **Installer** (identique à une VM : clavier, partitionnement/LVM, tasksel, GRUB)

### 10.2 Graver la clé USB

| Outil | OS | Sûreté |
|---|---|---|
| **Rufus** (rufus.ie) | Windows | ✅ ne liste que les clés **amovibles** → ne peut pas toucher le disque système |
| `dd if=x.iso of=/dev/sdX bs=4M` | Linux | ⚠️ **dangereux** : mauvais `/dev/sdX` = disque système écrasé, **sans confirmation**. Vérifier avec `lsblk` d'abord |

La gravure **efface toute la clé** (≥ 4 Go). En UEFI : Rufus gère le mode, parfois désactiver **Secure Boot**.

### 10.3 Booter sur la clé

Au démarrage, touche du **menu de boot** (souvent **F12/F11/Échap/F2/Suppr**, affichée brièvement) →
choisir la clé USB. Équivalent physique de l'**ordre d'amorçage** réglé dans VirtualBox.

### 10.4 VM vs bare-metal

| Étape | VirtualBox | Bare-metal (USB) |
|---|---|---|
| Support | ISO branchée (virtuel) | clé USB gravée |
| Boot | ordre d'amorçage VirtualBox | menu de boot du BIOS/UEFI |
| Disque cible | `.vdi` **isolé** (zéro risque) | **vrai disque** ⚠️ |
| Install | identique | identique |

> **⚠️ Danger n°1 (bare-metal) :** à l'étape partitionnement, choisir le **mauvais disque** efface l'OS
> existant (Windows inclus). Risque **inexistant** en VM. N'installer en bare-metal que sur une machine
> **dédiée/sacrifiable**, jamais sur son poste principal.

### 10.5 Rappel isolation WSL

WSL est isolé de Windows **sauf** sous **`/mnt/c/...`** = le vrai disque Windows monté. Un `rm` sur
`/mnt/c/` supprime de vrais fichiers Windows. Les commandes sur le système WSL propre (`/home`, `/`)
n'ont aucun impact sur Windows.

---

## 11. Vagrant : des VM reproductibles en code

### 11.1 Le rôle

**Vagrant automatise la création de VM reproductibles.** Au lieu de cliquer dans VirtualBox (ISO,
installateur, réseau, SSH), on décrit la VM dans un **`Vagrantfile`** et `vagrant up` la fournit prête.
C'est de l'**Infrastructure as Code** pour le poste de dev (pendant cloud = Terraform). Vagrant pilote
VirtualBox (le « provider »).

### 11.2 La « box »

Une **box** = une VM **déjà installée** (image toute faite, téléchargée depuis Vagrant Cloud). Plus
besoin d'ISO ni d'installateur : `debian/trixie64` est déjà un Debian prêt, cloné instantanément.

### 11.3 Le Vagrantfile

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "debian/trixie64"
  config.vm.hostname = "web-server"
  config.vm.network "private_network", ip: "192.168.56.10"
  config.vm.provider "virtualbox" do |vb|
    vb.memory = 2048
    vb.cpus = 2
  end
  config.vm.provision "shell", inline: "apt update && apt install -y nginx"
end
```

### 11.4 Les commandes

```bash
vagrant up        # créer + démarrer
vagrant ssh       # se connecter (SSH auto-configuré, pas de port forwarding manuel)
vagrant halt      # éteindre
vagrant destroy   # supprimer (repartir propre)
```

### 11.5 Intérêt DevOps & nuance

- **IaC** : environnement décrit dans un fichier versionnable (Git).
- **Reproductibilité** : `vagrant up` donne la même VM pour tout le monde.
- **Multi-VM** : un Vagrantfile peut lancer plusieurs VM → idéal pour pratiquer **Ansible** (1 contrôleur + N cibles).
- **Jetable** : `destroy` + `up` en secondes → expérimenter sans peur.

> Nuance : Vagrant **cache** l'install (pas d'ISO/partitionnement). Pour **apprendre** l'install, la faire
> à la main une fois est formateur ; Vagrant évite ensuite de la refaire 50 fois. Ordre : manuel d'abord, Vagrant ensuite.

---

## 12. Les 3 couches de l'automatisation (carte mentale)

Chaque outil agit à un **moment différent** du cycle de vie d'une machine.

```
1. CRÉER la machine        → Terraform (cloud)  / Vagrant (local)
2. INSTALLER l'OS          → preseed / Kickstart / autoinstall   (ou box pré-installée + cloud-init au 1er boot)
3. CONFIGURER l'intérieur  → Ansible
```

| Couche | Question | Outils |
|---|---|---|
| **1. Infra** | « crée-moi une **machine** » | **Terraform** (cloud/prod), **Vagrant** (VM locale de dev) |
| **2. Install OS** | « installe l'**OS** dessus » | **preseed** (Debian), **Kickstart** (Red Hat), **autoinstall** (Ubuntu), **cloud-init** (1er boot) |
| **3. Config** | « configure ce qu'il y a **dedans** » | **Ansible** (paquets, users, services, fichiers) |

**Analogie maison** : Terraform/Vagrant **construisent la maison** ; preseed/Kickstart/cloud-init = la
**livraison standard** (OS de base) ; Ansible **meuble et aménage** (nginx, users, firewall…).

### Distinctions à retenir

- **Vagrant vs preseed/Kickstart** : Vagrant **saute l'install** (utilise une **box** déjà installée) ;
  preseed/Kickstart **automatisent l'install elle-même** (répondre à l'installateur). cloud-init
  **configure au 1er boot** (ce qui configure un EC2).
- **Vagrant vs Terraform** : même idée (infra as code), échelle différente — Vagrant = **labo local**,
  Terraform = **vraie infra cloud** (réseaux, bases, N VM).
- **Vagrant vs Ansible** : **complémentaires**. Vagrant **crée** la VM, Ansible **configure l'intérieur**
  (Ansible ne crée pas de VM). Vagrant peut **appeler Ansible** comme provisioner.

### Affiner la carte : cloud-init vs Ansible, et la couche 2 sautée

**cloud-init vs Ansible** (même couche 3 = configurer, mais cousins, pas jumeaux) :

| | cloud-init | Ansible |
|---|---|---|
| Quand | **une fois**, au 1er boot | quand on veut, répété |
| D'où | de **l'intérieur** de la machine | de **l'extérieur** (push SSH) |
| Puissance | basique (bootstrap) | complet (rôles, boucles, N machines) |

→ souvent combinés : cloud-init amorce (Python + clé SSH) puis **passe le relais à Ansible**.

**La couche 2 (install OS) est souvent SAUTÉE** : Vagrant (box) et Terraform (AMI/image cloud) partent
d'**images déjà installées** → l'OS est déjà sur le disque, pas besoin d'autoinstall/preseed/Kickstart.
Ces derniers servent quand il n'y a **pas d'image toute faite** : **bare-metal / disque vide**.

### La carte complète

| Couche | Rôle | Outils | Analogie maison |
|---|---|---|---|
| **1** | créer la machine (CPU/RAM/disque) | Terraform, Vagrant | le terrain + la coquille |
| **2** | installer l'OS (souvent sautée si image prête) | autoinstall, preseed, Kickstart | construire la maison |
| **3** | configurer | cloud-init (express 1x), Ansible (complet, continu) | emménager |

> Une « machine » créée en couche 1 inclut toujours un **disque** (stockage). Avec Vagrant/Terraform, ce
> disque vient **déjà rempli** d'un OS (box/image) → couche 2 sautée. Un disque **vide** exige la couche 2.

---

## 13. autoinstall / preseed / Kickstart / cloud-init (install non interactive)

Automatiser l'**installation de l'OS** = fournir à l'installateur un fichier de réponses, lu au démarrage.
Un par famille d'installateur (cf. §8.1, §12) :

| Fichier | Installateur | Distribution | Format |
|---|---|---|---|
| **autoinstall** (`user-data`) | Subiquity | Ubuntu | YAML (cloud-init) |
| **preseed** | debian-installer | Debian | clés `d-i ...` |
| **Kickstart** (`ks.cfg`) | Anaconda | RHEL/Rocky/Alma | directives Kickstart |
| **cloud-init** | — | tous / cloud | YAML, au **1er boot** (configure un EC2) |

### 13.1 Exemple autoinstall (Ubuntu)

```yaml
#cloud-config
autoinstall:
  version: 1
  identity:
    hostname: srv01
    username: ubuntu
    password: "$6$..."     # hash via: openssl passwd -6
  ssh:
    install-server: true
    allow-pw: false
```

- **1ère ligne `#cloud-config` obligatoire**.
- Mot de passe **jamais en clair** → **hash** `$6$...` (SHA-512) généré par `openssl passwd -6`.
- `allow-pw: false` = SSH par **clé** uniquement (durcissement).

### 13.2 Où le placer / le lancer

- Fichiers **`user-data`** + **`meta-data`** (ce dernier peut être vide).
- Méthode **NoCloud** : les mettre sur un support étiqueté **`cidata`** (petite ISO/USB), attaché comme
  2e lecteur ; Subiquity le détecte. Parfois ajouter `autoinstall` aux paramètres noyau au menu GRUB.
- Méthode **HTTP** : `python3 -m http.server`, puis au boot `autoinstall ds=nocloud-net;s=http://<ip>:8000/`.

> Puissant mais **fiddly**. Pour s'entraîner vite sur des VM, **Vagrant** (box pré-installée) donne le même
> résultat en `vagrant up`. autoinstall/preseed/Kickstart = la vraie compétence pour le **bare-metal/cloud** en entreprise.

### 13.3 Noms de fichiers par famille

| Famille | Fichier(s) | Extension | Nom imposé ? | Fourni via |
|---|---|---|---|---|
| **Ubuntu** (autoinstall) | **`user-data`** + **`meta-data`** | **aucune** | ✅ **strict** (détecté par le support `cidata`) | image/USB `cidata` ou HTTP |
| **Debian** (preseed) | **`preseed.cfg`** | `.cfg` | ❌ libre | boot `preseed/url=http://.../preseed.cfg` |
| **RHEL/Alma** (Kickstart) | **`ks.cfg`** | `.cfg` | ❌ libre | boot `inst.ks=http://.../ks.cfg` |

Validateurs : `cloud-init schema --config-file user-data` (Ubuntu/cloud-init), `ksvalidator -v RHEL10 ks.cfg` (pykickstart).

### 13.4 Deux installateurs ISO = deux ISO distinctes

Une install automatisée depuis ISO utilise **2 ISO séparées** :

| ISO | Origine | Rôle |
|---|---|---|
| ISO de la distrib (Ubuntu…) | **téléchargée** (~2-3 Go) | **quoi** installer (l'installateur) |
| ISO `cidata` | **fabriquée** (user-data + meta-data) (~Ko) | **comment** (les réponses) |

Les deux sont attachées à la VM (2 lecteurs optiques). L'install se fait **dans une NOUVELLE VM** (pas sur
l'hôte ni dans WSL) : WSL/Windows ne sert qu'à **écrire et valider** le fichier (atelier). Créer/valider un
fichier **n'installe rien** (recette en attente) — contrairement à `vagrant up` qui **agit**.

### 13.5 Install (Job 1) vs cloud-init (Job 2) — et la réutilisabilité

Deux jobs distincts, souvent confondus :

| Job | Quand | Même pour les 3 familles ? |
|---|---|---|
| **Job 1 — installer l'OS** (autoinstall/preseed/Kickstart) | pendant l'install | ❌ **3 formats incompatibles** |
| **Job 2 — configurer** (cloud-init : users, paquets, SSH, fuseau) | au **1er boot** | ✅ **universel** |

**Scénarios :**
- **Install ISO** (VM/bare-metal) : Job 1 obligatoire ; cloud-init (Job 2) optionnel.
- **Image cloud** (EC2) : **pas d'install** → **cloud-init SEUL** (collé dans « user data » de la console).

**Imbriqué vs séparé (principe DRY) :** Ubuntu autorise à **imbriquer** le cloud-init dans l'autoinstall
(sous-clé `autoinstall.user-data:`) → pratique pour une install Ubuntu **jetable**, mais **non réutilisable**
(Debian/RHEL/cloud ne lisent pas `autoinstall:`). Pour **réutiliser** la config partout, garder le
**cloud-init dans un fichier séparé et autonome** (`#cloud-config`), appliqué sur n'importe quelle famille
ou instance cloud. Job 1 = spécifique par famille ; Job 2 = **un seul fichier commun** réutilisable.

---

## 14. Liens : physique (hard) vs symbolique

Un **inode** = la structure qui contient les **données** d'un fichier ; un **nom** pointe vers un inode.

| | Hard link (`ln a b`) | Lien symbolique (`ln -s a b`) |
|---|---|---|
| Nature | **2e nom** pour le même inode | fichier qui **pointe vers un chemin** |
| Même inode ? | ✅ oui (même numéro) | ❌ non (inode distinct) |
| Traverse les disques/FS | ❌ non (même filesystem) | ✅ oui |
| Pointe vers un dossier | ❌ non | ✅ oui |
| Se casse si la cible part | ❌ non | ⚠️ oui (lien mort) |
| Visible (`ls -l` montre `→`) | ❌ non | ✅ oui |

**Règles `ln` (ordre) :** `ln SOURCE NOUVEAU_NOM` — la **source doit exister**, le **nouveau nom ne doit pas**
(sinon `File exists` ; `-f` écrase). Comme `cp`/`mv` : « DE → VERS ». On **ne crée pas** le 2e fichier avant.
Le compteur de liens (après les permissions) = nombre de noms ; les données ne disparaissent qu'à **0**.

**Usages réels :** le **symbolique domine** (`/boot/vmlinuz`, usr-merge, `systemctl enable`, nginx
`sites-enabled`, `/etc/alternatives`, déploiement `current →`). Le **physique** sert surtout aux
**sauvegardes dédupliquées** (rsync `--link-dest`, Time Machine).

---

## 15. Gestion de fichiers : apt vs /opt, et le mythe /tmp

### 15.1 `apt`/`dnf` (chemins gérés) vs `/opt` (dépôt manuel)

| | `apt`/`dnf` | `/opt` |
|---|---|---|
| Qui décide les chemins | **le paquet** (fixe : `/usr`, `/etc`, `/var`) | **toi/ton script** |
| Dossier courant compte ? | ❌ jamais | n'importe où si tu ne précises pas (`tar -C /opt`) |
| Suivi / désinstall | base de données, `apt remove` | manuel (`rm -rf`) |

`/opt` = convention pour les apps **hors** gestionnaire de paquets. Rien n'y va automatiquement.

### 15.2 Le mythe `/tmp = RAM vidé au reboot` (souvent FAUX)

Ça **dépend de la distro** (vérifier : `df -Th /tmp`) :
- **Ubuntu 24.04** : `/tmp` = **dossier sur disque** (ext4), vidé par **systemd-tmpfiles** (règle `D /tmp ... 30d`) — pas la RAM.
- **Debian 13 / Fedora / Arch** : `/tmp` = **tmpfs** (RAM) → vidé au reboot.
- **AlmaLinux 10** : `/tmp` sur disque, règle `q ... 10d` (pas de `D`) → **survit au reboot**, purge >10j.

Règles tmpfiles : `D` = vider au boot ; `q`/`Q` = ne pas vider ; `#` = désactivé ; `30d` = purge les vieux
fichiers. **Ne jamais compter sur le reboot pour nettoyer** ; créer les temporaires avec **`mktemp`**
(nom unique → anti-collision et anti-attaque par lien symbolique).

---

## 16. Systèmes de fichiers : classiques, union (Docker), CoW, spécialisés

### 16.1 Les 3 familles

| Famille | Exemples | CoW ? | Rôle |
|---|---|---|---|
| **Classiques** | ext4 (défaut Debian/Ubuntu), xfs (défaut RHEL) | ❌ | stocker des fichiers sur une partition (ton `/`) |
| **Union (empilement)** | **OverlayFS** | ✅ (par couches) | socle des **images de conteneurs** |
| **CoW natifs** | Btrfs (dans le noyau), ZFS (hors noyau) | ✅ (intégré) | snapshots/clones instantanés |

### 16.2 Copy-on-write (CoW) : 2 sources

**CoW = « ne copie pas tant qu'on n'écrit pas »** : données partagées ; à la 1ʳᵉ modif → copie privée du fichier changé.

| Source du CoW | Qui le fournit | Marche sur |
|---|---|---|
| **Union** (OverlayFS) | le FS d'empilement **lui-même** | ext4/xfs (pas de CoW natif) |
| **Natif** (Btrfs/ZFS) | **le FS lui-même** | si l'hôte est en Btrfs/ZFS |

### 16.3 Docker : OverlayFS vs overlay2

- **OverlayFS** = le FS d'empilement **du noyau** (la techno).
- **overlay2** = le **pilote de stockage Docker** qui **utilise** OverlayFS (nom affiché par `docker info`).
- → **Même chose, deux niveaux.** Le CoW de Docker vient de là, **par-dessus ext4/xfs** (pas besoin de Btrfs).

```
Docker → pilote overlay2 → OverlayFS (noyau) → ext4/xfs (hôte) → disque
```
Le pilote **dépend de l'hôte** : `overlay2` sur ext4/xfs (défaut, ~99%) ; `btrfs`/`zfs` seulement si l'hôte l'est.
Vérifier : `docker info | grep -iE "storage driver|backing filesystem"`.

### 16.4 Ce qu'on voit dans un conteneur

Arbre Linux complet (`/etc`, `/bin`, `/usr`…) = **userland de l'IMAGE**, isolé par namespaces (≠ hôte).
Mais le **NOYAU est partagé** avec l'hôte (différence clé conteneur vs VM).
- `docker run debian cat /etc/os-release` → "Debian" (userland de l'image)
- `docker run debian uname -r` → noyau de **l'hôte** (partagé)
Dossiers spéciaux (hors image) : `/proc`,`/sys` (virtuels, noyau), `/dev` (minimal, injecté Docker), `/etc/hosts|resolv.conf` (réseau Docker).

### 16.5 FS spécialisés

| FS | Usage |
|---|---|
| **FAT32 / exFAT** | échange multi-OS (USB/SD) ; **FAT32 imposé pour l'ESP** (l'UEFI ne lit que ça, cf. §8 et DevSecOps.md §57) |
| **tmpfs** | FS **en RAM**, volatil, pour `/tmp`, `/run` (cf. mythe `/tmp` §15) |
| **F2FS** | optimisé **flash** (mobile, embarqué) |
| **ZFS** | intégrité, snapshots, pools RAID-Z ; **hors noyau** (licence **CDDL** jugée incompatible GPL → module externe) |

> Deux licences **libres** peuvent être **incompatibles entre elles** (ZFS CDDL vs noyau GPL) → ZFS reste hors du système standard ; Btrfs, lui, est **dans** le noyau.

### 16.6 Btrfs en pratique (lab : pool, snapshots, maintenance)

2026-12-06 — Lab Btrfs sur disques virtuels (`sdb`…`sde`, AlmaLinux). Création d'un **pool multi-device RAID1**, montage, intégrité, snapshots, maintenance.

**Créer un pool + profils de redondance**
```
sudo mkfs.btrfs -L pool_btrfs -d raid1 -m raid1 -f /dev/sdb1 /dev/sdb2
sudo btrfs filesystem show /dev/sdb1
```
- `-d` = profil **données**, `-m` = profil **métadonnées**, `-L` = label, `-f` = **forcer** (écraser un FS existant).
- Profils **par défaut** : **1 seul** device → données `single`, métadonnées **`DUP`** ; **plusieurs** devices → métadonnées `raid1`. `RAID1` exige **≥ 2 devices** (sinon `have 1 device but 2 required`).
- ⚠️ **RAID1 sur 2 partitions du même disque (sdb1+sdb2) = aucune redondance réelle** (si `sdb` meurt, tout est perdu). Le vrai RAID1 se fait sur **disques physiques différents** (`/dev/sdc /dev/sdd`). RAID **5/6 Btrfs = instable (write hole)**, à éviter.

**Monter + lire l'état (le piège `show` vs `df`/`usage`)**
```
sudo mkdir -p /mnt/pool_btrfs
sudo mount /dev/sdb1 /mnt/pool_btrfs          # multi-device : monter N'IMPORTE QUEL device, Btrfs trouve les autres
sudo btrfs filesystem usage /mnt/pool_btrfs   # espace RÉEL (brut vs utilisable)
```
> `btrfs filesystem show /dev/sdX` lit le **périphérique** (marche démonté). `btrfs filesystem df`/`usage` interrogent le **FS monté** → il faut un **point de montage**, pas un `/dev/...` (sinon `not a directory`). Sur Btrfs, `usage` est plus fiable que le `df` classique.

**Options de montage utiles (fstab)**
```
UUID=<uuid>  /mnt/pool_btrfs  btrfs  defaults,compress=zstd,noatime  0 0
```
- `compress=zstd` : compression transparente (uniquement sur les **nouvelles** écritures). `noatime` : perf.
- SSD : `discard=async` (TRIM en ligne) **ou** `fstrim.timer` (périodique, souvent préférable) — **l'un ou l'autre**, pas les deux. `ssd` n'active **pas** le TRIM (Btrfs auto-détecte).
- `0 0` : pas de `dump`, **pas de fsck au boot** (Btrfs n'a pas de fsck classique ; intégrité par **checksums** `crc32c` + `scrub`). Même logique que XFS (`pass=0`).
- BDD / images de VM : désactiver le CoW sur un **dossier** pour éviter la fragmentation → `sudo chattr +C /mnt/pool_btrfs/vm` (dossier vide ; contrepartie : plus de checksums ni compression dessus).

**Sous-volumes + snapshots + sauvegarde incrémentale**
```
sudo btrfs subvolume create /mnt/pool_btrfs/@data
sudo btrfs subvolume snapshot -r /mnt/pool_btrfs/@data /mnt/pool_btrfs/@data_snap   # -r = lecture seule (requis pour send)
sudo btrfs subvolume list /mnt/pool_btrfs
sudo btrfs send /mnt/pool_btrfs/@data_snap | sudo btrfs receive /mnt/backup        # sauvegarde complète
sudo btrfs send -p <snap_parent> <snap_nouveau> | sudo btrfs receive /mnt/backup   # -p = incrémental (diff only)
```
- `-r` obligatoire pour `send` (sinon `subvolume is not read-only`). `-p` n'envoie que la **différence** = vraie stratégie de backup.

**Intégrité & maintenance**
```
sudo btrfs scrub start /mnt/pool_btrfs        # relit tout, vérifie les checksums, RÉPARE depuis la copie saine (RAID1)
sudo btrfs scrub status /mnt/pool_btrfs
sudo btrfs device stats /mnt/pool_btrfs       # compteurs d'erreurs PAR disque (write/read/checksum)
```
- `device stats` : des compteurs qui **montent d'un contrôle à l'autre** = **disque à remplacer avant la panne**.
- **Scrub planifié mensuel** (attrape la corruption silencieuse) — cron : `0 3 1 * * root btrfs scrub start /mnt/pool_btrfs`, ou mieux un **timer systemd** (journalisation intégrée, cf. §3). Toujours vérifier avec `scrub status` après coup.

**Le piège `ENOSPC`** : Btrfs peut dire **« No space left on device »** alors que `df` montre de la place → **métadonnées/chunks saturés**. Diagnostic puis rééquilibrage :
```
sudo btrfs filesystem usage /mnt/pool_btrfs
sudo btrfs balance start -dusage=50 /mnt/pool_btrfs
```

> Suite d'exercices qui font « cliquer » Btrfs : **1)** pool RAID1 sur 2 **disques** (sdc+sdd) → **2)** snapshot `-r` → **3)** `send | receive` vers sde → **4)** `scrub` → **5)** simuler une panne (`btrfs replace`).

---

## 17. NFS : partage réseau, exports, le piège `no_subtree_check`, Swarm/K8s

NFS (Network File System) = partager un dossier d'un serveur vers plusieurs clients, comme s'il était local. NFSv4.2 : **un seul port TCP 2049**, plus besoin de rpcbind/mountd/statd. Paquet : `nfs-kernel-server` (Debian/Ubuntu) **ou** `nfs-utils` (RHEL/Rocky/AlmaLinux, serveur **et** client).

### 17.1 Exports (`/etc/exports`) et racine NFSv4

Une racine (`fsid=0`) sert de point d'entrée ; les clients montent **relativement** à cette racine.

```
/srv/nfs         <RESEAU>/24(rw,sync,fsid=0,crossmnt,no_subtree_check)
/srv/nfs/partage <RESEAU>/24(rw,sync,no_subtree_check,no_root_squash)
/srv/nfs/projets <RESEAU>/24(ro,sync,no_subtree_check,all_squash)
```
→ `/srv/nfs/partage` se monte via `<IP_SERVEUR>:/partage` (relatif à `fsid=0`), **pas** `:/srv/nfs/partage`.
Appliquer : `sudo exportfs -ra` · vérifier : `sudo exportfs -v`.

| Option | Sens |
|---|---|
| `rw` / `ro` | lecture-écriture / lecture seule |
| `sync` | écrit sur disque avant de répondre (toujours en prod) |
| `fsid=0` | désigne la racine du pseudo-FS NFSv4 (**une seule** ligne) |
| `root_squash` (défaut) | le root du client devient `nobody` (sécurité) |
| `no_root_squash` | le root reste root (machines de confiance : Ansible…) |
| `all_squash` | **tous** les utilisateurs deviennent `nobody` (partage public) |

### 17.2 Le squash → propriétaire `nobody`

Un fichier écrit affiché `nobody:nobody` côté serveur = **squash à l'œuvre** (voulu : un root client ne devient pas root serveur). Ce n'est **pas** un bug idmapd si les exports ont `root_squash`/`all_squash`.

### 17.3 Piège de test : `tee` affiche TOUJOURS

`echo x | sudo tee fichier` imprime `x` à l'écran **même si l'écriture échoue** (tee recopie stdin→stdout ; l'erreur part sur **stderr**). Donc l'affichage ne prouve **rien**.
→ Tester une **interdiction** = vérifier le **résultat réel** + le **code retour** :
```
echo test | sudo tee /mnt/nfs-projets/x.txt ; echo "code=$?"
```
`code=0` = réussi ; `code≠0` + `Read-only file system` = refusé. (Même logique que `curl` sans `-k` → `000`, ou HAProxy non `reload`.)

### 17.4 LE bug : `no_subtree_check` + même système de fichiers

Observé : un partage **`ro`** laissait quand même écrire. Cause (documentée, man `exports`) :

> `no_subtree_check` : le serveur vérifie seulement que le fichier est sur un **système de fichiers exporté**, pas dans le **sous-arbre exporté**.

Si les 3 partages sont des **sous-dossiers du même système de fichiers** (ex. tout sur `/`), et que la racine `/srv/nfs` est exportée **`rw`** : écrire dans `projets` passe le test « le fichier est-il sur un FS exporté ? » → **oui via la racine `rw`** → autorisé. Le `ro` du *dossier* projets n'est jamais consulté.
**Preuve** : les fichiers écrits via `no_root_squash` (partage) sortaient quand même `nobody:nobody` → ils étaient traités par les règles de **la racine** (`root_squash`), pas du sous-export.

### 17.5 « Système de fichiers exporté » = un volume monté (pas un dossier)

Pour NFS, « système de fichiers » = une **partition/volume formaté et monté** (une ligne `lsblk` avec `FSTYPE` + `MOUNTPOINT`), **pas** un répertoire. Si `findmnt /srv/nfs` ne renvoie rien → ce n'est pas un montage, juste un dossier de `/`. Tout `/srv/nfs/*` vit alors sur **un seul** volume → le `ro`/`rw` s'accroche au **volume**, qu'un parent `rw` écrase.

### 17.6 Fix (lever l'ambiguïté)

| Option | Comment | Portée |
|---|---|---|
| **`subtree_check`** | remplace `no_subtree_check` → le serveur vérifie le sous-arbre, le `ro` mord | garde la structure, mais perf/renommages fragiles |
| **FS dédié** (bind mount ou **disque** séparé) | `mkfs.xfs /dev/sdX` + `mount … /srv/nfs/projets` → projets = son propre volume | **robuste, toutes distros** (méthode prod) |

Avec un FS dédié, le test devient « le fichier est sur `sdX` ; `sdX` est exporté ? » → **oui, en `ro` seulement** → écriture refusée. Règle prod : **un export = un système de fichiers**.
> Une config qui marche chez l'auteur d'un guide (ex. sur Ubuntu) peut **échouer ailleurs** (RHEL) : les exports imbriqués même-FS + `no_subtree_check` = comportement **dépendant du noyau**. Leçon : ne pas compter dessus.

### 17.7 NFS pour Docker Swarm / Kubernetes (stockage partagé RWX)

Besoin : derrière un load balancer, un fichier uploadé sur `web1` doit exister sur `web2` → **store partagé** (comme Redis pour les sessions, DevSecOps.md §54, mais pour les fichiers).

- **Swarm** : volume NFS monté par chaque nœud.
  ```
  docker volume create --driver local --opt type=nfs \
    --opt o=addr=<IP_SERVEUR>,rw,nfsvers=4 --opt device=:/partage data-partagee
  ```
- **Kubernetes** : PV/PVC en **`ReadWriteMany` (RWX)**.

| accessMode | Sens | Techno |
|---|---|---|
| **RWO** (ReadWriteOnce) | 1 seul nœud | bloc (EBS, iSCSI, un disque) |
| **ROX** (ReadOnlyMany) | plusieurs nœuds, lecture seule | configs/statique |
| **RWX** (ReadWriteMany) | plusieurs nœuds lecture-écriture | **NFS**, EFS, CephFS |

Le stockage **bloc** est **RWO** (un seul écrivain, sinon corruption — cf. iSCSI) ; **NFS = RWX natif**, d'où son usage quand plusieurs pods/nœuds écrivent le même dossier.
⚠️ Pièges terrain : NFS = **SPOF** (serveur unique) → en prod, managé (**AWS EFS**, **Azure Files**, **GCP Filestore**) ou HA ; **jamais pour une base de données** (→ bloc RWO + réplication native) ; souvent remplacé par du **stockage objet (S3/MinIO)** pour les uploads.

### 17.8 Identités : UID/GID numériques & idmapd

NFS compare des **UID/GID numériques**, jamais des noms. Si `bob` = 1000 côté serveur et 1001 côté client → mauvais propriétaire. Deux approches : **synchroniser les UID/GID**, ou **idmapd** (traduit les noms).

`/etc/idmapd.conf` :
```
[General]
Domain = lab.local

[Mapping]
Nobody-User = nobody
Nobody-Group = nobody
```
- **`Domain`** : on ne le **découvre pas**, on le **choisit** ; seule règle = **identique partout** (serveur + clients). Pas besoin d'un vrai domaine DNS (sauf Kerberos/AD). Lire celui en vigueur : **`nfsidmap -d`** (le lancer sur chaque machine pour comparer). Par défaut (non fixé), NFSv4 le devine du domaine DNS (`hostname -f`) → flou en lab → le fixer en dur.
- **`Nobody-User`/`Nobody-Group`** : valeurs **locales à chaque distro** (c'est normal qu'elles diffèrent) — `nobody`/**`nobody`** sur AlmaLinux/RHEL (pas de `nogroup`), `nobody`/**`nogroup`** sur Debian/Ubuntu. Vérifier : `id nobody`, `getent group nobody nogroup`. Redémarrer : `sudo systemctl restart nfs-idmapd`.
- **Nuance `sec=sys`** (sans Kerberos) : les noyaux récents passent souvent les **UID/GID numériques directement** → idmapd sert surtout à traduire des **noms** (et toujours en Kerberos). Un `nobody:nobody` dû au **squash** ne se corrige **pas** avec idmapd.

### 17.9 Squash vs bug idmapd : comment distinguer (test décisif)

Tous les fichiers en `nobody` ? Deux causes **très** différentes :

| | **Squash** (voulu) | **Bug idmapd** |
|---|---|---|
| `ls` **local sur le serveur** | `nobody` (le fichier **est** nobody sur disque) | le **vrai** user (ex. `aya`) |
| `ls` côté **client** | `nobody` | `nobody` |
| Cause | `root_squash`/`all_squash` | `Domain` différent **ou** `nfs-idmapd` arrêté |
| Correction | aucune (normal) | aligner `Domain`, relancer le service |

→ **Le test qui tranche : regarder `ls` en LOCAL sur le serveur.** Si le fichier y est **déjà** `nobody`, c'est le **squash** (problème d'écriture, pas d'affichage). Le bug idmapd est un problème **d'affichage** : le serveur montre le vrai user, seul le client voit `nobody`.
Indice bonus : un groupe affiché en **numéro brut** (`65534`) au lieu d'un nom = idmapd qui ne traduit pas ; un nom différent par distro (`nobody` vs `nogroup` pour le **même GID 65534**) = idmapd qui **marche**.
Tester idmapd pour de vrai : écrire **en tant qu'utilisateur normal** (pas `sudo`) sur un export **sans squash**, l'utilisateur devant exister **des deux côtés** (idmapd mappe par **nom**) → le fichier doit garder ce nom, pas `nobody`.

### 17.10 Remonter le partage : quand c'est utile (et quand c'est inutile)

Le client **met en cache** les attributs (propriétaire) et les correspondances idmap → un changement n'apparaît pas en direct.

| Tu as changé… | Démonter/remonter nécessaire ? |
|---|---|
| le `Domain` idmapd | ❌ non → `sudo nfsidmap -c` (vide le cache) suffit ; le cache attributs expire seul (`actimeo`) |
| les **options d'export** serveur (`ro`/`rw`, squash, fsid) | ✅ oui → remontage propre, sinon le cache client **te trompe** (le piège `ro` du §17.4) |

En **prod**, on évite l'`umount` (process actifs → `target is busy`) : on préfère `nfsidmap -c` ou laisser le cache expirer. Le démontage est surtout un **réflexe de lab**.

### 17.11 Performances NFS : mesurer, puis régler (méthode en 3 temps)

Règle d'or : **mesurer → changer UNE chose → re-mesurer**. Sans base, aucun gain n'est attribuable.

**1) Benchmark de référence — côté CLIENT** (c'est l'expérience réelle du client) :
```
dd if=/dev/zero of=/mnt/nfs-partage/bench bs=1M count=100 oflag=direct   (écriture)
dd if=/mnt/nfs-partage/bench of=/dev/null bs=1M iflag=direct             (lecture)
```
⚠️ Si client et serveur sont sur le **même hôte**, on mesure le **cache RAM**, pas le réseau. Bench réaliste = **client distant**, **jeu > RAM**, cache vidé : `echo 3 | sudo tee /proc/sys/vm/drop_caches`.

**2) Tuning du montage — côté CLIENT** (les options de montage vivent côté client) :

| Option | Rôle |
|---|---|
| `rsize=1048576` / `wsize=1048576` | blocs lus/écrits de 1 Mio → **moins d'allers-retours** réseau |
| `noatime` | ne pas réécrire la date d'accès à chaque lecture (moins d'écritures) |
| `nconnect=4` | **4 connexions TCP parallèles** (contourne la limite d'une seule, bridée par la latence) |
| `_netdev` / `nofail` | attendre le réseau au boot / ne pas bloquer le démarrage si indisponible |

**3) Tuning système (`sysctl`) — côté CLIENT ET SERVEUR** (une connexion TCP a 2 bouts) : agrandir les **tampons réseau** `net.core.rmem_max`/`wmem_max`.

**Tampon (buffer)** = zone de RAM où les données **attendent** entre un côté rapide (réseau) et un côté lent (l'appli) — comme une **boîte aux lettres**. Plus elle est grande, moins l'émetteur fait de pauses → débit plus élevé. Loi : **débit ≈ taille du tampon ÷ latence** (produit bande-passante × délai). `rmem` = tampon de réception, `wmem` = tampon d'émission.

---

## 18. `dd` : copie d'octets bas niveau (bench, images disque)

`dd` copie des **octets bruts** d'une **entrée** vers une **sortie**, bloc par bloc. Le « copier-coller » bas niveau d'Unix.

| Paramètre | Sens |
|---|---|
| **`if=`** | **i**nput **f**ile = d'où on **LIT** (entrée) |
| **`of=`** | **o**utput **f**ile = où on **ÉCRIT** (sortie) |
| `bs=1M` | **b**lock **s**ize = taille d'un bloc (1 Mio) |
| `count=100` | nombre de blocs → 100 × 1 Mio = 100 Mio |
| `oflag=direct` / `iflag=direct` | écriture/lecture **directe**, **contourne le cache RAM** (indispensable pour un vrai bench) |

Fichiers spéciaux : **`/dev/zero`** = source infinie de zéros (générer des données) ; **`/dev/null`** = trou noir (jeter les données lues). Sortie `100+0 enregistrements` = 100 blocs complets, `+0` partiel.
> ⚠️ Surnommé **« disk destroyer »** : `of=/dev/sda` **écrase le disque entier** sans confirmation. **Vérifier `of=` deux fois.**

---

## 19. Bits, octets & caractères : encodage et compression

| Unité | C'est quoi | Taille |
|---|---|---|
| **bit** | la plus petite info : **0 ou 1** | — |
| **octet** (byte) | **8 bits** | 8 bits |
| **caractère ASCII** (`A`) | **1 octet** | 8 bits |

**Pourquoi pas 1 bit par lettre ?** Un bit = **2 possibilités** seulement (comme une question oui/non). Coder une lettre = la **distinguer parmi 100+ caractères** (alphabet + chiffres + ponctuation) → il faut ~7 bits. Chaque bit **double** les combinaisons : 2ⁿ (7 bits = 128 = tout l'ASCII).

**Le « gaspillage » est réel** : l'ASCII d'origine tient sur **7 bits** ; le 8ᵉ et le calage sur l'octet = **confort matériel** (la mémoire s'adresse par octets, tout est multiple de 8).

**L'alternative = la compression** : donner des codes **courts aux caractères fréquents**, longs aux rares = **codage de Huffman** (cœur de ZIP/gzip). ASCII = simple mais fixe ; compression = efficace mais complexe.

⚠️ **UTF-8** : seuls les caractères simples (a–z, 0–9) = 1 octet. Accentués (`é` = 2 octets), emojis (😀 = 4 octets) = plus.
Rappel stockage : 1 secteur = 512 octets = 512 lettres ASCII ; un bench `dd` de 100 Mio ≈ 100 millions de lettres.

---

## 20. NFS + Kerberos (`sec=krb5p`) de bout en bout : AlmaLinux (KDC+serveur) ↔ Ubuntu (client)

Déploiement complet NFSv4 chiffré par Kerberos. Corrige `sec=sys` (confiance aveugle à l'UID, cf. §17) par un **ticket cryptographique** obligatoire. Testé bout en bout.

### Architecture du lab

| Rôle | OS | FQDN | IP | Interface / Zone |
|---|---|---|---|---|
| **KDC + serveur NFS** | AlmaLinux/RHEL | `rhel.lab.local` | `<IP_SERVEUR>` | `enp0s8` (zone `internal`) |
| **Client NFS** | Ubuntu | `ubuntu.lab.local` | `<IP_CLIENT>` | réseau interne |
| **Realm Kerberos** | — | `LAB.LOCAL` (toujours MAJUSCULES) | — | — |

### Phase 1 — Étapes communes sur LES DEUX machines

Kerberos exige une **résolution de noms directe ET inverse** parfaite et une **horloge synchronisée** (tolérance max 5 min).

**1.1 Synchroniser l'horloge (NTP)**
```
sudo timedatectl set-ntp true
timedatectl
```
`set-ntp true` : active la synchro automatique (chrony / systemd-timesyncd).

**1.2 Résolution de noms dans `/etc/hosts` (sans écraser l'existant)**
```
sudo tee -a /etc/hosts << 'EOF'
<IP_SERVEUR>   rhel.lab.local rhel
<IP_CLIENT>    ubuntu.lab.local ubuntu
EOF
```
`tee -a` = ajoute à la fin ; `<< 'EOF'` = here-document (injecte le bloc tel quel).
🔀 **KDC 3ᵉ machine séparée** : ajoute aussi sa ligne (ex. `kdc.lab.local`) dans `/etc/hosts` sur **toutes** les machines.

**1.3 Créer l'utilisateur Unix de test `aya`** (sans slash final sur le shell)
```
sudo useradd -m -s /bin/bash aya
```
`-m` crée `/home/aya` ; `-s /bin/bash` (pas `/bin/bash/` → `Not a directory`).

### Phase 2 — Serveur `rhel.lab.local` (AlmaLinux/RHEL)

**2.1 Nom d'hôte complet (FQDN)**
```
sudo hostnamectl set-hostname rhel.lab.local
hostname -f
```
`hostname -f` doit renvoyer `rhel.lab.local` (Kerberos vérifie le FQDN).

**2.2 Installer KDC + NFS (famille Red Hat)**
```
sudo dnf install -y krb5-server krb5-workstation nfs-utils
```
`krb5-server` = démons KDC (`krb5kdc`) + admin (`kadmind`) ; `krb5-workstation` = outils (`kinit`, `klist`, `kdestroy`, `kadmin`) ; `nfs-utils` = serveur/client NFS + démons GSS (`gssproxy`, `rpc.gssd`).
🔀 **KDC 3ᵉ machine** : sur le serveur NFS, installer seulement `krb5-workstation nfs-utils` ; `krb5-server` uniquement sur le KDC dédié.

**2.3 `/etc/krb5.conf` (conserver commentaires `#` et crypto-policies)**
Sauvegarder puis **éditer** (`sudo vi`) — laisser `includedir /etc/krb5.conf.d/` intact, adapter les 3 blocs :
```
sudo cp /etc/krb5.conf /etc/krb5.conf.bak
```
```
[libdefaults]
    default_realm = LAB.LOCAL
    dns_lookup_realm = false
    dns_lookup_kdc = false

[realms]
    LAB.LOCAL = {
        kdc = rhel.lab.local
        admin_server = rhel.lab.local
    }

[domain_realm]
    .lab.local = LAB.LOCAL
    lab.local = LAB.LOCAL
```
🔀 **KDC 3ᵉ machine** : mettre le FQDN du KDC dans `kdc =` et `admin_server =`.

**2.4 Configurer le KDC (`/var/kerberos/krb5kdc/`) et créer la base**
Remplacer `EXAMPLE.COM` par `LAB.LOCAL` **sans effacer** les paramètres crypto système :
```
sudo sed -i 's@EXAMPLE\.COM@LAB.LOCAL@g' /var/kerberos/krb5kdc/kdc.conf /var/kerberos/krb5kdc/kadm5.acl
sudo kdb5_util create -s -r LAB.LOCAL
```
`sed -i 's@…@…@g'` = remplace en place (séparateur `@`) ; `kdb5_util create -s -r` = crée la base du realm (`-r`) + le stash file (`-s`, mot de passe maître chiffré → démarrage auto au boot).
🔀 **KDC 3ᵉ machine** : cette étape s'exécute **uniquement** sur le KDC.

**2.5 Créer les principals et extraire la clé du service NFS** (KDC local → `kadmin.local`)
```
sudo kadmin.local -q "addprinc admin/admin@LAB.LOCAL"
sudo kadmin.local -q "addprinc -randkey nfs/rhel.lab.local"
sudo kadmin.local -q "ktadd -k /etc/krb5.keytab nfs/rhel.lab.local"
sudo chmod 600 /etc/krb5.keytab
```
`admin/admin` = compte admin Kerberos (choisir un `<MOT_DE_PASSE>`) ; `-randkey` = clé aléatoire (service, pas de mot de passe humain) ; `ktadd` = exporte la clé dans `/etc/krb5.keytab` ; `chmod 600` = lecture root seule.
🔀 **KDC 3ᵉ machine** : sur le serveur NFS, pas de `kadmin.local` → utiliser `kadmin` distant :
```
sudo kadmin -p admin/admin -q "addprinc -randkey nfs/rhel.lab.local"
sudo kadmin -p admin/admin -q "ktadd -k /etc/krb5.keytab nfs/rhel.lab.local"
sudo chmod 600 /etc/krb5.keytab
```

**2.6 Démarrer le KDC + ouvrir le pare-feu (zone `internal`)**
Vérifier la zone active : `sudo firewall-cmd --get-active-zones`.
```
sudo systemctl enable --now krb5kdc kadmin
sudo firewall-cmd --zone=internal --permanent --add-service=kerberos --add-service=kadmin --add-service=kpasswd --add-service=nfs
sudo firewall-cmd --reload
```
`--zone=internal` indispensable si l'interface interne n'est pas en zone `public`.
🔀 **KDC 3ᵉ machine** : ouvrir `kerberos`/`kadmin`/`kpasswd` sur le KDC ; seulement `nfs` sur le serveur NFS.

**2.7 Exports NFSv4 chiffrés (`sec=krb5p`) avec `fsid` distincts**
```
sudo mkdir -p /srv/nfs/partage /srv/nfs/projets
sudo chmod 777 /srv/nfs/partage
sudo cp /etc/exports /etc/exports.bak

sudo tee /etc/exports << 'EOF'
# Exports NFSv4 sécurisés avec Kerberos (authentification + intégrité + chiffrement krb5p)
/srv/nfs         <RESEAU>/24(rw,sync,fsid=0,crossmnt,no_subtree_check,sec=krb5p)
/srv/nfs/partage <RESEAU>/24(rw,sync,fsid=1,no_subtree_check,no_root_squash,sec=krb5p)
/srv/nfs/projets <RESEAU>/24(ro,sync,fsid=2,no_subtree_check,all_squash,sec=krb5p)
EOF

sudo exportfs -rav
sudo systemctl enable --now nfs-server
```
`fsid=0` = racine virtuelle NFSv4 ; `fsid=1/2` = identités isolant `rw` (partage) et `ro` (projets) sur un même disque ; `sec=krb5p` = Kerberos + chiffrement (`p` = privacy) ; `exportfs -rav` = recharge tous les exports en verbeux.

### Phase 3 — Client `ubuntu.lab.local` (Ubuntu)

**3.1 FQDN**
```
sudo hostnamectl set-hostname ubuntu.lab.local
hostname -f
```

**3.2 Installer client Kerberos + NFS (famille Debian/Ubuntu)**
```
sudo apt update
sudo DEBIAN_FRONTEND=noninteractive apt install -y krb5-user nfs-common
```
`krb5-user` ≈ `krb5-workstation` ; `nfs-common` ≈ partie cliente de `nfs-utils` (`mount.nfs4`, `rpc.gssd`) ; `DEBIAN_FRONTEND=noninteractive` évite les fenêtres interactives.

**3.3 `/etc/krb5.conf` sur Ubuntu**
```
sudo cp /etc/krb5.conf /etc/krb5.conf.bak
sudo tee /etc/krb5.conf << 'EOF'
[libdefaults]
    default_realm = LAB.LOCAL
    dns_lookup_realm = false
    dns_lookup_kdc = false
    ticket_lifetime = 24h
    renew_lifetime = 7d
    forwardable = true

[realms]
    LAB.LOCAL = {
        kdc = rhel.lab.local
        admin_server = rhel.lab.local
    }

[domain_realm]
    .lab.local = LAB.LOCAL
    lab.local = LAB.LOCAL
EOF
```

**3.4 Clés machine du client (`host/` ET `nfs/`)** — via `kadmin` distant (mot de passe de `admin/admin`)
```
sudo kadmin -p admin/admin -q "addprinc -randkey host/ubuntu.lab.local"
sudo kadmin -p admin/admin -q "addprinc -randkey nfs/ubuntu.lab.local"
sudo kadmin -p admin/admin -q "ktadd -k /etc/krb5.keytab host/ubuntu.lab.local nfs/ubuntu.lab.local"
sudo chmod 600 /etc/krb5.keytab
```
`host/` + `nfs/` permettent à `rpc.gssd` de négocier le montage Kerberos au boot sans mot de passe humain (le `nfs/` est le fallback si un montage échoue en `access denied`).

**3.5 Monter en `sec=krb5p` + rendre permanent (`/etc/fstab`)**
```
sudo systemctl restart nfs-client.target
sudo mkdir -p /mnt/nfs-partage /mnt/nfs-projets

sudo mount -t nfs4 -o sec=krb5p rhel.lab.local:/partage /mnt/nfs-partage
sudo mount -t nfs4 -o sec=krb5p rhel.lab.local:/projets /mnt/nfs-projets
mount | grep nfs4
```
```
sudo tee -a /etc/fstab << 'EOF'
rhel.lab.local:/partage /mnt/nfs-partage nfs4 sec=krb5p,_netdev,nofail 0 0
rhel.lab.local:/projets /mnt/nfs-projets nfs4 sec=krb5p,_netdev,nofail 0 0
EOF
sudo systemctl daemon-reload
```
`_netdev` = attendre le réseau avant de monter ; `nofail` = ne bloque pas le boot si le serveur est éteint.

### Phase 4 — Validation de bout en bout (utilisateur `aya`)

1) Sur le KDC, créer le compte Kerberos d'`aya` :
```
sudo kadmin.local -q "addprinc aya"
```
(ou `sudo kadmin -p admin/admin -q "addprinc aya"` si KDC 3ᵉ machine)

2) Sur le client, prouver le blocage sans ticket puis l'accès après `kinit` :
```
sudo su - aya
klist                        # aucun ticket
ls /mnt/nfs-partage          # -> Permission refusée (bloqué par Kerberos)

kinit aya                    # mot de passe Kerberos d'aya
klist                        # -> krbtgt/LAB.LOCAL@LAB.LOCAL
ls -la /mnt/nfs-partage      # -> accès accordé et chiffré
```
> C'est la preuve : en `sec=krb5p`, **sans ticket valide = aucun accès** (impossible de forger un UID comme en `sec=sys`), et tout le trafic est **chiffré**.

---

## 21. Samba (SMB3 durci & chiffré) de bout en bout : serveur AlmaLinux ↔ client Ubuntu

2026-12-06 — Déploiement d'un partage de fichiers **Samba (SMB 3.1.1, chiffré et durci)** entre un **serveur AlmaLinux/RHEL** (`<IP_SERVEUR>`) et un **client Ubuntu** (`<IP_CLIENT>`), avec montage persistant côté client. **Pourquoi** : SMB est le protocole de partage universel (Windows/macOS/Linux) ; l'objectif est un partage sécurisé (chiffrement + signature + anti-null-session) et un montage qui survit au reboot.

> Valeurs réelles remplacées par des placeholders (`<IP_SERVEUR>`, `<IP_CLIENT>`, `<MOT_DE_PASSE_SAMBA>`) : adapter à ton réseau.

### 21.1 Positionnement : SMB, CIFS, Samba
- **SMB (Server Message Block)** : protocole de partage de fichiers/imprimantes sur réseau local, port **TCP 445** (le port 139 = ancien transport NetBIOS).
- **CIFS = SMB1** : ancien nom (Microsoft, 1996) d'un dialecte obsolète et vulnérable (EternalBlue/WannaCry) — à désactiver partout. Sous Linux, l'option de montage `-t cifs` utilise bien les dialectes modernes SMB2/SMB3.
- **Samba** : implémentation open source de SMB pour Linux/Unix.

| Critère | Samba (SMB3) | NFSv4 | iSCSI |
|---|---|---|---|
| Type de partage | Dossiers/fichiers (droits SMB) | Dossiers/fichiers (POSIX natif) | Disque bloc brut (`/dev/sdX` à formater) |
| Compatibilité | Universelle (Windows/macOS/Linux) | Linux/Unix (Windows complexe) | Linux, Windows, hyperviseurs |
| Chiffrement | Natif/simple en SMB3 (`smb encrypt = required`) | Kerberos (`sec=krb5p`) | SAN dédié + auth CHAP |
| Usage idéal | Partages mixtes, NAS, lecteurs réseau | Linux↔Linux, RWX Kubernetes | BDD, disques de VM |

(voir aussi section 17 pour NFS, section 20 pour NFS + Kerberos)

### 21.2 Serveur AlmaLinux — installation du paquet serveur
```
sudo dnf install -y samba
```
- `samba` : installe le démon serveur `smbd` et entraîne `samba-common-tools` (fournit `smbpasswd`, `testparm`).
> Piège rencontré : au départ seul `samba-client` était présent → `smbclient` répondait par son aide, car (1) le paquet **serveur** `samba` manquait et (2) la commande n'avait **pas de cible**. `smbclient` est un **client** ; le serveur, c'est le paquet `samba`.

### 21.3 Répertoire partagé + contexte SELinux
Sous RHEL/AlmaLinux, SELinux est **Enforcing** par défaut et bloque `smbd` sur tout dossier ne portant pas l'étiquette `samba_share_t` :
```
sudo mkdir -p /srv/samba/partage
sudo chown -R lahigic:lahigic /srv/samba/partage
sudo chmod 2775 /srv/samba/partage

sudo semanage fcontext -a -t samba_share_t "/srv/samba/partage(/.*)?"
sudo restorecon -Rv /srv/samba/partage
```
- `chmod 2775` : le bit **SGID (2)** force tout nouveau fichier/dossier à hériter du groupe propriétaire.
- `semanage fcontext -a -t samba_share_t "...(/.*)?"` : inscrit **de façon permanente** dans la politique SELinux que le dossier et tout son contenu (`(/.*)?`) portent le type `samba_share_t`.
- `restorecon -Rv` : applique ce contexte sur le disque, récursivement (`-R`) et avec affichage (`-v`).

### 21.4 Durcir `[global]` et déclarer `[partage]`
Conserver le fichier d'origine, insérer les directives de sécurité sous `[global]`, puis ajouter le partage à la fin :
```
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak

sudo sed -i '/^\[global\]/a \        server min protocol = SMB3\n        smb encrypt = required\n        server signing = mandatory\n        restrict anonymous = 2' /etc/samba/smb.conf

sudo tee -a /etc/samba/smb.conf << 'EOF'

[partage]
        comment = Partage SMB3 durci
        path = /srv/samba/partage
        valid users = lahigic
        read only = no
        browsable = yes
        create mask = 0664
        directory mask = 0775
EOF

testparm -s
```
- `server min protocol = SMB3` : dans Samba, SMB3 = alias de **SMB 3.1.1** → bloque SMB1 (EternalBlue), SMB2 et SMB 3.0.0.
- `smb encrypt = required` : impose le **chiffrement AES** de tout le trafic réseau.
- `server signing = mandatory` : signature cryptographique obligatoire des paquets (protège contre le relais NTLM).
- `restrict anonymous = 2` : désactive les **null sessions** (pas d'énumération des partages/utilisateurs sans mot de passe).
- `valid users = lahigic` : **liste blanche** au niveau du partage (un autre compte Samba valide est rejeté s'il n'est pas listé).
- `create mask = 0664` / `directory mask = 0775` : permissions POSIX maximales des fichiers/dossiers créés via SMB.
- `testparm -s` : contrôle la syntaxe de `smb.conf`.

### 21.5 Compte Samba, service `smb`, pare-feu
Samba utilise sa **propre base d'identifiants (tdbsam)**, indépendante du mot de passe Linux :
```
sudo smbpasswd -a lahigic
sudo smbpasswd -e lahigic
sudo systemctl enable --now smb

sudo firewall-cmd --zone=internal --permanent --add-service=samba
sudo firewall-cmd --reload
sudo firewall-cmd --zone=internal --list-services
```
- `smbpasswd -a lahigic` : crée le compte Samba et définit son mot de passe SMB. `-e` : s'assure qu'il est **activé**.
- `firewall-cmd --zone=internal --add-service=samba` : ouvre TCP 445 **uniquement** sur l'interface interne (ne **jamais** exposer TCP 445 sur Internet).

### 21.6 Client Ubuntu — paquets + audit du durcissement
```
sudo apt update
sudo apt install -y cifs-utils smbclient nmap
```
- `cifs-utils` : fournit `/sbin/mount.cifs` (le noyau monte le partage dans l'arborescence).
- `smbclient` : client interactif pour tester la connexion et lister les partages.

```
smbclient -L //<IP_SERVEUR> -N                       # accès anonyme (null session) -> doit ÉCHOUER
smbclient -L //<IP_SERVEUR> -U lahigic               # authentifié -> doit lister "partage"
nmap -p 445 --script smb-protocols <IP_SERVEUR>      # doit confirmer uniquement 3.1.1
```

### 21.7 Fichier d'identifiants protégé (0600) + montage manuel
Pour ne pas exposer le mot de passe en clair dans `/etc/fstab` (lisible par tous) :
```
sudo mkdir -p /etc/samba
printf "username=lahigic\npassword=<MOT_DE_PASSE_SAMBA>\n" | sudo tee /etc/samba/credentials-alma > /dev/null
sudo chmod 600 /etc/samba/credentials-alma
```
- `printf ... > /dev/null` : écrit les deux lignes proprement, sans afficher le mot de passe à l'écran.
- `chmod 600` : lecture/écriture réservées à root.

Montage manuel (laisser la **négociation automatique** choisir le dialecte) :
```
sudo mkdir -p /mnt/smb-partage
sudo mount -t cifs //<IP_SERVEUR>/partage /mnt/smb-partage -o credentials=/etc/samba/credentials-alma,uid=$(id -u),gid=$(id -g)

mount | grep cifs                          # vérifier le dialecte négocié (vers=3.1.1)
echo "Test SMB 3.1.1 chiffré" > /mnt/smb-partage/test.txt
cat /mnt/smb-partage/test.txt
```
> Piège : ne **pas** forcer `-o vers=3.0`. `server min protocol = SMB3` exige **3.1.1**, alors que `vers=3.0` réclame l'ancien **3.0.0** → échec `Operation not supported`. Sans option `vers=`, la négociation sélectionne directement 3.1.1.
- `uid=$(id -u),gid=$(id -g)` : mappe les fichiers distants sur ton utilisateur Ubuntu courant → écriture directe sans `sudo`.

### 21.8 Montage persistant (`/etc/fstab`) + test à chaud
```
echo "//<IP_SERVEUR>/partage /mnt/smb-partage cifs credentials=/etc/samba/credentials-alma,uid=1000,gid=1000,_netdev,nofail 0 0" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload

sudo umount /mnt/smb-partage
sudo mount -a
ls -la /mnt/smb-partage/
```
- `_netdev` : systemd attend l'initialisation du réseau avant de monter.
- `nofail` : ne bloque pas le démarrage de la machine si le serveur Samba est éteint.
- `sudo mount -a` : relit `/etc/fstab` et monte les entrées non montées (prouve que la ligne survivra au reboot).

### 21.9 Journal des erreurs rencontrées
| Erreur | Cause réelle | Solution appliquée |
|---|---|---|
| `smbclient -U lahigic` affiche l'aide (`Utilisation : smbclient...`) | Paquet **serveur** `samba` pas installé (seulement `samba-client`) **et** cible `//<IP_SERVEUR>/partage` manquante dans la commande | `sudo dnf install -y samba` côté serveur, puis appel complet `smbclient //<IP_SERVEUR>/partage -U lahigic` |
| `mount.cifs: bad UNC (/<IP_SERVEUR>/partage)` | Un seul `/` au début au lieu de `//` (syntaxe UNC obligatoire) | Corriger en `//<IP_SERVEUR>/partage` |
| `mount error(13): Permission denied` | Mot de passe dans `/etc/samba/credentials-alma` ≠ vrai mot de passe `smbpasswd` (alors que `smbclient` marchait en le tapant) | Mettre le vrai mot de passe Samba dans `credentials-alma` |

---

## 22. iSCSI : stockage bloc distant (target LIO + initiator open-iscsi, CHAP)

2026-12-06 — Mise en place d'un **stockage bloc distant iSCSI** entre un **target** (serveur, `<IP_TARGET>`) et un **initiator** (client Ubuntu, `<IP_INITIATOR>`), avec deux LUN (un `block` sur partition, un `fileio` sur fichier image), authentification **CHAP** et montage persistant. **Pourquoi** : contrairement à NFS/Samba qui partagent des **fichiers**, iSCSI présente un **disque brut** au client (il voit un vrai `/dev/sdX`, le formate et le monte comme un disque local) — c'est le modèle pour bases de données, VM et stockage bloc dédié à **un seul** serveur.

> Valeurs réelles remplacées par des placeholders (`<IP_TARGET>`, `<IP_INITIATOR>`, `<CHAP_PASSWORD>`, `<CHAP_PASSWORD_MUTUEL>`). Les IQN (`iqn.2026-03.lab.storage:…`) sont des exemples de lab : adapter.

### 22.1 Qu'est-ce qu'iSCSI + vocabulaire
**iSCSI** (Internet Small Computer Systems Interface) transporte les commandes **SCSI** (le langage des disques) à travers un réseau **TCP/IP** standard, port **3260/tcp**. Il transforme un serveur Linux en baie de stockage (SAN) sans matériel spécialisé.

| Critère | iSCSI | NFS (section 17) |
|---|---|---|
| Type de partage | **Bloc** (disque brut) | **Fichiers** (répertoire) |
| Ce que voit le client | `/dev/sdX`, un disque | `/mnt/...`, un dossier |
| Filesystem | **Choisi par le client** (ext4, xfs…) | Géré par le serveur |
| Multi-client | **1 seul** client par LUN (sauf FS clusterisé) | Plusieurs simultanés |
| Performance | Excellente (proche du disque local) | Bonne |
| Port | 3260/tcp | 2049/tcp |
| Cas d'usage | BDD, VM, stockage bloc | Partages de fichiers, homes, configs |

Vocabulaire indispensable :
- **Target** : le serveur qui expose les disques. **Initiator** : le client qui s'y connecte.
- **IQN** (iSCSI Qualified Name) : identifiant unique, format `iqn.AAAA-MM.domaine.inversé:identifiant`.
- **TPG** (Target Portal Group) : point d'accès réseau (IP:port).
- **LUN** (Logical Unit Number) : un disque exposé dans un TPG.
- **Backstore** : le stockage physique derrière un LUN (partition, fichier, volume LVM).
- **ACL** : contrôle **quel initiator** accède au target (basé sur son IQN).
- **CHAP** : authentification par identifiant/mot de passe.
- **Portal** : couple IP:port d'écoute du target (défaut `0.0.0.0:3260`).

Architecture du lab (le target expose 2 LUN de natures différentes pour comparer `block` et `fileio`) :
```
┌──────────────────────────┐        TCP/3260        ┌──────────────────────────┐
│   Target iSCSI            │◄──────────────────────►│   Initiator iSCSI         │
│   targetcli-fb (LIO)      │                         │   open-iscsi              │
│   /dev/vdb1 (block)       │ ──── LUN 0 ────►       │   /dev/sda → /mnt/iscsi   │
│   fichier .img (fileio)   │ ──── LUN 1 ────►       │   /dev/sdb → /mnt/file    │
│   IP: <IP_TARGET>         │                         │   IP: <IP_INITIATOR>      │
└──────────────────────────┘                         └──────────────────────────┘
```

### 22.2 Target — installer targetcli et activer le service
On utilise **LIO** (Linux-IO Target), la cible iSCSI **intégrée au noyau**, pilotée par `targetcli`.
```
sudo apt update
sudo apt install targetcli-fb
sudo systemctl enable rtslib-fb-targetctl
```
- `targetcli-fb` (« free branch ») : version maintenue, fournit le shell interactif `targetcli` (backstores, targets, ACL).
- `systemctl enable rtslib-fb-targetctl` : recharge la config iSCSI **au démarrage** (sinon la cible disparaît au reboot).

### 22.3 Préparer le stockage (2 backstores)
Un **backstore** est le support derrière un LUN. Les deux plus courants : `block` (partition/disque/LVM, perf excellente, prod) et `fileio` (fichier image, pratique pour tests).
```
# Backstore block : partitionner le disque supplémentaire
sudo parted /dev/vdb mklabel gpt
sudo parted /dev/vdb mkpart iscsi-lun1 ext4 0% 50%
sudo parted /dev/vdb mkpart iscsi-lun2 ext4 50% 100%

# Backstore fileio : créer un fichier image de 1 Go
sudo mkdir -p /srv/iscsi
sudo dd if=/dev/zero of=/srv/iscsi/lun-file.img bs=1M count=1024
```
- `parted mklabel gpt` : crée une table de partitions GPT. `mkpart` : deux partitions (le type `ext4` ici n'est qu'une étiquette ; le vrai formatage se fera **côté client**, car iSCSI expose du bloc brut).
- `dd ... /dev/zero ... bs=1M count=1024` : alloue un fichier de 1024×1 Mo = 1 Go (voir `dd`, section 18).

### 22.4 Configurer avec `targetcli` (shell interactif)
```
sudo targetcli
```
1) **Backstores** — déclarer les supports physiques :
```
/> cd /backstores/block
/backstores/block> create lun-data /dev/vdb1
/backstores/block> cd /backstores/fileio
/backstores/fileio> create lun-file /srv/iscsi/lun-file.img
```
2) **Target iSCSI** — créer l'identité du serveur (un TPG `tpg1` est créé automatiquement) :
```
/> cd /iscsi
/iscsi> create iqn.2026-03.lab.storage:target01
```
3) **ACL** — autoriser un initiator précis (par son IQN) :
```
/> cd /iscsi/iqn.2026-03.lab.storage:target01/tpg1/acls
/iscsi/.../acls> create iqn.2026-03.lab.storage:client01
```
4) **LUNs** — mapper les backstores au target (numérotés LUN 0, 1… et mappés aux ACL existantes) :
```
/> cd /iscsi/iqn.2026-03.lab.storage:target01/tpg1/luns
/iscsi/.../luns> create /backstores/block/lun-data
/iscsi/.../luns> create /backstores/fileio/lun-file
```
5) **Vérifier et sauvegarder** :
```
/> ls /
/> saveconfig
/> exit
```
- `saveconfig` : écrit la config dans `/etc/rtslib-fb-target/saveconfig.json` (rechargée au boot par `rtslib-fb-targetctl`). **À sauvegarder** pour la reprise après incident.

Vérifier que le target écoute bien sur 3260 :
```
sudo ss -tlnp | grep 3260
# LISTEN 0 256 0.0.0.0:3260 0.0.0.0:*
```
> La ligne ne montre **aucun processus**, même avec `-p` : la cible LIO écoute **depuis le noyau**, pas depuis `targetcli` (qui n'est qu'un outil de config et se ferme à la fin de la session).

### 22.5 Initiator (client) — install, IQN, discovery, login
```
sudo apt update
sudo apt install open-iscsi lsscsi
```
- `open-iscsi` : les outils client (`iscsiadm`, démon `iscsid`). `lsscsi` : lister les périphériques SCSI détectés (optionnel mais pratique).

Définir l'IQN du client — **il doit correspondre exactement à l'ACL** déclarée sur le target :
```
echo "InitiatorName=iqn.2026-03.lab.storage:client01" | sudo tee /etc/iscsi/initiatorname.iscsi
sudo systemctl restart iscsid
```
> Piège : si l'IQN de l'initiator ne correspond à **aucune ACL**, la connexion est refusée avec un message trompeur (`iSCSI login failed due to authorization failure`) qui ne nomme pas la vraie cause.

Découvrir puis se connecter :
```
# Discovery : lister ce que le target expose
sudo iscsiadm -m discovery -t sendtargets -p <IP_TARGET>
#  <IP_TARGET>:3260,1 iqn.2026-03.lab.storage:target01

# Login : ouvrir la session
sudo iscsiadm -m node -T iqn.2026-03.lab.storage:target01 -p <IP_TARGET> --login

# Vérifier la session active
sudo iscsiadm -m session -o show
```
- `-m discovery -t sendtargets -p <IP>` : interroge le portail et mémorise localement les targets trouvés.
- `-m node -T <IQN> -p <IP> --login` : établit la session (le disque apparaît alors côté client).

Vérifier les disques apparus (fabricant `LIO-ORG` = ils viennent bien du target LIO) :
```
lsscsi
# [6:0:0:0] disk LIO-ORG lun-data 4.0 /dev/sda
# [6:0:0:1] disk LIO-ORG lun-file 4.0 /dev/sdb
lsblk /dev/sda /dev/sdb
```

### 22.6 Formater, monter, benchmark
Les LUN sont des **disques bruts** : c'est le **client** qui choisit le filesystem.
```
sudo mkfs.ext4 /dev/sda
sudo mkfs.ext4 /dev/sdb
sudo mkdir -p /mnt/iscsi-data /mnt/iscsi-file
sudo mount /dev/sda /mnt/iscsi-data
sudo mount /dev/sdb /mnt/iscsi-file

echo "Donnees critiques sur iSCSI block" | sudo tee /mnt/iscsi-data/test.txt
cat /mnt/iscsi-data/test.txt

# Benchmark (I/O direct, contourne le cache — cf. section 18)
dd if=/dev/zero of=/mnt/iscsi-data/bench bs=1M count=100 oflag=direct   # écriture
dd if=/mnt/iscsi-data/bench of=/dev/null bs=1M iflag=direct             # lecture
```
> Sur un lab (client et serveur sur le même hôte KVM), iSCSI `block` écrit plus vite que NFS car le client gère **directement** le filesystem, sans la surcharge d'un protocole de fichiers. Les chiffres reflètent surtout la mémoire de l'hôte, pas un vrai réseau.

### 22.7 Persistance : fstab, UUID, reconnexion au boot
```
# /etc/fstab — _netdev = attendre le réseau (donc la session iSCSI) avant de monter
/dev/sda /mnt/iscsi-data ext4 defaults,_netdev 0 0
/dev/sdb /mnt/iscsi-file ext4 defaults,_netdev 0 0
```
> En production, `/dev/sda` peut changer de nom au reboot : monter par **UUID** (`blkid /dev/sda` → `UUID=... /mnt/iscsi-data ext4 defaults,_netdev 0 0`).

Reconnexion automatique de la session au démarrage :
```
sudo iscsiadm -m node -T iqn.2026-03.lab.storage:target01 -p <IP_TARGET> -o update -n node.startup -v automatic
```
- `node.startup = automatic` : l'initiator rouvre la session iSCSI au boot (sinon le montage `_netdev` échoue faute de disque).

### 22.8 Sécuriser avec CHAP
Par défaut, tout initiator connaissant l'IQN et l'IP peut se connecter. **CHAP** ajoute une auth par mot de passe (ce n'est **pas** du chiffrement — isoler le trafic sur un VLAN dédié en plus).

**CHAP unidirectionnel** (le target vérifie l'initiator) — côté target :
```
sudo targetcli
/> cd /iscsi/iqn.2026-03.lab.storage:target01/tpg1
/iscsi/.../tpg1> set attribute authentication=1
/iscsi/.../tpg1> cd acls/iqn.2026-03.lab.storage:client01
/iscsi/.../client01> set auth userid=labuser
/iscsi/.../client01> set auth password=<CHAP_PASSWORD>
/> saveconfig
/> exit
```
> Mot de passe CHAP de **12 à 16 caractères** (exigé par l'initiateur Microsoft ; plus court = refusé). Éviter les caractères interprétés par le shell (`"`, `'`, `\`, et `!` qui déclenche l'expansion d'historique bash).

Côté initiator — se déconnecter, configurer CHAP, se reconnecter :
```
sudo iscsiadm -m node -T iqn.2026-03.lab.storage:target01 -p <IP_TARGET> --logout
sudo iscsiadm -m node -T iqn.2026-03.lab.storage:target01 -p <IP_TARGET> -o update -n node.session.auth.authmethod -v CHAP
sudo iscsiadm -m node -T iqn.2026-03.lab.storage:target01 -p <IP_TARGET> -o update -n node.session.auth.username -v labuser
sudo iscsiadm -m node -T iqn.2026-03.lab.storage:target01 -p <IP_TARGET> -o update -n node.session.auth.password -v <CHAP_PASSWORD>
sudo iscsiadm -m node -T iqn.2026-03.lab.storage:target01 -p <IP_TARGET> --login
```
- `node.session.auth.authmethod = CHAP` active l'auth ; `username`/`password` doivent correspondre au `userid`/`password` du target.

**CHAP mutuel** (le target prouve aussi son identité, anti-usurpation) — côté target :
```
/iscsi/.../client01> set auth mutual_userid=target-srv
/iscsi/.../client01> set auth mutual_password=<CHAP_PASSWORD_MUTUEL>
```
Côté initiator :
```
sudo iscsiadm -m node -T iqn.2026-03.lab.storage:target01 -p <IP_TARGET> -o update -n node.session.auth.username_in -v target-srv
sudo iscsiadm -m node -T iqn.2026-03.lab.storage:target01 -p <IP_TARGET> -o update -n node.session.auth.password_in -v <CHAP_PASSWORD_MUTUEL>
```
- Les clés en `_in` (`username_in`/`password_in`) = les credentials que **le target** doit fournir au client.

### 22.9 Gérer les sessions
```
sudo iscsiadm -m session -o show                     # lister les sessions ouvertes
sudo umount /mnt/iscsi-data /mnt/iscsi-file          # TOUJOURS démonter avant de se déconnecter
sudo iscsiadm -m node -T iqn.2026-03.lab.storage:target01 -p <IP_TARGET> --logout
sudo iscsiadm -m node -T iqn.2026-03.lab.storage:target01 -p <IP_TARGET> -o delete   # oublier le target
sudo targetcli ls /                                  # (côté target) voir la config active
```

### 22.10 Bonnes pratiques en production
- **Réseau dédié / VLAN** pour le trafic iSCSI : évite la congestion, réduit la surface d'attaque (CHAP ≠ chiffrement), permet les **jumbo frames** (MTU 9000).
- **Multipath** (`sudo apt install multipath-tools`) : plusieurs chemins réseau vers le même target → redondance (bascule si un chemin tombe) + agrégation de bande passante.
- **Dimensionnement** (points de départ à mesurer) : réseau **10 Gbps** min pour les BDD, MTU 9000 si supporté, backstore **block** en prod (fileio pour tests), **CHAP toujours activé**, et sauvegarder régulièrement `/etc/rtslib-fb-target/saveconfig.json`.

(voir aussi section 17 NFS, section 20 NFS + Kerberos, section 21 Samba, section 18 `dd`)

---

## 23. udev : nommage des périphériques & règles

**Date :** 2026-12-07

`udev` est le gestionnaire de périphériques de l'espace utilisateur. Quand le noyau détecte un matériel, il émet un **uevent** ; `udevd` applique ses **règles** et peuple `/dev` : il crée le nœud de device (`/dev/sdb`), des **liens symboliques stables**, fixe les permissions/propriétaire et le **contexte SELinux**. Tout est dynamique (branchement à chaud inclus).

### 23.1 Le problème : `/dev/sdX` n'est pas stable

Le nom `sda`/`sdb`/… dépend de **l'ordre d'énumération** au boot (quel contrôleur répond en premier). Ajoute un disque, change un câble/port, et `sdb` peut devenir `sdc`. Monter un FS ou cibler un disque par `/dev/sdb` dans un script, une règle ou `/etc/fstab` est donc **fragile** : au reboot, on peut formater le mauvais disque.

👉 **Règle d'or : cibler par identité stable**, pas par nom cinétique.

### 23.2 Les noms stables (les `DEVLINKS`)

`udev` crée pour chaque device des liens dans `/dev/disk/` :

| Lien | Basé sur | Quand l'utiliser |
|---|---|---|
| `/dev/disk/by-id/…` | **numéro de série** / modèle du disque | le plus stable pour un **disque physique** (fstab, règles) |
| `/dev/disk/by-uuid/…` | **UUID du système de fichiers** | monter une **partition formatée** (le choix standard en fstab) |
| `/dev/disk/by-path/…` | emplacement **physique** (bus PCI/port SATA) | « le disque dans tel port », suit le slot pas le disque |
| `/dev/disk/by-diskseq/…` | numéro de séquence noyau | usage interne, peu pour l'admin |

Exemple lu dans `udevadm info --name=/dev/sdb` :
```
DEVLINKS=/dev/disk/by-id/ata-VBOX_HARDDISK_VBd3e883b8-81be2dc2
         /dev/disk/by-path/pci-0000:00:0d.0-ata-2
         /dev/disk/by-diskseq/4
```
> C'est exactement la raison du `UUID=...` dans les fstab des labs Btrfs/iSCSI (§16, §22) : le montage survit au changement de nom du device.

### 23.3 Inspecter un device : `udevadm info`

```bash
udevadm info --name=/dev/sdb        # propriétés (E: CLÉ=valeur) + DEVLINKS + chemin sysfs
udevadm info --query=property --name=/dev/sdb   # seulement les variables (ID_SERIAL, ID_BUS…)
```
Les lignes `E:` sont les **propriétés** exportées (ex. `ID_SERIAL`, `ID_BUS=ata`, `ID_PART_TABLE_TYPE=gpt`). Ce sont elles que les autres couches (systemd, scripts) consomment.

### 23.4 Remonter la chaîne pour écrire une règle : `--attribute-walk`

```bash
udevadm info --attribute-walk --name=/dev/sdb
```
Affiche le device **et tous ses parents** (ici `sdb` → `target3:0:0` → `host3` → `ata4` → `pci`), avec tous les `ATTR{...}` disponibles. **Pourquoi c'est clé :** une règle udev se compose des attributs **d'un seul device** + ceux d'**un seul parent** (interdit de mélanger plusieurs niveaux de parents dans la même règle).

Règle type — nom fixe + permissions, par numéro de série (dans `/etc/udev/rules.d/99-local.rules`) :
```
SUBSYSTEM=="block", ENV{ID_SERIAL_SHORT}=="VBd3e883b8-81be2dc2", SYMLINK+="mon-disque-data", GROUP="disk", MODE="0660"
```
- `==` = **condition** (matcher) ; `=`/`+=` = **affectation** (ce que la règle fait).
- `SYMLINK+="mon-disque-data"` → crée `/dev/mon-disque-data` qui pointe **toujours** vers ce disque, quel que soit son `sdX`.

### 23.5 Observer les événements en direct : `udevadm monitor`

```bash
udevadm monitor            # Ctrl-C pour quitter
```
Affiche deux flux : `KERNEL` (uevent **brut** émis par le noyau) et `UDEV` (événement **après** application des règles). Indispensable pour voir *ce qui se passe* quand on branche/retire un disque, ou pour déboguer une règle (`--property` pour voir les variables, `--udev`/`--kernel` pour filtrer).

### 23.6 Recharger et rejouer : `control --reload` + `trigger`

Après avoir écrit/modifié une règle :
```bash
sudo udevadm control --reload     # recharge les fichiers de règles en mémoire (sans reboot)
sudo udevadm trigger              # REJOUE les uevents des devices DÉJÀ présents
```
- `--reload` seul ne suffit pas : sans `trigger`, la nouvelle règle ne s'appliquera qu'au **prochain** branchement. `trigger` force sa prise en compte **immédiate** sur l'existant.
- Cibler finement : `sudo udevadm trigger --name-match=sdb` (ne rejoue que ce device).

### 23.7 Le nœud de device vu par `stat`

```bash
stat /dev/sdb
#  fichier spécial de blocs ... Type de périph. : 8,16
#  Accès : (0660/brw-rw----)  UID : root  GID : disk
#  Contexte : system_u:object_r:fixed_disk_device_t:s0
```
- `b` au début = **block device** (vs `c` = caractère, ex. `/dev/tty0`).
- `8,16` = **major 8 / minor 16** : le major identifie le **pilote** (8 = disques SCSI/SATA `sd`), le minor l'**instance** (16 = `sdb`, 0 = `sda`, 32 = `sdc`…).
- `fixed_disk_device_t` = **label SELinux** du nœud : une politique encadre qui peut ouvrir le disque brut. C'est udev (via les règles) qui pose propriétaire/groupe/mode/label.

### 23.8 Inventaire matériel : `lshw`, `lsblk`

```bash
sudo lshw -class disk -class storage     # modèle, série, taille, bus de chaque disque
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,SERIAL   # vue arbre + FS + point de montage
```
`lshw` donne l'inventaire complet (bus PCI/SATA, série) ; `lsblk` est plus lisible au quotidien pour voir **qui est monté où** et le **type de FS**. Utile avant un lab stockage pour repérer les disques **libres** (sans FS ni montage).

(voir aussi section 8 partitionnement/LVM, section 16 Btrfs, section 22 iSCSI)

---

## 24. LLDAP : annuaire LDAP léger (Ubuntu + équivalents AlmaLinux)

**Date :** 2026-12-07
**Guide suivi :** Stéphane Robert — *LLDAP* (lien en Ressources).
**Convention :** chaque étape donne la version **Ubuntu** (celle réalisée) puis l'**équivalent AlmaLinux/RHEL**. Placeholders : `<MOT_DE_PASSE_ADMIN>`, `<JWT_SECRET>`, `<KEY_SEED>`, racine `dc=lab,dc=local`, hôte `ubuntu.lab.local`.

### 24.1 Qu'est-ce que LLDAP + les 3 ports

**LLDAP** (*Light LDAP*) = serveur LDAP **léger** avec **interface Web**, backend **SQLite** par défaut. Pensé pour petites équipes / homelab, là où OpenLDAP ou 389 Directory Server sont trop lourds. Il expose un sous-ensemble du protocole LDAP (suffisant pour l'authentification d'applis : Keycloak, Nextcloud, GitLab…).

| Port | Rôle |
|---|---|
| **3890** | LDAP en clair (bind + recherche) |
| **6360** | LDAPS (LDAP sur TLS) |
| **17170** | interface Web d'administration (`http://<hôte>:17170`) |

Trois **groupes prédéfinis** créés au 1ᵉʳ démarrage : `lldap_admin` (administre tout), `lldap_password_manager` (réinitialise les mots de passe), `lldap_strict_readonly` (lecture seule). Et un utilisateur **`admin`** créé depuis la config.

### 24.2 Prérequis (paquets)

**Ubuntu :**
```bash
sudo apt update && sudo apt install sqlite3 libsqlite3-dev mkcert ldap-utils
```
**AlmaLinux :**
```bash
sudo dnf install sqlite sqlite-devel openldap-clients
# mkcert n'est pas dans les dépôts de base : activer EPEL puis, si absent, installer le binaire
sudo dnf install epel-release nss-tools
# mkcert via binaire officiel si le paquet n'existe pas :
#   curl -L -o mkcert https://dl.filippo.io/mkcert/latest?for=linux/amd64
#   chmod +x mkcert && sudo mv mkcert /usr/local/bin/
```
Équivalences de paquets :

| Rôle | Ubuntu (apt) | AlmaLinux (dnf) |
|---|---|---|
| base SQLite + dev | `sqlite3 libsqlite3-dev` | `sqlite sqlite-devel` |
| client LDAP (`ldapsearch`) | `ldap-utils` | `openldap-clients` |
| CA locale de dev | `mkcert` | `nss-tools` + binaire `mkcert` |

### 24.3 Installer LLDAP (dépôt OBS)

Le guide installe depuis le dépôt **OBS** (openSUSE Build Service) du mainteneur `home:Masgalor:LLDAP`.

**Ubuntu** (clé dans `/etc/apt/keyrings/`, mode `Signed-By` recommandé) :
```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://download.opensuse.org/repositories/home:/Masgalor:/LLDAP/xUbuntu_24.04/Release.key \
  | gpg --dearmor | sudo tee /etc/apt/keyrings/lldap.gpg > /dev/null
sudo tee /etc/apt/sources.list.d/lldap.sources > /dev/null <<'EOF'
Types: deb
URIs: https://download.opensuse.org/repositories/home:/Masgalor:/LLDAP/xUbuntu_24.04/
Suites: /
Signed-By: /etc/apt/keyrings/lldap.gpg
EOF
sudo apt update
apt-cache policy lldap          # vérifier que le Candidate vient bien de download.opensuse.org
sudo apt install lldap
lldap --version
```
> Debian 13 : remplacer `xUbuntu_24.04` par `Debian_13` dans les deux URL.

**AlmaLinux** (dépôt `.repo` + import de clé RPM) :
```bash
# Choisir le "target" qui correspond à ta version sur la page du projet OBS
# (ex. AlmaLinux_9 / RHEL_9 / CentOS_9). On illustre avec <TARGET>.
sudo tee /etc/yum.repos.d/lldap.repo > /dev/null <<'EOF'
[home_Masgalor_LLDAP]
name=LLDAP (OBS home:Masgalor)
baseurl=https://download.opensuse.org/repositories/home:/Masgalor:/LLDAP/<TARGET>/
enabled=1
gpgcheck=1
gpgkey=https://download.opensuse.org/repositories/home:/Masgalor:/LLDAP/<TARGET>/repodata/repomd.xml.key
EOF
sudo dnf makecache
sudo dnf install lldap
lldap --version
```
> ⚠️ **À vérifier** : le `<TARGET>` RHEL-like exact dépend de ce qu'OBS publie — consulter la page du projet (lien Ressources) et reprendre l'URL affichée. Ne pas inventer l'URL : si le target n'existe pas, installer le **binaire** depuis les *releases* GitHub de nitnelave/lldap et créer l'unité systemd à la main.

L'installation crée l'utilisateur système **`lldap`** et le dossier **`/etc/lldap/`** (config `lldap_config.toml`) — identique sur les deux distros.

### 24.4 Certificats TLS pour LDAPS (port 6360)

Génération avec **mkcert** (CA de développement locale, sinon un vrai certificat en prod).

**Ubuntu ET AlmaLinux** (identique) :
```bash
cd ~
mkcert -install                                      # installe la CA locale dans le magasin
mkcert 'ubuntu.lab.local' localhost 127.0.0.1 ::1    # → ubuntu.lab.local+3.pem et +3-key.pem
```
Mise en place des fichiers (c'est ce que tu as fait) :
```bash
sudo mkdir -p /etc/lldap/certs
sudo mv ~/ubuntu.lab.local+3-key.pem /etc/lldap/certs/lldap.key
sudo mv ~/ubuntu.lab.local+3.pem     /etc/lldap/certs/lldap.pem
sudo chown -R lldap:lldap /etc/lldap/certs
sudo chmod 640 /etc/lldap/certs/lldap.key            # bonne pratique : clé privée NON lisible par tous
```
- `+3` = mkcert a signé **4 noms** (le FQDN + 3 SAN : localhost, 127.0.0.1, ::1). Le nom utilisé par le client doit figurer dans le certificat, sinon la validation TLS échoue.
- Le guide ne met **pas** de `chmod` sur la clé ; on l'ajoute (`640`, groupe `lldap`) → **moindre privilège** sur un secret privé.
- **AlmaLinux (SELinux)** : les certs dans `/etc/lldap/certs` doivent avoir un contexte lisible par le service. Si LLDAP ne lit pas sa clé en *Enforcing*, vérifier/rétablir :
  ```bash
  ls -Z /etc/lldap/certs
  sudo restorecon -Rv /etc/lldap/certs
  ```
> LDAPS (6360) **validé de bout en bout** en §25 (client SSSD AlmaLinux) : il faut, côté client, truster la CA mkcert et se connecter par le **nom** inscrit dans le cert (pas l'IP).

### 24.5 Configurer `lldap_config.toml`

Fichier `/etc/lldap/lldap_config.toml` (format TOML), **identique sur les deux distros**. Clés essentielles :

```toml
ldap_host = "0.0.0.0"
ldap_port = 3890
http_host = "0.0.0.0"
http_port = 17170
http_url  = "http://ubuntu.lab.local"

ldap_base_dn   = "dc=lab,dc=local"
ldap_user_dn   = "admin"
ldap_user_email = "admin@example.com"
ldap_user_pass = "<MOT_DE_PASSE_ADMIN>"        # >= 8 car. ; utilisé SEULEMENT à la 1re création

jwt_secret = "<JWT_SECRET>"                     # secret aléatoire pour les sessions
key_seed   = "<KEY_SEED>"                       # >= 12 car. ; dérive la clé de chiffrement
key_file   = ""                                 # vide OBLIGATOIRE si key_seed est défini

database_url = "sqlite:///var/lib/lldap/users.db?mode=rwc"

[ldaps_options]
enabled   = true
port      = 6360
cert_file = "/etc/lldap/certs/lldap.pem"
key_file  = "/etc/lldap/certs/lldap.key"
```

Points à comprendre (et le *pourquoi*) :
- `ldap_base_dn` = **racine de l'annuaire** (arbitraire mais à **réutiliser à l'identique** dans toutes les intégrations). L'admin devient `uid=admin,ou=people,dc=lab,dc=local`.
- `ldap_user_pass` / `ldap_user_email` ne servent **qu'à la création initiale** : les changer ensuite dans le fichier n'a aucun effet (le mot de passe se gère via l'interface Web). Pour forcer un reset : `force_ldap_user_pass_reset = true` (ou `"always"`).
- `jwt_secret` : à générer, **jamais** en clair dans un dépôt Git → le passer par variable d'environnement `LLDAP_JWT_SECRET` (ou `..._FILE`). Le changer **invalide toutes les sessions**. Générer :
  ```bash
  LC_ALL=C tr -dc 'A-Za-z0-9' </dev/urandom | head -c 32; echo
  ```
- `key_seed` vs `key_file` : LLDAP dérive sa clé **soit** d'un `key_seed` (recommandé par le guide) **soit** d'un `key_file`. ⚠️ **Le piège vu dans tes logs** :
  > `WARNING: A key_seed was given, we will ignore the key_file ... Set key_file to an empty string to silence this message.`
  → quand on utilise `key_seed`, il **faut** mettre `key_file = ""` pour supprimer l'avertissement.
- `database_url` : `?mode=rwc` = **r**ead/**w**rite/**c**reate → crée `users.db` au 1ᵉʳ lancement. PostgreSQL/MySQL possibles en remplacement.
- Secrets par **variable d'environnement** (prod) : `LLDAP_LDAP_USER_PASS`, `LLDAP_JWT_SECRET`, `LLDAP_KEY_SEED`, etc. (double underscore pour les sections : `LLDAP_LDAPS_OPTIONS__PORT`).

### 24.6 Démarrer le service (systemd — identique)

```bash
sudo systemctl enable lldap --now
sudo systemctl status lldap
journalctl -u lldap
```
Au 1ᵉʳ démarrage, les logs montrent la séquence normale : *Upgrading DB schema* (migrations SQLite v1→v11), création des 3 groupes (`lldap_admin`, `lldap_password_manager`, `lldap_strict_readonly`), création de l'utilisateur `admin`, puis l'écoute sur les 3 ports.

### 24.7 Pare-feu

**Ubuntu (ufw)** :
```bash
sudo ufw allow 17170/tcp       # interface Web
sudo ufw allow 6360/tcp        # LDAPS
# 3890 (clair) : ne l'ouvrir que si un client distant en a besoin
```
**AlmaLinux (firewalld)** :
```bash
sudo firewall-cmd --permanent --add-port=17170/tcp
sudo firewall-cmd --permanent --add-port=6360/tcp
sudo firewall-cmd --reload
```
> **SELinux (AlmaLinux)** : LLDAP écoute sur des ports **non standards** (3890/6360/17170). Si le service est confiné et que le bind est refusé en *Enforcing*, autoriser les ports (type `ldap_port_t` pour le LDAP) :
> ```bash
> sudo semanage port -a -t ldap_port_t -p tcp 3890
> sudo semanage port -a -t ldap_port_t -p tcp 6360
> ```
> (le port Web 17170 relève de `http_port_t` si confiné). À n'appliquer que si un déni SELinux apparaît dans `ausearch -m avc -ts recent`.

### 24.8 Valider

Écoute (identique) :
```bash
sudo ss -tulnp | grep lldap        # LISTEN sur 3890, 6360, 17170 (processus lldap)
```
Interface Web : `http://ubuntu.lab.local:17170` → login `admin` / `<MOT_DE_PASSE_ADMIN>`.

Bind + recherche LDAP (`ldapsearch`, fourni par `ldap-utils`/`openldap-clients`) :
```bash
ldapsearch -H ldap://localhost:3890 \
  -D "uid=admin,ou=people,dc=lab,dc=local" \
  -W \
  -b "dc=lab,dc=local" "(objectClass=*)"
```
- `-D` = **bind DN** (qui s'authentifie), `-b` = **base de recherche**, `-H` = URI du serveur.
- ⚠️ **`-w <pass>` en clair** apparaît dans l'historique shell et dans `ps` → préférer **`-W`** (demande interactive) ou `-y fichier_mot_de_passe`.
- Résultat attendu : l'entrée `admin` (classes `inetOrgPerson`, `posixAccount`, `mailAccount`, `person`) + les 3 groupes sous `ou=groups`. `result: 0 Success` = bind OK.

### 24.9 Préparer LLDAP pour des clients POSIX (SSSD) — via l'UI web

Tout se fait dans l'interface web (`http://ubuntu.lab.local:17170`, connecté en `admin`). **Point clé découvert à l'usage :** par défaut **LLDAP n'expose pas** les numéros Linux `uidNumber`/`gidNumber` — il faut **créer ces attributs dans le schéma**, sinon un client SSSD ne peut attribuer aucune identité POSIX (`getent` vide ; voir §25).

**a) Ajouter les attributs POSIX au schéma**
- `User schema` → `+ Add attribute` :
  - `uidNumber` — type **Integer** — *Visible to users* ✅ (indispensable pour que le compte de service en lecture seule puisse le lire) — *Editable by users* ❌ (un user ne doit pas changer son UID) → Submit ;
  - idem `gidNumber` (toujours dans **User schema**).
- `Group schema` → `+ Add attribute` : `gidNumber` — type **Integer** — *Visible* ✅ — *Editable* ❌ → Submit.

**b) Compte de service en lecture seule `svc_sssd`** (ne **jamais** mettre `admin` dans un `sssd.conf`) :
- `Users` → `+ Create a user` : User ID `svc_sssd`, email → Submit.
- Sur sa fiche : `Change password` (secret dédié) ; *Group memberships* → ajouter **uniquement** `lldap_strict_readonly` (**surtout pas** `lldap_admin`).

**c) Groupe `equipe` + utilisateur `alice`** :
- `Groups` → `+ Create a group` : `equipe` → Submit ; sur sa fiche : `Gidnumber` = `5000` → Save.
- `Users` → `+ Create a user` : `alice` → Submit ; sur sa fiche : `Uidnumber` = `5001`, `Gidnumber` = `5000` → Save ; `Change password` ; *Group memberships* → **`equipe`** (pas `lldap_strict_readonly`).

**Vérifier que les numéros sont bien exposés côté LDAP** (avec le compte de service) :
```bash
ldapsearch -x -H ldaps://ubuntu.lab.local:6360 -D "uid=svc_sssd,ou=people,dc=lab,dc=local" -W \
  -b "dc=lab,dc=local" "(uid=alice)" uid uidNumber gidNumber
# → doit renvoyer  uidNumber: 5001  et  gidNumber: 5000
```

> **Intégration** : LLDAP publie ses groupes en `groupOfUniqueNames` (`uniqueMember`) **et** `groupOfNames` (`member`) → vérifier quel attribut l'appli cliente (SSSD, Keycloak…) interroge.

### 24.10 Rappel sécurité (à ne pas pousser en Git)

`ldap_user_pass`, `jwt_secret`, `key_seed`, la clé privée `lldap.key` et la base `users.db` sont des **secrets** : variables d'environnement ou fichiers `*_FILE` hors dépôt. Les valeurs d'exemple du guide (`changeme`, `RanD0m STR1ng`) ne sont **pas** sûres hors lab.

(voir aussi section 20 NFS + Kerberos — autre brique « identité » ; section 1 clés/TLS)

---

## 25. SSSD : authentifier des utilisateurs Linux sur LLDAP en LDAPS (client AlmaLinux)

**Date :** 2026-12-08  ·  **Statut : fonctionnel de bout en bout** (`getent`, `id`, `su - alice` OK).
**Guide suivi :** Stéphane Robert — *Authentifier avec LDAP et SSSD* (adapté à LLDAP + LDAPS).
**Architecture du lab :**
- Serveur annuaire **LLDAP** : `ubuntu.lab.local` (`<IP_LLDAP>`) — Ubuntu 24.04 (monté en §24).
- Client **SSSD** : `rhel.lab.local` (`<IP_CLIENT>`) — AlmaLinux 10 (SSSD 2.13).
- **Authentification via LDAPS (port 6360)** : SSSD 2.13 **refuse le bind en clair** → TLS obligatoire (c'est la clé de ce lab).

Placeholders : `<IP_LLDAP>`, `<IP_CLIENT>`, racine `dc=lab,dc=local`, secrets en `<...>`. Équivalent **Ubuntu/Debian** donné à chaque étape.

### 25.1 Rôle de SSSD + la chaîne d'identité

**SSSD** (*System Security Services Daemon*) est le démon qui connecte un hôte Linux à un annuaire (LDAP, Active Directory, Kerberos/IPA) pour **l'identité** (qui est l'utilisateur, son UID/GID/home/shell) **et l'authentification** (vérifier le mot de passe). Il met en **cache** (connexions hors-ligne possibles).

La chaîne quand on tape `getent passwd alice` ou qu'on se connecte :
```
commande → NSS (/etc/nsswitch.conf) ──► sss ──► SSSD ──► LDAP (LLDAP)
login     → PAM (pam_sss)            ──────────────────►
```
- **NSS** = résolution d'identité (lister/trouver un compte). Il faut `sss` sur les lignes `passwd`/`group`/`shadow`.
- **PAM** = authentification (valider le mot de passe au login). Il faut le module `pam_sss`.
- Sur RHEL, **`authselect`** câble NSS **et** PAM d'un coup ; sur Debian/Ubuntu c'est **`pam-auth-update`** (+ `libnss-sss` qui gère nsswitch).

### 25.2 Installer les paquets

> **Prérequis côté LLDAP** : les attributs POSIX `uidNumber`/`gidNumber` doivent exister et un compte de service `svc_sssd` (lecture seule) doit être créé — **voir §24.9**. Sans ça, aucune résolution possible.

**AlmaLinux/RHEL** (réalisé) :
```bash
sudo dnf install -y sssd sssd-ldap sssd-tools oddjob-mkhomedir openldap-clients
```
- `sssd-ldap` = backend LDAP ; `oddjob-mkhomedir` = création du `/home` au 1ᵉʳ login ; `sssd-tools` = **`sssctl`** (diagnostic) — ⚠️ pas inclus dans `sssd-common`, d'où le `command not found` au début avant de l'installer (`sss_cache`, lui, est dans `sssd-common`) ; `openldap-clients` = **`ldapsearch`/`ldapwhoami`** (tests).

**Ubuntu/Debian** :
```bash
sudo apt install sssd sssd-ldap libnss-sss libpam-sss oddjob-mkhomedir ldap-utils
```
- `libnss-sss` + `libpam-sss` = les modules NSS et PAM (sous RHEL ils sont tirés par `sssd`) ; `ldap-utils` = `ldapsearch`/`ldapwhoami`.

### 25.3 Faire confiance au certificat, résoudre le nom, tester LDAPS

SSSD 2.13 **refuse** d'envoyer le mot de passe du compte de service sur `ldap://` non chiffré → le back-end tombe *offline* (symptôme : `getent` vide, `sssd_be ... Backend is offline` dans le journal). On passe donc par **LDAPS (6360)**. Le certificat LLDAP (mkcert, §24.4) couvre le **nom** `ubuntu.lab.local`, **pas** l'IP → on se connecte **par le nom**.

**1. Résoudre le nom** (si pas de DNS), sur le client :
```bash
echo "<IP_LLDAP> ubuntu.lab.local" | sudo tee -a /etc/hosts
```
**2. Importer la CA racine mkcert.** Sur le serveur Ubuntu, `mkcert -CAROOT` donne le dossier contenant `rootCA.pem` ; le transférer sur le client (`scp`), puis l'ajouter au magasin de confiance :
```bash
# AlmaLinux/RHEL  (la commande update-ca-trust est RHEL-only)
sudo cp rootCA.pem /etc/pki/ca-trust/source/anchors/lldap-mkcert-ca.crt
sudo update-ca-trust
# Ubuntu/Debian (si le client est Debian) :
#   sudo cp rootCA.pem /usr/local/share/ca-certificates/lldap-mkcert-ca.crt && sudo update-ca-certificates
```
**3. Tester la liaison chiffrée AVANT de toucher à SSSD** (test décisif : il isole TLS + CA + nom d'hôte) :
```bash
ldapwhoami -x -H ldaps://ubuntu.lab.local:6360 -D "uid=alice,ou=people,dc=lab,dc=local" -W
# → attendu :  Result: Success (0)   +   dn:uid=alice,ou=people,dc=lab,dc=local
```
Si ce test passe, SSSD passera aussi. S'il échoue : cert non trusté (CA), mauvais nom (IP au lieu du FQDN), ou pare-feu 6360 fermé côté serveur.

### 25.4 Écrire `/etc/sssd/sssd.conf` (LDAPS)

Fichier commun aux deux distros (le *pourquoi* de chaque clé est en §25.6) :
```ini
[sssd]
services = nss, pam
domains = LAB

[domain/LAB]
id_provider   = ldap
auth_provider = ldap
ldap_uri         = ldaps://ubuntu.lab.local:6360
ldap_search_base = dc=lab,dc=local

ldap_default_bind_dn = uid=svc_sssd,ou=people,dc=lab,dc=local
ldap_default_authtok = <MOT_DE_PASSE_SVC_SSSD>

ldap_id_mapping        = false
ldap_user_object_class = person
ldap_user_name         = uid
ldap_user_uuid         = entryuuid
ldap_group_object_class = groupOfUniqueNames
ldap_group_name         = cn
ldap_group_uuid         = entryuuid

override_homedir  = /home/%u
default_shell     = /bin/bash
cache_credentials = true
enumerate         = true
```
Permissions **obligatoires** (SSSD refuse de démarrer sinon) + vérif :
```bash
sudo chmod 600 /etc/sssd/sssd.conf
sudo chown root:root /etc/sssd/sssd.conf
sudo sssctl config-check
```
> **Piège `config_file_version`** : sur SSSD 2.13 (el10), `config_file_version = 2` dans `[sssd]` est **refusé** par `sssctl config-check` (`Attribute 'config_file_version' is not allowed`). Le laisser **absent** (SSSD démarre sans).

### 25.5 Câbler NSS + PAM, et le `/home` auto

**AlmaLinux/RHEL** (une commande pour NSS **et** PAM) :
```bash
sudo authselect select sssd with-mkhomedir --force
sudo systemctl enable --now oddjobd      # requis par with-mkhomedir
sudo systemctl enable --now sssd
```
- `authselect` réécrit `/etc/nsswitch.conf` (lien vers `/etc/authselect/nsswitch.conf`) en ajoutant `sss`, et active `pam_sss` + `pam_oddjob_mkhomedir`. Ne **pas** éditer `nsswitch.conf` à la main (il est régénéré).

**Ubuntu/Debian** :
```bash
sudo pam-auth-update --enable mkhomedir --enable sss
sudo systemctl enable --now sssd
```
- `libnss-sss` ajoute déjà `sss` aux lignes `passwd`/`group`/`shadow` de `/etc/nsswitch.conf` ; `pam-auth-update` branche `pam_sss` + `pam_mkhomedir`. (C'est la commande `pam-auth-update` que tu as tapée par réflexe sur RHEL → `command not found` : elle est **Debian-only**.)

Vérifier NSS dans les deux cas :
```bash
grep -E '^(passwd|group|shadow):' /etc/nsswitch.conf    # doit contenir "sss"
```

### 25.6 Les directives spécifiques LLDAP (et le *pourquoi*)

Le guide (annuaire OpenLDAP classique) se contente des valeurs par défaut. **LLDAP diffère** → d'où les clés ajoutées :

| Directive | Valeur LLDAP | Pourquoi |
|---|---|---|
| `ldap_uri` | `ldaps://ubuntu.lab.local:6360` | SSSD 2.13 refuse le bind en clair → **LDAPS obligatoire**, par **nom** (le cert ne couvre pas l'IP). |
| `ldap_id_mapping` | **`false`** | `true` = mapping **AD** par `objectSID` ; LLDAP n'a pas de SID → **aucun UID attribué, l'utilisateur ne remonte pas**. LLDAP expose des `uidNumber`/`gidNumber` POSIX (créés en §24.9) → on les lit (`false`). |
| `ldap_group_object_class` | `groupOfUniqueNames` | LLDAP publie ses groupes en `groupOfUniqueNames` (voir §24.9), pas en `posixGroup`/`groupOfNames` par défaut. |
| `ldap_user_object_class` | `person` | classe présente sur les comptes LLDAP. |
| `ldap_user_uuid` / `ldap_group_uuid` | `entryuuid` | LLDAP fournit `entryUUID` comme identifiant stable. |
| `ldap_default_bind_dn` / `ldap_default_authtok` | `uid=svc_sssd,…` / `<pass>` | LLDAP n'autorise pas le bind anonyme → **compte de service dédié en lecture seule** (pas `admin`). |

### 25.7 Valider

```bash
sudo sssctl config-check          # 0 issue attendu
getent passwd alice               # alice:*:5001:5000::/home/alice:/bin/bash
getent group equipe               # equipe:*:5000:
id alice                          # uid=5001(alice) gid=5000(equipe) groupes=5000(equipe)
su - alice                        # crée /home/alice (mkhomedir) + shell → [alice@rhel ~]$
```
Après **tout** changement de conf, vider le cache (sinon SSSD sert l'ancienne réponse) :
```bash
sudo sss_cache -E && sudo systemctl restart sssd
```

### 25.8 Journal des 6 blocages rencontrés (et résolus)

1. **Pare-feu UFW (Ubuntu) — `Can't contact LDAP server`** : `3890/tcp` et `6360/tcp` fermés par défaut → `sudo ufw allow 3890/tcp` et `sudo ufw allow 6360/tcp` sur le serveur.
2. **Droits du compte de service — `0` résultat dans `ldapsearch`** : `lldap_strict_readonly` avait été mis sur `alice` au lieu de `svc_sssd` → retiré d'`alice`, attribué **uniquement** à `svc_sssd`.
3. **Attributs POSIX absents — `getent passwd alice` vide** : LLDAP n'expose pas `uidNumber`/`gidNumber` par défaut, et `ldap_id_mapping = true` attendait un SID Windows → **créer** `uidNumber`(5001)/`gidNumber`(5000) dans User/Group schema (§24.9) **et** passer `ldap_id_mapping = false`.
4. **SELinux, port non standard — `connect failed: Permission non accordée`** : SELinux confine `sssd_t` aux ports LDAP connus → autoriser le port (voir §25.9).
5. **`STARTTLS` sur 3890 échoue / clair refusé (SSSD 2.13)** — `Backend is offline` : bascule définitive vers `ldaps://ubuntu.lab.local:6360` après import de `rootCA.pem` dans `/etc/pki/ca-trust/source/anchors/` + `update-ca-trust` (§25.3). **C'est le blocage central.**
6. **SSH par mot de passe refusé — `Permission denied (publickey)`** : `PasswordAuthentication no` est actif sur AlmaLinux → on **ne touche pas** à la conf SSH (durcissement légitime) ; on valide PAM + `mkhomedir` via **`su - alice`** à la place.

### 25.9 Sécurité / production (et SELinux)

- **SELinux (AlmaLinux)** : si un déni apparaît (`connect failed` ; vérifier `sudo ausearch -m avc -ts recent`), autoriser le port LDAPS pour `sssd_t` :
  ```bash
  sudo semanage port -a -t ldap_port_t -p tcp 6360
  ```
- **Compte de bind en lecture seule** : `svc_sssd` membre de `lldap_strict_readonly`, **jamais** `admin`.
- **Restreindre l'accès** : `access_provider = ldap` + `ldap_access_filter = memberOf=cn=equipe,ou=groups,dc=lab,dc=local` pour n'autoriser qu'un groupe.
- **Secrets hors Git** : `sssd.conf` contient `ldap_default_authtok` → `chmod 600` + `chown root:root`, **jamais** versionné. Le `rootCA.pem` est public (pas secret), mais **la clé privée** du serveur reste sur LLDAP (§24.4).

(voir aussi section 24 LLDAP — le serveur ; section 20 NFS + Kerberos — authentification forte ; section 4 utilisateurs/groupes)

---

## 26. SELinux : durcissement (contextes, booléens, ports, dépannage)

**Date :** 2026-12-09  ·  **Guide suivi :** Stéphane Robert — *Durcissement SELinux* (+ man RHEL).
Consolide les gestes SELinux déjà croisés : `restorecon` sur les certs LLDAP (§24.4) et `semanage port … 6360` côté SSSD (§25.9).

### 26.1 MAC vs DAC : pourquoi SELinux

- **DAC** (*Discretionary Access Control*) = les permissions Unix classiques (`rwx`, propriétaire/groupe). Un processus hérite des droits de l'utilisateur qui le lance → si un service compromis tourne en root, il peut **tout** faire.
- **MAC** (*Mandatory Access Control*) = SELinux, intégré au noyau. **Chaque** processus et **chaque** fichier porte une **étiquette** ; une **politique** décide de ce qui est permis — **même pour root**. SELinux agit comme un « garde du corps » : un serveur web peut lire ses pages mais **pas** `/etc/shadow`, même si les permissions Unix l'autorisaient.
- SELinux **s'ajoute** au DAC (il ne le remplace pas) : une action doit passer **les deux**. Défense en profondeur.

### 26.2 Les 3 modes

| Mode | Comportement | Voir / activer |
|---|---|---|
| **Enforcing** | applique **et** journalise les refus | `getenforce` → `Enforcing` ; `sudo setenforce 1` |
| **Permissive** | **journalise sans bloquer** (idéal pour diagnostiquer) | `sudo setenforce 0` ; `getenforce` → `Permissive` |
| **Disabled** | ni contrôle ni journal — **à proscrire** | voir piège ci-dessous |

- `setenforce` = **temporaire** (perdu au reboot). Pour **persister** : `/etc/selinux/config` → `SELINUX=enforcing` (pas d'espace autour du `=`, sinon la ligne est ignorée) + `SELINUXTYPE=targeted`.
- État complet : `sestatus`.
- ⚠️ **Piège RHEL 9/10** : `SELINUX=disabled` dans ce fichier **ne désactive plus** vraiment SELinux (il démarre actif mais sans politique). Pour réellement désactiver (déconseillé) : `sudo grubby --update-kernel ALL --args selinux=0`.
- ⚠️ Repasser de **disabled → enforcing** exige un **relabel complet** : `sudo touch /.autorelabel && sudo reboot`.
- **Bonne pratique** : en cas de blocage, **passer en permissive**, analyser les logs, corriger proprement, **puis** revenir en enforcing. Ne **jamais** désactiver SELinux pour « régler » un souci.

### 26.3 Anatomie d'un contexte

Format : **`utilisateur:rôle:type:niveau`** — ex. `system_u:object_r:httpd_sys_content_t:s0`.

| Champ | Exemple | Rôle |
|---|---|---|
| utilisateur SELinux | `system_u`, `unconfined_u` | ≠ l'utilisateur Unix |
| rôle | `object_r` (fichiers), `system_r` (process) | RBAC |
| **type** | `httpd_sys_content_t`, `httpd_t` | **le champ qui compte** (*type enforcement*) |
| niveau | `s0` | surtout en MLS |

Le cœur de la politique *targeted* = le **type** : un process de type `httpd_t` peut lire les fichiers `httpd_sys_content_t`, **pas** `user_home_t`. Voir les contextes :
```bash
ls -Z /var/www/html        # contexte des fichiers
ps -eZ | grep httpd        # contexte des processus
id -Z                      # contexte de ma session
```

### 26.4 Étiqueter des fichiers : `chcon` vs `semanage fcontext`

- **`chcon` = temporaire** (pour tester) :
  ```bash
  sudo chcon -t httpd_sys_content_t /opt/site/index.html
  ```
  ⚠️ **Piège** : `chcon` n'écrit **pas** dans la base des contextes → au prochain `restorecon` ou relabel, le changement **saute**.
- **`semanage fcontext` = persistant** (la bonne méthode) : on **déclare la règle**, puis `restorecon` l'applique :
  ```bash
  sudo semanage fcontext -a -t httpd_sys_content_t "/opt/site(/.*)?"
  sudo restorecon -Rv /opt/site
  ```
- **`restorecon`** remet le contexte **défini par la politique** (`-R` récursif, `-v` verbeux). C'est ce qu'on a fait sur `/etc/lldap/certs` en §24.4.
- **`matchpathcon /opt/site`** affiche le contexte **attendu** pour un chemin.
> Piège de chemin : un dossier créé sous `/opt` prend `usr_t` (pas `default_t`) ; `default_t` ne vise que les chemins qu'**aucune** règle ne couvre.

### 26.5 Booléens : activer un comportement sans écrire de politique

Les **booléens** = interrupteurs prédéfinis de la politique (ex. « le serveur web a-t-il le droit de sortir sur le réseau ? »).
```bash
getsebool -a                                   # lister tous les booléens
getsebool httpd_can_network_connect            # voir un booléen
sudo setsebool -P httpd_can_network_connect on # l'activer DURABLEMENT (-P = persistant)
```
⚠️ Sans `-P`, le changement est perdu au reboot. Exemples utiles : `httpd_can_network_connect`, `samba_export_all_ro`, `nfs_export_all_rw`.

### 26.6 Ports : autoriser un service sur un port non standard

SELinux étiquette aussi les **ports**. Un service confiné ne peut écouter que sur les ports de **son type**. (C'est exactement le blocage SSSD/LDAPS de §25.9.)
```bash
semanage port -l | grep ldap          # voir les ports d'un type
sudo semanage port -a -t ldap_port_t -p tcp 6360   # AJOUTER un port à un type
sudo semanage port -m -t http_port_t -p tcp 8080   # MODIFIER (port deja attribue a un autre type)
```
- `http_port_t` couvre par défaut 80, 443, 8008, 8009, 8443… ; 8080 appartient à `http_cache_port_t` → d'où le `-m` pour le réattribuer.
- ⚠️ **Piège** : `semanage port -a` sur un port **déjà défini** ne renvoie **plus** d'erreur (il bascule en *modify* : `Port tcp/… already defined, modifying instead`, code 0). **Vérifier avec `semanage port -l` avant** d'écrire.

### 26.7 Dépannage (la vraie compétence SELinux)

1. **Repérer le refus (AVC)** dans le journal d'audit :
   ```bash
   sudo ausearch -m avc --success no                     # tous les refus
   sudo grep 'avc:  denied' /var/log/audit/audit.log | tail
   ```
   Un AVC type : `avc: denied { read } ... comm="httpd" ... tcontext=...:user_home_t:s0 tclass=file`.
   > ⚠️ `ausearch -m avc -ts recent` peut dire `<no matches>` alors que les refus **sont** dans le fichier ; et `dmesg | grep denied` ne montre **rien** quand `auditd` tourne → se fier à `audit.log`.
2. **Comprendre la cause** et voir si un **booléen** suffit :
   ```bash
   sudo ausearch -m avc --success no | audit2why
   ```
3. **Dernier recours** — générer un module de politique sur-mesure (après avoir tenté `restorecon`, `semanage fcontext`, les booléens) :
   ```bash
   sudo ausearch -m avc --success no | audit2allow -M mon_module
   sudo semodule -i mon_module.pp
   ```
   ⚠️ **Lire le `.te` généré avant de l'installer** : un module trop large peut ouvrir l'accès à des types système (`etc_t`, `usr_t`) et **annuler** le bénéfice de SELinux.
- **Paquets** : `semanage`, `audit2allow`, `audit2why` viennent de **`policycoreutils-python-utils`** (pas dans le groupe *Core* → `sudo dnf install policycoreutils-python-utils`). `sealert` vient de `setroubleshoot-server` (absent d'une install minimale).

### 26.8 Politiques, relabel, bonnes pratiques

- **Types de politique** : **`targeted`** (défaut RHEL/Rocky/Alma — seules certaines applis sont confinées : httpd, sshd, postgresql…) vs **`mls`** (niveaux/catégories, très haute sécurité).
- **Relabel complet** du système : `sudo touch /.autorelabel && sudo reboot` (réapplique tous les contextes au prochain boot).
- **Recommandation ANSSI (R46)** : garder SELinux **activé en `targeted`** — ne pas le désactiver pour contourner un problème.
- **Mémo des pièges** : `chcon` ne survit pas au relabel (préférer `semanage fcontext`+`restorecon`) ; `SELINUX=disabled` inopérant sur RHEL 9/10 ; `semanage port -a` ne signale plus les doublons ; ne pas se fier à `dmesg` avec `auditd` ; ne jamais installer un module `audit2allow` sans l'avoir lu.

(voir aussi section 24.4/25.9 — SELinux en pratique (certs, ports) ; section 5 pare-feu ; section 21 Samba — contexte `samba_share_t`)

---

## 27. Durcissement du noyau avec `sysctl` (réseau, noyau, fichiers)

**Date :** 2026-12-10  ·  **Guide suivi :** Stéphane Robert — *Durcissement sysctl*.

`sysctl` lit/écrit les **paramètres du noyau** exposés sous `/proc/sys/…`. `sysctl -n net.ipv4.ip_forward` et `cat /proc/sys/net/ipv4/ip_forward` lisent **la même valeur**. Un fichier `*.conf` dans `/etc/sysctl.d/` applique un jeu de réglages **au boot** = durcissement persistant (CIS / recommandations ANSSI).

### 27.1 Les commandes

```bash
sysctl -n net.ipv4.ip_forward              # LIRE une valeur
sudo sysctl -w net.ipv4.ip_forward=0       # écrire (RUNTIME seulement, perdu au reboot)
sudo sysctl -p /etc/sysctl.d/99-hardening.conf   # appliquer UN fichier
sudo sysctl --system                       # appliquer TOUS les fichiers, dans l'ordre de precedence (= boot)
```
Persistance = déposer le `.conf` dans `/etc/sysctl.d/` (il sera rechargé à chaque démarrage).

### 27.2 ⚠️ L'ordre des fichiers gagne (piège vécu)

Les fichiers de `/etc/sysctl.d/` sont appliqués **par ordre de nom**, et **le dernier qui écrit une clé gagne**. Exemple réel : `99-hardening.conf` (**h**) est appliqué **avant** `99-ip-forward.conf` (**i**). Si le hardening met `net.ipv4.ip_forward = 0` mais que `99-ip-forward.conf` le remet à `1`, **la valeur finale est `1`** (vérifier avec `sysctl -n net.ipv4.ip_forward` après `sysctl --system`).
> **Règle** : pour qu'un réglage « gagne », son fichier doit trier **après** les autres (ex. `99-zz-hardening.conf`), ou il faut **supprimer la ligne concurrente**. `sysctl -p <un fichier>` ne reflète pas la précédence du boot — toujours valider avec `sysctl --system` puis `sysctl -n <clé>`.

### 27.3 Réseau — anti-spoofing / anti-MITM / anti-DoS

| Clé | Valeur durcie | Rôle |
|---|---|---|
| `net.ipv4.conf.all.rp_filter` | `1` | *reverse path filtering* : jette les paquets dont l'IP source ne colle pas à la route → **anti-spoofing** |
| `net.ipv4.conf.all.accept_redirects` / `secure_redirects` | `0` | ignore les **redirections ICMP** (détournement de routage → MITM) |
| `net.ipv4.conf.all.send_redirects` | `0` | n'en émet pas (pertinent seulement si routeur) |
| `net.ipv4.conf.all.accept_source_route` | `0` | refuse le *source routing* (contourne le filtrage) |
| `net.ipv4.conf.all.log_martians` | `1` | journalise les paquets « martiens » (source impossible) → détection |
| `net.ipv4.icmp_echo_ignore_broadcasts` | `1` | ignore les ping broadcast → **anti-amplification (Smurf)** |
| `net.ipv4.icmp_ignore_bogus_error_responses` | `1` | ignore les réponses ICMP d'erreur malformées |
| `net.ipv4.tcp_syncookies` | `1` | **SYN cookies** → résiste au SYN flood |
| `net.ipv4.tcp_rfc1337` | `1` | protège contre le *TIME_WAIT assassination* |
| `net.ipv6.conf.all.accept_ra` | `0` | n'accepte pas les *Router Advertisements* IPv6 (routeur pirate) |
| `net.ipv4.ip_forward` | `0` | la machine ne **route pas** entre interfaces (sauf routeur/NAT voulu) |

### 27.4 Noyau — anti-exploitation

| Clé | Valeur | Rôle |
|---|---|---|
| `kernel.kptr_restrict` | `2` | masque les adresses noyau dans `/proc` → casse les exploits |
| `kernel.dmesg_restrict` | `1` | seul root lit `dmesg` (fuite d'infos noyau) |
| `kernel.randomize_va_space` | `2` | **ASLR complet** (randomise la mémoire) |
| `kernel.yama.ptrace_scope` | `1` | limite `ptrace` → un process ne peut plus inspecter/injecter dans un autre (vol de secrets en mémoire) |
| `kernel.unprivileged_bpf_disabled` | `2` | bloque l'eBPF non privilégié |
| `net.core.bpf_jit_harden` | `2` | durcit le JIT eBPF (surface d'escalade) |
| `kernel.kexec_load_disabled` | `1` | interdit de charger un autre noyau à chaud (anti-rootkit / bypass Secure Boot) |

> **Observer `kptr_restrict` en action** : `head -2 /proc/kallsyms` liste des symboles noyau avec leurs adresses. Avec `=2`, les adresses sont **masquées à `0000000000000000`** (root compris) → pas de fuite exploitable (protège le KASLR). `=1` masque pour les non-root seulement ; `=0` montre les vraies adresses.

### 27.5 Fichiers — attaques par liens / fuites

| Clé | Valeur | Rôle |
|---|---|---|
| `fs.protected_hardlinks` / `protected_symlinks` | `1` | bloque les attaques par liens dans `/tmp` (piéger un process privilégié) |
| `fs.protected_fifos` / `protected_regular` | `2` | idem pour FIFO / fichiers dans les dossiers *world-writable* (sticky) |
| `fs.suid_dumpable` | `0` | pas de core dump pour les binaires SUID (sinon fuite de secrets mémoire) |

### 27.6 Vérifier avant/après + le renvoi capstone

```bash
for k in net.ipv4.ip_forward net.ipv4.conf.all.rp_filter kernel.kptr_restrict \
         kernel.yama.ptrace_scope net.ipv4.tcp_syncookies ; do
  printf '%s = %s\n' "$k" "$(sysctl -n "$k")"
done
```
> **→ Renvoi projet capstone DevSecOps** : ce `99-hardening.conf` est typiquement **déployé par Ansible** (rôle « durcissement noyau », avec `sysctl --system` en *handler*) — à présenter comme *« kernel hardening CIS en IaC »*. Attention en conteneur/routeur/NAT : `ip_forward=0` **casse** le routage → le piloter par hôte.

(voir aussi section 5 pare-feu/nftables ; section 4.7 montages durcis ; section 26 SELinux — autres briques du durcissement système)

---

## 28. NAT et port forwarding avec `nftables`

**Date :** 2026-12-10  ·  **Guide suivi :** Stéphane Robert — *NAT & port forwarding*.
Prolonge §5.6 (nftables = le moteur sous les frontends). Placeholders : LAN `10.0.0.0/24`, interface WAN `<WAN_IF>` (ex. `eth0`), hôte interne `10.0.0.2`, passerelle `<IP_PASSERELLE>`.

### 28.1 Les notions

Le **NAT** (*Network Address Translation*) réécrit adresses/ports au passage d'une **passerelle**. Le noyau suit chaque connexion (**conntrack**) pour réécrire aussi le **retour**.

| Terme | Sens | Chaîne / hook |
|---|---|---|
| **SNAT / MASQUERADE** | réécrit l'**adresse source** pour **sortir** (partager une connexion) | `postrouting` |
| **DNAT** | réécrit l'**adresse destination** pour **faire entrer** vers un service interne | `prerouting` |
| **port forwarding** | un **DNAT** qui expose un service interne sur un port public | `prerouting` |

> **MASQUERADE vs SNAT** : `masquerade` prend automatiquement l'IP de l'interface de sortie (idéal si l'IP WAN est **dynamique**) ; `snat to <ip>` est un poil plus efficace si l'IP est **fixe**.

### 28.2 Prérequis : activer le routage

Une passerelle **doit router** entre ses interfaces :
```bash
sudo sysctl -w net.ipv4.ip_forward=1                               # runtime
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-routeur.conf   # persistant
sudo sysctl --system
ip -o -4 route show default        # trouver l'interface WAN (après "dev")
```
> ⚠️ **Tension avec le durcissement §27** : le hardening met `ip_forward=0`. Sur une **passerelle/routeur/NAT**, il faut `=1` → la valeur dépend du **rôle** de la machine. (Et attention à la précédence des fichiers `sysctl.d`, §27.2 : ici `99-routeur.conf` doit gagner.)

### 28.3 MASQUERADE (partager une connexion sortante)

```bash
sudo nft add table ip nat
sudo nft add chain ip nat postrouting '{ type nat hook postrouting priority 100 ; }'
sudo nft add rule  ip nat postrouting ip saddr 10.0.0.0/24 oifname "<WAN_IF>" masquerade
```
Les machines du LAN `10.0.0.0/24` sortent désormais **avec l'IP de la passerelle**.

### 28.4 DNAT / port forwarding (exposer un service interne)

Rediriger le port public `8080` de la passerelle vers `10.0.0.2:80` :
```bash
sudo nft add chain ip nat prerouting '{ type nat hook prerouting priority -100 ; }'
sudo nft add rule  ip nat prerouting iifname "<WAN_IF>" tcp dport 8080 dnat to 10.0.0.2:80
sudo nft list table ip nat        # vérifier (priorités affichées : srcnat / dstnat)
```

### 28.5 Tester

```bash
# depuis l'hôte interne (la sortie NAT marche) :
curl -sS -o /dev/null -w "HTTP %{http_code}\n" http://1.1.1.1      # attendu : HTTP 301
# depuis un client externe (le port forwarding marche) :
curl http://<IP_PASSERELLE>:8080/
# voir les traductions suivies :
sudo conntrack -L | grep 10.0.0.2       # (paquet conntrack-tools)
```

### 28.6 Rendre les règles persistantes

`nft` en ligne de commande est **volatile** (perdu au reboot). On fige le ruleset dans le fichier lu par le service :
```bash
# Debian/Ubuntu : /etc/nftables.conf
{ echo 'flush ruleset'; sudo nft list ruleset; } | sudo tee /etc/nftables.conf
# RHEL/AlmaLinux : /etc/sysconfig/nftables.conf
{ echo 'flush ruleset'; sudo nft list ruleset; } | sudo tee /etc/sysconfig/nftables.conf
sudo systemctl enable --now nftables
```
> ⚠️ Sans `flush ruleset` en tête, recharger **duplique** les règles (`masquerade` passe de 1 à 2…). `nft list ruleset` exporte **aussi** les règles de firewalld/Docker si présents → voir §5.6 (ne pas mélanger frontends et nft direct). `systemctl cat nftables` montre quel fichier est lu.

### 28.7 Pièges & sécurité

- **Le DNAT ne filtre rien.** Prévoir une **chaîne `forward` (table filter)** qui n'accepte que les flux voulus + `ct state established,related`, politique `drop` par défaut, sinon tout traverse.
- **Restreindre la source** d'un port forwarding : `iifname "<WAN_IF>" ip saddr <réseau_de_confiance> tcp dport 8080 dnat to …`.
- **Piège n°1** : l'hôte interne (`10.0.0.2`) doit avoir **la passerelle comme route par défaut**, sinon le paquet de retour **contourne** la traduction → pas de réponse.
- **Dépannage express** : routage KO → `ip_forward=1` ; masquerade sans effet → vérifier `oifname` via `ip route show default` ; DNAT sans réponse → route par défaut de l'hôte interne ; marche puis coupe → autoriser `established,related` dans `forward` ; règles perdues au reboot → bon fichier + `flush ruleset` + service `nftables` ; en cas de doute → `conntrack -L`.

(voir aussi section 5.6 nftables/Netfilter ; section 6 redirection de port VirtualBox (NAT) ; section 27.2 précédence sysctl pour `ip_forward`)

---

## 29. Mettre un service en production : **tout doit revenir au reboot** (checklist)

**Date :** 2026-12-14. Synthèse d'un capstone RHCSA (servir une appli sur un port, sous compte dédié, SELinux enforcing, sauvegarde planifiée). **Le principe** : une mise en production se juge sur **ce qui revient tout seul après un redémarrage**. Un service qui marche « maintenant » mais pas après reboot **n'est pas** en production.

### 29.1 Les 4 omissions classiques (invisibles sauf au reboot)

| Omission | Symptôme au reboot | Ce qu'il fallait faire |
|---|---|---|
| montage absent de `/etc/fstab` | le contenu a disparu | ligne fstab **par UUID** (+ `nofail`) |
| service jamais `enabled` | le service ne démarre pas | `systemctl enable --now <svc>` |
| règle pare-feu sans `--permanent` | le port est refermé | `firewall-cmd --permanent … && --reload` |
| étiquette SELinux posée avec `chcon` | `bind`/accès refusé | `semanage fcontext … && restorecon` (§26) |

### 29.2 Le 5ᵉ piège : l'**ordre de démarrage** (service avant son volume)

Un service dont le contenu vit sur un volume monté peut démarrer **avant** que ce volume soit monté → `WorkingDirectory` ou fichiers introuvables → échec → le client obtient **000**. `nofail` **n'aide pas** ici (il concerne le boot, pas l'ordre des units).
➡️ Dans l'unité `[Unit]` :
```ini
RequiresMountsFor=/srv/<app>
```
systemd monte alors le volume **avant** de lancer le service. (Alternative explicite : `After=srv-<app>.mount`.)

### 29.3 La checklist complète

| Brique | Commande de contrôle | Doit afficher |
|---|---|---|
| **Montage** persistant | `findmnt /srv/<app>` ; `mount -a` | monté ; aucune erreur |
| fstab par UUID | `grep <app> /etc/fstab` | `UUID=… /srv/<app> xfs defaults,nofail…` |
| **Service** sous compte dédié | `systemctl show <svc> -p User` ; `ps -o user= -p $(systemctl show -p MainPID --value <svc>)` | le compte de service (pas `root`) |
| compte de service correct | `getent passwd <svc>` | UID système, shell `/usr/sbin/nologin` |
| service persistant | `systemctl is-enabled <svc>` ; `is-active` | `enabled` ; `active` |
| écoute réseau | `ss -tlnp \| grep <port>` | `0.0.0.0:<port>` (pas `127.0.0.1`) |
| ordre vs montage | `systemctl show <svc> -p After -p RequiresMountsFor` | contient `/srv/<app>` |
| **Timer** (sauvegarde) | `systemctl is-enabled <svc>.timer` ; `list-timers` | `enabled` + prochain/dernier déclenchement |
| a déjà produit une archive | `systemctl start <svc>.service` ; `ls -lh <dossier_archive>` | une archive existe |
| **Pare-feu** permanent | `firewall-cmd --list-ports` | `<port>/tcp` |
| **SELinux** durable | `getenforce` ; `semanage port -l \| grep <port>` ; `ls -Z /srv/<app>` | `Enforcing` ; port étiqueté ; contexte attendu |
| **Journal** persistant | `ls -d /var/log/journal` | existe (sinon journald = mémoire, perdu au reboot) |

### 29.4 La seule vraie validation

```bash
sudo reboot
# puis, depuis le CLIENT, re-tester le service réel :
curl -s -o /dev/null -w "HTTP %{http_code}\n" http://<serveur>:<port>/
```
Si la page revient **sans intervention**, les 5 briques (montage, service, ordre, pare-feu, SELinux) sont bonnes. Sinon → `systemctl --failed`, `journalctl -u <svc> -b`, `findmnt`, `getenforce`.

### 29.5 Deux pièges d'écriture de fichiers (vécus — coûtent cher)

- **`ExecStart` d'un script → `status=203/EXEC` « Exec format error ».** Le script n'a **pas de shebang**. systemd l'exécute par `execve()`, qui exige une 1ʳᵉ ligne `#!/bin/bash` ; lancé à la main par bash ça « marche » (bash devine) mais **systemd échoue**. → toujours `#!/bin/bash` en 1ʳᵉ ligne + `chmod +x` ; contrôler `head -1 <script>`.
- **Unit corrompu par un copier-coller.** Un heredoc (`tee << 'EOF'`) collé dans un SSH qui rame arrive **entrelacé** → lignes fusionnées (`User=cotisationy=/srv/...`). Conséquences silencieuses : `User=` cassé → le service retombe **sous root** ; `ExecStart` cassé → service `inactive` au boot. → préférer **`sudoedit`** à un heredoc collé, et **toujours relire l'unité** avec `systemctl cat <svc>` + `systemctl show <svc> -p User` **avant** de conclure.

> Autres pièges du capstone : `python3 -m http.server` **sans port = 8000** (voir §1.6) ; `sshd_config.d` = **1ʳᵉ valeur gagne** (§1.6) vs `sysctl.d` = **dernier fichier gagne** (§27.2) ; port 8080 non standard ⇒ `semanage port` obligatoire sous SELinux (§26).

(voir aussi section 26 SELinux ; section 1.6 durcir sshd ; section 27 sysctl — autres briques d'une mise en production durcie)

---

<!-- Ajouter les nouvelles entrées au-dessus de cette ligne, en suivant le même format. -->

## Ressources

Documentations officielles des sujets OS/Linux de ce fichier (plus le guide de Stéphane Robert,
signalé à part). URL vérifiées lors de la rédaction de chaque section.

### Install non interactive (autoinstall / preseed / Kickstart / cloud-init)
- Ubuntu autoinstall — référence — https://canonical-subiquity.readthedocs-hosted.com/en/latest/reference/autoinstall-reference.html
- Debian preseed — guide officiel — https://www.debian.org/releases/stable/amd64/apb.en.html
- Kickstart (RHEL) — documentation Red Hat — https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/automatically_installing_rhel/index
- cloud-init — documentation — https://cloudinit.readthedocs.io/

### Vagrant
- Vagrant — documentation officielle — https://developer.hashicorp.com/vagrant/docs
- Vagrant — introduction / premiers pas — https://developer.hashicorp.com/vagrant/tutorials/getting-started
- Vagrant Cloud (catalogue de boxes) — https://portal.cloud.hashicorp.com/vagrant/discover

### Clé USB bootable
- Rufus (graveur d'ISO, Windows) — https://rufus.ie/
- Debian — préparer une clé USB d'installation — https://www.debian.org/releases/stable/amd64/ch04s03.en.html

### RHEL & rebuilds (AlmaLinux, Rocky)
- AlmaLinux — site officiel — https://almalinux.org/
- Rocky Linux — site officiel — https://rockylinux.org/
- Red Hat — à propos de RHEL — https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux

### Systèmes de fichiers
- Choisir un système de fichiers (Stéphane Robert) — https://www.stephane-robert.info/docs/admin-serveurs/linux/stockage/choisir-systeme-fichiers/
- Docker — storage drivers (overlay2) — https://docs.docker.com/engine/storage/drivers/overlayfs-driver/
- OverlayFS — doc noyau Linux — https://docs.kernel.org/filesystems/overlayfs.html
- Btrfs — documentation — https://btrfs.readthedocs.io/
- OpenZFS — https://openzfs.github.io/openzfs-docs/

### Partitionnement & LVM
- LVM — documentation Red Hat (gestion du stockage) — https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_logical_volumes/index
- Debian — partitionnement de l'installateur — https://www.debian.org/releases/stable/amd64/apcs04.en.html
- Ubuntu — autoinstall (installation automatisée) — https://canonical-subiquity.readthedocs-hosted.com/en/latest/reference/autoinstall-reference.html
- cloud-init — documentation officielle — https://cloudinit.readthedocs.io/

### Pare-feu (ufw / firewalld / nftables)
- ufw (manuel Ubuntu) — https://manpages.ubuntu.com/manpages/noble/en/man8/ufw.8.html
- UFW — doc communautaire Ubuntu — https://help.ubuntu.com/community/UFW
- firewalld (équivalent Red Hat) — https://firewalld.org/documentation/
- nftables — wiki officiel — https://wiki.nftables.org/
- nft (manuel) — https://man7.org/linux/man-pages/man8/nft.8.html
- Netfilter — projet — https://www.netfilter.org/
- Stéphane Robert — NAT & port forwarding (guide suivi §28) — https://www.stephane-robert.info/docs/securiser/reseaux/nat-port-forwarding/
- nftables — wiki : Performing Network Address Translation (NAT) — https://wiki.nftables.org/wiki-nftables/index.php/Performing_Network_Address_Translation_(NAT)
- conntrack-tools — https://conntrack-tools.netfilter.org/

### Durcissement noyau (sysctl)
- Stéphane Robert — Durcissement sysctl (guide suivi) — https://www.stephane-robert.info/docs/securiser/durcissement/sysctl/
- sysctl (manuel) — https://man7.org/linux/man-pages/man8/sysctl.8.html
- sysctl.d (précédence des fichiers) — https://man7.org/linux/man-pages/man5/sysctl.d.5.html
- Kernel — paramètres réseau (`ip-sysctl`) — https://docs.kernel.org/networking/ip-sysctl.html
- ANSSI — recommandations de configuration d'un système GNU/Linux — https://cyber.gouv.fr/publications/recommandations-de-securite-relatives-un-systeme-gnulinux

### systemd, utilisateurs & permissions
- systemctl (manuel) — https://www.freedesktop.org/software/systemd/man/latest/systemctl.html
- journalctl (manuel) — https://www.freedesktop.org/software/systemd/man/latest/journalctl.html
- systemd.service (unités de service) — https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html
- useradd (manuel) — https://man7.org/linux/man-pages/man8/useradd.8.html
- usermod (manuel) — https://man7.org/linux/man-pages/man8/usermod.8.html
- Docker : le groupe docker = accès root (post-install) — https://docs.docker.com/engine/install/linux-postinstall/
- Activer systemd dans WSL — https://learn.microsoft.com/windows/wsl/systemd
- login.defs (`USERGROUPS_ENAB`, groupe privé) — https://man7.org/linux/man-pages/man5/login.defs.5.html
- setfacl (manuel) — https://man7.org/linux/man-pages/man1/setfacl.1.html
- getfacl (manuel) — https://man7.org/linux/man-pages/man1/getfacl.1.html
- acl (format des ACL POSIX) — https://man7.org/linux/man-pages/man5/acl.5.html
- Red Hat — contrôle d'accès via ACL — https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_file_systems/assembly_controlling-access-to-files-with-acls_managing-file-systems

### udev (nommage des périphériques & règles)
- udevadm (manuel) — https://man7.org/linux/man-pages/man8/udevadm.8.html
- udev (manuel, syntaxe des règles) — https://man7.org/linux/man-pages/man7/udev.7.html
- Red Hat — gestion des périphériques avec udev — https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/monitoring_and_managing_system_status_and_performance/index
- lshw — https://ezix.org/project/wiki/HardwareLiSter
- lsblk (manuel) — https://man7.org/linux/man-pages/man8/lsblk.8.html

### LLDAP (annuaire LDAP léger)
- Stéphane Robert — LLDAP (guide suivi) — https://www.stephane-robert.info/docs/services/identite/lldap/
- LLDAP (projet officiel, nitnelave) — https://github.com/lldap/lldap
- LLDAP — exemple de configuration commentée — https://github.com/lldap/lldap/blob/main/lldap_config.docker_template.toml
- Dépôt OBS (paquets, home:Masgalor:LLDAP) — https://software.opensuse.org/download/package?package=lldap&project=home%3AMasgalor%3ALLDAP
- mkcert (CA de développement locale) — https://github.com/FiloSottile/mkcert
- ldapsearch (manuel) — https://man7.org/linux/man-pages/man1/ldapsearch.1.html

### SELinux
- Stéphane Robert — Durcissement SELinux (guide suivi) — https://www.stephane-robert.info/docs/securiser/durcissement/selinux/
- Red Hat — Using SELinux — https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/index
- SELinux Project — wiki — https://github.com/SELinuxProject/selinux/wiki
- semanage (manuel) — https://man7.org/linux/man-pages/man8/semanage.8.html
- audit2allow (manuel) — https://man7.org/linux/man-pages/man1/audit2allow.1.html

### SSSD (client LDAP)
- Stéphane Robert — Authentifier avec LDAP et SSSD (guide suivi) — https://www.stephane-robert.info/docs/admin-serveurs/linux/securiser/authentifier-ldap-sssd/
- SSSD — documentation officielle — https://sssd.io/docs/users/index.html
- sssd-ldap (manuel, directives) — https://www.mankier.com/5/sssd-ldap
- Red Hat — configurer l'authentification avec SSSD — https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_authentication_and_authorization_in_rhel/index
- authselect (profils NSS/PAM) — https://github.com/authselect/authselect

### NFS (exports, idmapd, Swarm/K8s)
- Guide suivi — NFS (Stéphane Robert, non officiel) — https://www.stephane-robert.info/docs/services/stockage/nfs/
- `exports(5)` (options `rw`/`ro`, `root_squash`, `subtree_check`, `fsid`, `crossmnt`) — https://man7.org/linux/man-pages/man5/exports.5.html
- `exportfs(8)` (`-r`, `-a`, `-v`) — https://man7.org/linux/man-pages/man8/exportfs.8.html
- `nfs(5)` (options de montage client, `nfsvers`) — https://man7.org/linux/man-pages/man5/nfs.5.html
- `idmapd.conf(5)` (`Domain`, `Nobody-User/Group`) — https://man7.org/linux/man-pages/man5/idmapd.conf.5.html
- `nfsidmap(8)` (lire le domaine NFSv4 effectif) — https://man7.org/linux/man-pages/man8/nfsidmap.8.html
- Red Hat — déployer NFS — https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_networking/deploying-an-nfs-server_configuring-and-managing-networking
- `docker volume create` (options NFS) — https://docs.docker.com/reference/cli/docker/volume/create/
- Kubernetes — volume NFS — https://kubernetes.io/docs/concepts/storage/volumes/#nfs
- Kubernetes CSI NFS driver — https://github.com/kubernetes-csi/csi-driver-nfs
- Azure Files — https://learn.microsoft.com/azure/storage/files/storage-files-introduction

### Samba (SMB3, partage de fichiers)
- Samba — documentation officielle (wiki) — https://wiki.samba.org/index.php/Main_Page
- `smb.conf(5)` (`server min protocol`, `smb encrypt`, `server signing`, `restrict anonymous`, `valid users`) — https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html
- `smbpasswd(8)` (base tdbsam, `-a`/`-e`) — https://www.samba.org/samba/docs/current/man-html/smbpasswd.8.html
- `smbclient(1)` (client, `-L`, `-U`, `-N`) — https://www.samba.org/samba/docs/current/man-html/smbclient.1.html
- `testparm(1)` (valider `smb.conf`) — https://www.samba.org/samba/docs/current/man-html/testparm.1.html
- `mount.cifs(8)` (montage client, `vers=`, `credentials=`) — https://man7.org/linux/man-pages/man8/mount.cifs.8.html
- Red Hat — Network File Services (Samba) — https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_using_network_file_services/index
- Ubuntu Server — Samba file server — https://ubuntu.com/server/docs/samba-file-server

### iSCSI (stockage bloc distant)
- Guide suivi — iSCSI (Stéphane Robert, non officiel) — https://www.stephane-robert.info/docs/services/stockage/iscsi/
- open-iscsi (initiator, `iscsiadm`, `iscsid`) — https://github.com/open-iscsi/open-iscsi
- targetcli-fb (target LIO, backstores/ACL/LUN) — https://github.com/open-iscsi/targetcli-fb
- `iscsiadm(8)` (discovery, login, `node.startup`, `node.session.auth.*`) — https://man7.org/linux/man-pages/man8/iscsiadm.8.html
- `targetcli(8)` — https://man7.org/linux/man-pages/man8/targetcli.8.html
- Red Hat — Getting started with iSCSI (target & initiator) — https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_storage_devices/getting-started-with-iscsi_managing-storage-devices

### Kerberos (KDC, principals, keytab, NFS sec=krb5p)
- MIT Kerberos — Installing the KDC (krb5.conf, kdc.conf, `kdb5_util create -s`, `kadmin.local`, `ktadd`) — https://web.mit.edu/kerberos/krb5-latest/doc/admin/install_kdc.html
- MIT Kerberos — krb5.conf — https://web.mit.edu/kerberos/krb5-latest/doc/admin/conf_files/krb5_conf.html
- MIT Kerberos — kdc.conf — https://web.mit.edu/kerberos/krb5-latest/doc/admin/conf_files/kdc_conf.html
- MIT Kerberos — kadm5.acl (syntaxe ACL) — https://web.mit.edu/kerberos/krb5-latest/doc/admin/conf_files/kadm5_acl.html
- Ubuntu Server — Install a Kerberos server — https://ubuntu.com/server/docs/how-to/kerberos/install-a-kerberos-server/
- Ubuntu Server — NFS + Kerberos (client, `host/`/`nfs/`, `sec=krb5p`, `rpc-gssd`) — https://ubuntu.com/server/docs/how-to/networking/install-nfs/
- Red Hat RHEL 10 — Deploying an NFS server — https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_and_using_network_file_services/deploying-an-nfs-server
- Red Hat RHEL 10 — Securing the NFS service — https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/securing_networks/securing-the-nfs-service
- `nfs.conf(5)` / tuning — options de montage (`rsize`, `wsize`, `nconnect`) — https://man7.org/linux/man-pages/man5/nfs.5.html
- `dd(1)` — https://man7.org/linux/man-pages/man1/dd.1.html
- `null(4)` / `zero` (fichiers spéciaux `/dev/null`, `/dev/zero`) — https://man7.org/linux/man-pages/man4/null.4.html
- `sysctl` réseau noyau (`net.core.rmem_max`, `wmem_max`) — https://docs.kernel.org/admin-guide/sysctl/net.html

### Encodage & représentation des données
- ASCII (norme, table 7 bits) — https://www.rfc-editor.org/rfc/rfc20
- UTF-8 (RFC 3629) — https://www.rfc-editor.org/rfc/rfc3629
- Unicode (consortium) — https://home.unicode.org/
- Codage de Huffman / compression (gzip, RFC 1951 DEFLATE) — https://www.rfc-editor.org/rfc/rfc1951
