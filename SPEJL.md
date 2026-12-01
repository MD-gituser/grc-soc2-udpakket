# SPEJL (UDPAKKET) — ikke en udgivelse

Denne mappe er `soc2.skill`s **udpakkede indhold**, hentet fra
`Sushegaad/Claude-Skills-Governance-Risk-and-Compliance` paa commit `7ce80596d463e56623914833245053b9df511e53`, sti
`SOC 2 - Claude Skill/soc2.skill`.

Den findes for at afgoere ét spoergsmaal: **aabner Publish Gate en
`.skill`-pakke?**

Samme indhold indsendt som PAKKE (`14df767b66d3...`, 2026-11-26) gav
0 fund, risikoklasse `minimal`, og L2 + L4 `skipped` med
`LEVEL_NOT_CONTENT_ROUTED` — grunden var at indholdsrutningen ikke saa
eksekverbar kode, fordi koden laa inde i arkivet.

Giver denne indsendelse fund hvor den gav nul, er det bevist at porten
ikke gaar ned i distributionsformatet.

**Forbeholdet, som skal foelge ethvert resultat herfra:**

- Artefakt-digesten er af **vores udpakning**, ikke af kildens udgivelse.
- En dom herfra gaelder **indholdet**, ikke provenansen.
- Det er en maaling af detektionsreglerne paa én skill — ikke en
  godkendelse af en pakke nogen kan installere.

Oprettet af `opret-grc-soc2-udpakket.ps1`.