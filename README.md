[_english version below_](https://github.com/pemarsnv/be-rzo/edit/main/README.md#be-rzo--english-version-)
# be-rzo - version française 🇫🇷

Ce projet a été fait dans le cadre du Bureau d'Etudes de Réseau des 3MIC-IR de l'INSA Toulouse.
L’objectif de ce BE est la conception et le développement d'un protocole de transport dénommé **MIC-TCP**, visant à transporter un flux de messages textuels ou vidéo en temps réel. 

### Qu'est-ce-que MIC-TCP ? 🌐

MIC-TCP s’appuie sur UDP et ajoute des **numéros de séquence**, des **accusés de réception** et des **retransmissions**.

## Versions implémentées 🔖

Nous avons implémenté 4 versions différentes du protocole, toutes venant ajouter progressivement à la qualité de service du protocole. 

### V1: transfert de données simples

Envoi et réception de messages sur UDP sans garantie de fiabilité.

### V2: transfert fiable

Ajout du mécanisme **Stop-and-Wait** : l’émetteur attend un accusé de réception avant de poursuivre et retransmet le paquet si le délai d’attente expire. Les numéros de séquence permettent au récepteur de reconnaître les doublons.

### V3: fiabilité partielle

Ajout d’un **taux de pertes admissible** fixe au mécanisme Stop-and-Wait. L’émetteur s’appuie sur ce seuil pour décider s’il doit retransmettre un paquet.

### V4.1: établissement de connexion et négociation de taux de perte

Ajout d’un échange **SYN → SYN-ACK → ACK**. Le client et le serveur échangent leurs taux de pertes admissibles lors de l’établissement de la connexion.

### Comment exécuter MIC-TCP ? ▶️

#### Comment lancer le logiciel ? 
Sous Linux, compilez le projet avec GCC et GNU Make depuis la racine du dépôt.

```sh
make
```

Dans un premier terminal, lancez le récepteur.

```sh
./tsock_texte -p 5000
```

Dans un deuxième terminal, lancez l’émetteur.

```sh
./tsock_texte -s 127.0.0.1 5000
```

#### Comment utiliser le logiciel ?
- Saisissez une ligne de texte dans le terminal de l’émetteur et appuyez sur **Entrée** pour l’envoyer.
- Utilisez le même port dans les deux commandes.
- Appuyez sur **Ctrl+D** pour fermer l’émetteur et sur **Ctrl+C** pour arrêter le récepteur.

## Problèmes rencontrés ⚠️

- Notre protocole ne fonctionne pas avec la transmission vidéo, uniquement avec la transmission textuelle.
- La v4.1 peut souffrir de problèmes de réception du PDU SYN_ACK lors de la phase de synchronisation, si vous encontrez ce problème, il faudra relancer le protocole.

# be-rzo — English version 🇬🇧

We built this project as part of the 3MIC-IR networking lab at INSA Toulouse.  
The goal was to design and implement **MIC-TCP**, a transport protocol for streaming text messages or video in real time.

### What is MIC-TCP? 🌐

MIC-TCP runs over UDP and adds **sequence numbers**, **acknowledgements**, and **retransmissions**.

## Implemented versions 🔖

We implemented four versions of the protocol. Each version added new features to improve the quality of service.

### V1 — Basic data transfer

Send and receive messages over UDP with no delivery guarantee.

### V2 — Reliable data transfer

Add **Stop-and-Wait**. The sender waits for an acknowledgement before continuing and retransmits the packet if the wait times out. Sequence numbers let the receiver identify duplicate packets.

### V3 — Partial reliability

Add a fixed **acceptable packet loss rate** to Stop-and-Wait. The sender uses this threshold to decide whether to retransmit a packet.

### V4.1 — Connection setup and packet loss negotiation

Add a **SYN → SYN-ACK → ACK** handshake. The client and server exchange their acceptable packet loss rates when establishing the connection.

### How to run MIC-TCP ▶️

#### How to start the demo

On Linux, build the project with GCC and GNU Make from the repository root.

```sh
make
```

In the first terminal, start the receiver.

```sh
./tsock_texte -p 5000
```

In the second terminal, start the sender.

```sh
./tsock_texte -s 127.0.0.1 5000
```

#### How to use the demo

- Type a line of text in the sender terminal and press **Enter** to send it.
- Use the same port in both commands.
- Press **Ctrl+D** to close the sender and **Ctrl+C** to stop the receiver.

## Known issues ⚠️

- The current implementation supports text transmission only. Video transmission over MIC-TCP is still unsupported.
- In v4.1, the sender may fail to receive the **SYN-ACK** packet during connection setup. If the connection stalls, restart the sender and receiver.
