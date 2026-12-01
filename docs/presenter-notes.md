# Moderationsleitfaden – „Follow the token“

Dauer: ca. 10–15 Minuten · Demo: https://larswillrich.github.io/follow-the-token/ · Steuerung: **→ / Enter** weiter, **←** zurück, **Space** = Autoplay, **Home** = Neustart, Deep-Link `#step-N`

## Zwei Modi

- **Simple** (Standard): Alltagsanalogie – Token = Ausweis, Entra = Ausweisstelle, Gateway = Empfang, Audience = die Tür, die ein Ausweis öffnet. Ideal für Business-Publikum. Mit „Die Idee in 30 Sekunden“ beginnen.
- **Expert** (Umschalter oben oder `?mode=expert`): Protokolldetails, Token-Requests, JWT-Decoder, Field notes – für Architekt:innen und Entwickler:innen.
- Tipp: im Simple-Modus durchgehen, bei Rückfragen live auf Expert umschalten – der aktuelle Schritt bleibt erhalten.

## Einstieg (1 Min.)

- Maya fragt: *„Welcher Vormittag ist nächste Woche frei – unter Berücksichtigung der Firmenfeiertage? Bitte buch mir dafür einen ruhigen Raum.“*
- Eine Bitte, aber **vier Ziele mit verschiedenen Regeln**: ihr Kalender (in ihrem Namen), die Feiertagsliste (der Agent selbst), ein Raum-Tool per **MCP** (in ihrem Namen) und ein zweiter **Agent** für die Buchung (A2A, in ihrem Namen).
- Leitfrage für jeden Pfeil: **Wer ruft auf, in wessen Namen, für welche API – und wer entscheidet, ob der Aufruf erlaubt ist?**
- Die neun Lanes oben kurz zeigen: **Maya** (Mensch) und die **User app**, die sie bedient, sind getrennt.

## Akt 1 – Bis zum Agenten (Nachrichten 1–6)

| # | Was passiert | Worauf hinweisen |
|---|---|---|
| 1 | Maya stellt die Frage in der App | Mensch und Anwendung sind zwei verschiedene Beteiligte |
| 2–4 | Anmeldung: App leitet zu Entra, **Maya authentifiziert sich selbst**, App erhält **Token B** | Passwort/MFA gehen nur an Entra. Die App ist vertraulicher Client mit eigenem Credential. Audience von B = Blueprint Client ID |
| 5 | App schickt die Frage mit B ans Gateway | Gateway prüft B für die Route, Scope, Limits; Audit ohne Token/Prompt |
| 6 | Gateway reicht **dasselbe B** weiter | Kein Tausch am Gateway – deshalb muss es **verpflichtend** sein (privates Netz/mTLS) |

## Akt 2 – Kalender für Maya (7–10)

| # | Was passiert | Worauf hinweisen |
|---|---|---|
| 7–8 | B → **C** (OBO) | Agent Identity ist der handelnde Client, Maya bleibt Subjekt |
| 9–10 | Kalender lesen → Di & Mi frei | Graph erzwingt Scope **und** Mayas eigene Rechte |

## Akt 3 – Feiertage als Agent (11–14)

| # | Was passiert | Worauf hinweisen |
|---|---|---|
| 11–12 | Client Credentials → **D** (app-only) | Keine User Assertion, Actor = Subject = Agent |
| 13–14 | Feiertage → Dienstag fällt weg | Holiday API sieht Maya nicht – der **Agent** prüft vorher, ob Maya das auslösen darf |

## Akt 4 – MCP-Tool (15–18)

| # | Was passiert | Worauf hinweisen |
|---|---|---|
| 15–16 | B → **E** (OBO) für den Rooms-MCP-Server | Token muss **genau für diesen Server** ausgestellt sein (RFC 8707 / Entra-Scope) |
| 17–18 | `tools/call find_rooms` mit E → Raum „Eifel“ frei | MCP-Server = OAuth-Resource-Server. **Kein Token-Passthrough**: für das eigene Backend holt er sich ein eigenes Token |

## Akt 5 – Agent-to-Agent (19–22)

| # | Was passiert | Worauf hinweisen |
|---|---|---|
| 19–20 | B → **F** (OBO) für den Facilities-Agenten | Jeder Agenten-Hop bekommt ein Token für genau diesen Agenten |
| 21–22 | A2A `SendMessage` mit F → Buchung bestätigt | Agent Card nennt das Sicherheitsschema. F trägt **zwei Identitäten**: Maya (Subjekt) und den aufrufenden Agenten (Client). F wird nicht weitergereicht |

## Abschluss (23–25)

- Antwort über Gateway und App an Maya: **Mittwochvormittag, Raum Eifel gebucht.** C, D, E und F bleiben beim Agenten.

## Vertiefung bei Fragen (Field notes auf der Seite)

- **Wo laufen welche Prüfungen?** Gateway: Route, Audience, Scope, Limits, Input-/Output-Checks, Audit ohne sensible Inhalte. Agent: ob Maya das Tool auslösen darf und wie viele Daten abgefragt werden. Graph/Holiday API: Ressourcenrechte und Geschäftsregeln.
- **Wann braucht das Gateway doch einen Exchange?** Wenn Clients nur **eine** Gateway-Audience anfordern sollen und das Gateway ein separat geschütztes Backend im Namen des Users aufruft (Gateway-OBO). Kostet zusätzliche Client-Credentials, Berechtigungs-Konfiguration und Token-Beschaffung am Gateway.
- **Blueprint & T1:** Im Multi-Instance-Modell holt sich der Blueprint ein an die Child-Identität gebundenes Zwischentoken T1; das dient als Client Assertion für C (mit B) und D (ohne B). → `docs/guide.md`, Detaildiagramm.
- **Wer validiert?** Die API-Middleware (Signatur, Issuer, Audience, Laufzeit, Scopes/Rollen) – **nicht** das LLM.
- **Brauche ich Agent ID?** Nein, klassische App Registrations können OBO/Client Credentials auch. Agent ID bringt Klassifizierung, Policies, Audit, Sponsorship, Lifecycle.
- **Tokens wiederverwenden?** Ja, innerhalb der Laufzeit – Cache-Hit spart den Weg zu Entra.

## Interaktive Elemente gezielt einsetzen

- **Beim Aufruf kein Overlay:** Das Diagramm steht frei. Mit der Maus über einen Strich fahren – das Erklärfenster erscheint an genau dieser Linie und verschwindet, sobald man den Strich verlässt. **Linie anklicken** heftet das Fenster an (📌): es bleibt stehen, bis man eine andere Linie anklickt (gleiche Linie erneut oder **Esc** löst es). Linienfarben = Token: B türkis, C orange, D violett, E magenta (MCP), F blau (A2A).
- **Vier Leitfragen-Kacheln** (Expert) im Erklärfenster: bei jedem Request laut vorlesen – das ist der rote Faden.
- **Gateway-Checks bei Schritt 5** (Expert): die Liste ist die Policy des Gateways – inklusive des Audit-Hinweises.
- **Leiste unten**: zeigt, welche Tokens existieren und welche Tür sie öffnen – B reist vom App über das Gateway bis zum Agenten.
- **Mayas Woche**: nach 10 (Graph), 14 (Holiday), 18 (Raum) und 22 (Buchung) – macht greifbar, dass zwei verschiedene Berechtigungen ein Ergebnis bilden.
- **Token-Request aufklappen** bei 7, 11, 15 und 19: Unterschied `assertion=` (OBO, mit User) vs. `client_credentials` (ohne User). Bei 17 und 21 die MCP- bzw. A2A-Nachricht zeigen.
- **„Tokens“-Panel** (oben rechts) am Ende: B vs. D vergleichen (`scp` + Maya vs. `roles` + `idtyp: app`), dann F zeigen: `oid` = Maya, `azp` = aufrufender Agent.
- Für den Einstieg ohne Moderation: **▶ Play** auf „Slow“ laufen lassen.

## Checkliste vor dem Termin

- [ ] Demo-URL im Browser offen, Zoom ~125 %
- [ ] Offline-Fallback: `index.html` lokal öffnen (keine Abhängigkeiten)
- [ ] `docs/guide.md` auf GitHub offen für das Mermaid-Diagramm und die Token-Tabelle
