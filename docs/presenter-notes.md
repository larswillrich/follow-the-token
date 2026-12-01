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

## Akt 1 – Bis zum Agenten (Nachrichten 1–4)

| # | Was passiert | Worauf hinweisen |
|---|---|---|
| 1–2 | Login, Entra stellt **Token B** aus (Audience: Agent-API / Blueprint Client ID) | Die App fordert direkt den Scope der Scheduling-API an – sie kennt nur die Gateway-URL, nicht die Backend-Adresse |
| 3 | App schickt die Frage mit B über die Scheduling-Route ans Gateway | Gateway prüft B **gegen die für diese Route konfigurierte Audience**, Tenant, Scope `Agent.Invoke`, Limits. Ablehnung endet hier. Audit: allow/deny, Route, Grund, Correlation-ID – **kein Token, kein Prompt, keine Kalenderdaten** |
| 4 | Gateway reicht **dasselbe B** unverändert an den Agenten weiter | Kein Tausch am Gateway. Der Agent prüft B erneut, verlangt `Agent.Invoke` und entscheidet, welche Tools Maya auslösen darf |

**Kernsatz:** Das Gateway ist ein Policy-Durchsetzungspunkt, kein Token-Tauscher. Es prüft, protokolliert und leitet weiter – das Token bleibt, wie Entra es ausgestellt hat.

**Wichtig:** Das Gateway muss **verpflichtend** sein. Die App hält ein Token, das beim Agenten gültig ist – erreicht sie den Agenten direkt, umgeht sie Prüfung und Audit. Deshalb: Backend nur über das Gateway erreichbar (privates Netz oder mTLS).

## Akt 2 – Im Namen von Maya (Nachrichten 5–8)

| # | Was passiert | Worauf hinweisen |
|---|---|---|
| 5–6 | Agent tauscht B gegen **Token C** für Graph | Der **einzige delegierte Tausch** im ganzen Ablauf. Die **Agent Identity** ist der handelnde Client, Maya bleibt das Subjekt |
| 7–8 | Kalender lesen → Di & Mi frei | Graph erzwingt **Scope und** Mayas eigene Rechte am Kalender. Das Gateway sieht diesen Aufruf nicht |

Token B und C nebeneinander vergleichen: **Subjekt bleibt Maya, Acting client / Audience / Permission wechseln.**

## Akt 3 – Als Agent selbst (Nachrichten 9–12)

| # | Was passiert | Worauf hinweisen |
|---|---|---|
| 9–10 | Client Credentials → **Token D** (app-only) | **Keine User Assertion.** Actor = Subject = Agent Identity |
| 11–12 | Feiertage lesen → Dienstag ist Feiertag | Holiday API sieht Maya nicht! Der **Agent** muss vorher prüfen, ob Maya diesen Lookup auslösen darf |

**Kernsatz:** App-only ist mächtig – die Autorisierung „darf der User das?“ wandert in den Agenten.

## Abschluss (Nachrichten 13–14)

- Antwort: **Mittwochvormittag**. Auf dem Rückweg kann das Gateway seine Output-Prüfungen anwenden. Die Downstream-Tokens C und D bleiben beim Agenten.

## Vertiefung bei Fragen (Field notes auf der Seite)

- **Wo laufen welche Prüfungen?** Gateway: Route, Audience, Scope, Limits, Input-/Output-Checks, Audit ohne sensible Inhalte. Agent: ob Maya das Tool auslösen darf und wie viele Daten abgefragt werden. Graph/Holiday API: Ressourcenrechte und Geschäftsregeln.
- **Wann braucht das Gateway doch einen Exchange?** Wenn Clients nur **eine** Gateway-Audience anfordern sollen und das Gateway ein separat geschütztes Backend im Namen des Users aufruft (Gateway-OBO). Kostet zusätzliche Client-Credentials, Berechtigungs-Konfiguration und Token-Beschaffung am Gateway.
- **Blueprint & T1:** Im Multi-Instance-Modell holt sich der Blueprint ein an die Child-Identität gebundenes Zwischentoken T1; das dient als Client Assertion für C (mit B) und D (ohne B). → `docs/guide.md`, Detaildiagramm.
- **Wer validiert?** Die API-Middleware (Signatur, Issuer, Audience, Laufzeit, Scopes/Rollen) – **nicht** das LLM.
- **Brauche ich Agent ID?** Nein, klassische App Registrations können OBO/Client Credentials auch. Agent ID bringt Klassifizierung, Policies, Audit, Sponsorship, Lifecycle.
- **Tokens wiederverwenden?** Ja, innerhalb der Laufzeit – Cache-Hit spart den Weg zu Entra.

## Interaktive Elemente gezielt einsetzen

- **Beim Aufruf kein Overlay:** Das Diagramm steht frei. Mit der Maus über einen Strich fahren – das Erklärfenster erscheint an genau dieser Linie und verschwindet, sobald man den Strich verlässt. **Linie anklicken** heftet das Fenster an (📌): es bleibt stehen, bis man eine andere Linie anklickt (gleiche Linie erneut oder **Esc** löst es). Linienfarben = Token: B türkis, C orange, D violett.
- **Vier Leitfragen-Kacheln** (Expert) im Erklärfenster: bei jedem Request laut vorlesen – das ist der rote Faden.
- **Gateway-Checks bei Schritt 3** (Expert): die Liste ist die Policy des Gateways – inklusive des Audit-Hinweises.
- **Leiste unten**: zeigt, welche Tokens existieren und welche Tür sie öffnen – B reist vom App über das Gateway bis zum Agenten.
- **Mayas Woche**: nach 8 (Graph) und 12 (Holiday) – macht greifbar, dass zwei verschiedene Berechtigungen ein Ergebnis bilden.
- **Token-Request aufklappen** bei 5 und 9: Unterschied `assertion=` (OBO, mit User) vs. `client_credentials` (ohne User).
- **„Tokens“-Panel** (oben rechts) am Ende: Token B vs. D vergleichen – `scp` + Maya vs. `roles` + `idtyp: app`.
- Für den Einstieg ohne Moderation: **▶ Play** auf „Slow“ laufen lassen.

## Checkliste vor dem Termin

- [ ] Demo-URL im Browser offen, Zoom ~125 %
- [ ] Offline-Fallback: `index.html` lokal öffnen (keine Abhängigkeiten)
- [ ] `docs/guide.md` auf GitHub offen für das Mermaid-Diagramm und die Token-Tabelle
