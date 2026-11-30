# Moderationsleitfaden – „Follow the token“

Dauer: ca. 10–15 Minuten · Demo: https://larswillrich.github.io/follow-the-token/ · Steuerung: **→ / Enter** weiter, **←** zurück, **Space** = Autoplay, **Home** = Neustart, Deep-Link `#step-N`

## Zwei Modi

- **Simple** (Standard): Alltagsanalogie – Token = Ausweis, Entra = Ausweisstelle, Gateway = Empfang, Audience = die Tür, die ein Ausweis öffnet. Ideal für Business-Publikum. Mit „Die Idee in 30 Sekunden“ beginnen.
- **Expert** (Umschalter oben oder `?mode=expert`): Protokolldetails, Token-Requests, JWT-Decoder, Field notes – für Architekt:innen und Entwickler:innen.
- Tipp: im Simple-Modus durchgehen, bei Rückfragen live auf Expert umschalten – der aktuelle Schritt bleibt erhalten.

## Einstieg (1 Min.)

- Maya fragt: *„Welcher Vormittag ist nächste Woche frei – unter Berücksichtigung der Firmenfeiertage?“*
- Eine Frage, aber **zwei Arten von Berechtigung**: ihr persönlicher Kalender (nur in ihrem Namen) und die Feiertagsliste (geteilte Firmendaten, Zugriff durch den Agenten selbst).
- Leitfrage für jeden Pfeil: **Wer ruft auf, in wessen Namen, für welche API – und wer entscheidet, ob der Aufruf erlaubt ist?**
- Kurz die sechs Lanes oben anklicken: User app, Gateway, Entra, Agent API, Graph, Holiday API.

## Akt 1 – Bis zum Agenten (Nachrichten 1–6)

| # | Was passiert | Worauf hinweisen |
|---|---|---|
| 1–2 | Login, Entra stellt **Token A** aus (Audience: Gateway) | „Inspect token A“ öffnen: Acting client = User app, For = Maya |
| 3 | App schickt Frage mit A ans Gateway | Gateway prüft `Gateway.Invoke` + Route. **Gateway kennt nur das Backend**, nicht die Tools des Agenten |
| 4–5 | Gateway tauscht A gegen **Token B** (OBO) | Gateway authentifiziert sich **mit eigener Identität**, A ist nur die *User Assertion*. Kein simples Durchreichen! |
| 6 | Gateway ruft Agent mit B | Audience von B = **Blueprint Client ID**. Agent prüft `Agent.Invoke` und welche Tools Maya auslösen darf |

**Kernsatz:** Das Gateway ist nicht nur Router, sondern selbst ein vertraulicher Client im OBO-Fluss.

## Akt 2 – Im Namen von Maya (Nachrichten 7–10)

| # | Was passiert | Worauf hinweisen |
|---|---|---|
| 7–8 | Agent tauscht B gegen **Token C** für Graph | Jetzt ist die **Agent Identity** der handelnde Client – Maya bleibt das Subjekt |
| 9–10 | Kalender lesen → Di & Mi frei | Graph erzwingt **Scope und** Mayas eigene Rechte am Kalender |

Token A, B, C nebeneinander vergleichen: **Subjekt bleibt Maya, Acting client / Audience / Permission wechseln.**

## Akt 3 – Als Agent selbst (Nachrichten 11–14)

| # | Was passiert | Worauf hinweisen |
|---|---|---|
| 11–12 | Client Credentials → **Token D** (app-only) | **Keine User Assertion.** Actor = Subject = Agent Identity |
| 13–14 | Feiertage lesen → Dienstag ist Feiertag | Holiday API sieht Maya nicht! Der **Agent** muss vorher prüfen, ob Maya diesen Lookup auslösen darf |

**Kernsatz:** App-only ist mächtig – die Autorisierung „darf der User das?“ wandert in den Agenten.

## Abschluss (Nachrichten 15–16)

- Antwort: **Mittwochvormittag**. Die Downstream-Tokens (B, C, D) verlassen nie ihre Aufrufer.

## Vertiefung bei Fragen (Field notes unten auf der Seite)

- **Blueprint & T1:** Im Multi-Instance-Modell holt sich der Blueprint ein an die Child-Identität gebundenes Zwischentoken T1; das dient als Client Assertion für C (mit B) und D (ohne B). → `docs/guide.md`, Detaildiagramm.
- **Warum Exchange im Gateway?** Jedes Backend bekommt seine eigene Audience/Permissions. Alternative: Pass-through, wenn das Token schon fürs Backend gilt.
- **Wer validiert?** Die API-Middleware (Signatur, Issuer, Audience, Laufzeit, Scopes/Rollen) – **nicht** das LLM.
- **Brauche ich Agent ID?** Nein, klassische App Registrations können OBO/Client Credentials auch. Agent ID bringt Klassifizierung, Policies, Audit, Sponsorship, Lifecycle.
- **Tokens wiederverwenden?** Ja, innerhalb der Laufzeit – Cache-Hit spart den Weg zu Entra.

## Interaktive Elemente gezielt einsetzen

- **Willkommenskarte** zuerst zeigen (die Idee in 30 Sekunden), dann „Start the tour“. Das Erklärfenster dockt jeweils am aktiven Pfeil an.
- **Vier Leitfragen-Kacheln** (Expert) im Erklärfenster: bei jedem Request laut vorlesen – das ist der rote Faden.
- **Leiste unten**: zeigt, welche Tokens existieren und welche Tür sie öffnen – A bleibt am Gateway, nur B reist weiter.
- **Mayas Woche**: nach 10 (Graph) und 14 (Holiday) – macht greifbar, dass zwei verschiedene Berechtigungen ein Ergebnis bilden.
- **Token-Request aufklappen** bei 4, 7 und 11: Unterschied `assertion=` (OBO, mit User) vs. `client_credentials` (ohne User).
- **„Tokens“-Panel** (oben rechts) am Ende: Token A vs. D vergleichen – `scp` + Maya vs. `roles` + `idtyp: app`.
- Für den Einstieg ohne Moderation: **▶ Play** auf „Slow“ laufen lassen.

## Checkliste vor dem Termin

- [ ] Demo-URL im Browser offen, Zoom ~125 %
- [ ] Offline-Fallback: `index.html` lokal öffnen (keine Abhängigkeiten)
- [ ] `docs/guide.md` auf GitHub offen für das Mermaid-Diagramm und die Token-Tabelle
