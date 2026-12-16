
/code-review high

Vergleiche bei diesem Review konkret den aktuellen `RTPPORTAL-2324_Grails_7__peso`-Branch gegen den `master`-Branch (`git diff master...RTPPORTAL-2324_Grails_7__peso`) und führe ein strenges, praxisnahes Code-Review der Änderungen durch.

Regeln:
- Ignoriere reine Stil-, Formatierungs- und Geschmacksfragen komplett.
- Konzentriere dich ausschließlich auf: Bugs, Edge Cases, Sicherheits-/Auth-Lücken, fehlerhaftes Error-Handling, Performance-Fallen und Breaking Changes.
- Prüfe auch, ob bestehende Tests durch die Änderung gebrochen werden oder wichtige Testfälle für neue Logik fehlen.
- Melde nur Probleme, bei denen du dir sicher bist und die in der Praxis wirklich auftreten können.

Strukturiere dein Feedback so:
1. **Blocker** (Bugs, Sicherheitslücken, Datenverlust – jeweils mit Datei, Zeile, Ursache und konkretem Fix)
2. **Wichtige Hinweise** (Edge Cases, fehlende Tests, Performance)
3. **Kurzes Fazit** (Merge-ready: Ja / Nein)

Wenn keine echten Probleme vorliegen, sag das klar und erfinde keine künstlichen Kritikpunkte.
