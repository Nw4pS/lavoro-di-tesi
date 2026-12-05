---
title: Argomenti
id: 33c37ae9257c41499a7475238e2f94ab
---
# cos'è PAKE
PAKE (Password-Authenticated Key Exchange) è un protocollo per lo scambio di chiavi in maniera sicura atto a contrastare attacchi man-in-the-middle tramite una password stabilita a priori.
Un esempio di PAKE è EKE [fonte](https://eprint.iacr.org/2025/237), PAKE è nell' UC-framework
# come funziona un normale key exchange
# definizioni
- **standard security notion**: definisce la sicurezza di un protocollo tramite l'idea di attaccanti contro difensori.
	- l'attaccante ha determinate abilità e prova ad arrivare al goal
	- il protocollo è considerato sicuro se l'attaccante non riesce ad arrivare al goal senza utilizzare la negligenza del difensore
- **Universal Composability (UC)**: è un security model che permette la descrizione e dimostrazione della sicurezza per un elevato numero di protocolli, offrendo forti garanzie sulla loro sicurezza. fonte [Diving Deep Into UC: Uncovering and Resolving
Issues in Universal Composability](https://eprint.iacr.org/2025/934.pdf)
# cose da cercare
- cos'è la Diffie-Hellman assumption

