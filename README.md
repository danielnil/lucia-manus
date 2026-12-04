# En helt vanlig dag – interaktivt manus

Interaktivt manus for julebordsketsjen. Fortelleren blar, og alle andre skjermer følger med live. Ingen innlogging trengs.

## Bruk
- Åpne siden, velg **Min rolle** for å få dine replikker markert.
- Fortelleren trykker **Jeg er forteller** og blar med **Neste** / mellomrom / piltaster.
- **Rediger** endrer manus, rollenavn og lyder for alle.
- PING bruker Teams-plinget i `sounds/teams-ping.mp3` som standard. En egen lyd kan lastes opp under Rediger → Lyd.

## Oppsett av synkronisering (Firebase, gratis)
1. Gå til https://console.firebase.google.com og lag et nytt prosjekt (Google Analytics trengs ikke).
2. **Build → Firestore Database → Create database**, velg region `eur3` eller `europe-west1`, start i *production mode*.
3. Under **Rules**, lim inn innholdet i [`firestore.rules`](firestore.rules) og trykk **Publish**.
4. **Prosjektinnstillinger (tannhjulet) → Dine apper → Web (`</>`)**, registrer en app (ingen hosting), og kopier `firebaseConfig`.
5. Lim verdiene inn i [`config.js`](config.js) og push.

Uten oppsett vises manuset, men skjermene synkroniseres ikke.

Merk: alle som har lenken kan styre og redigere. Del den bare med de som er med.
