---
marp: true
theme: code_overheid_main
headingDivider: 2
header: " "
footer: "![width:250px](../../themes/logo.png)"
lang: nl
title: "developer.overheid.nl meetup — Samen. Beter. Bouwen."
---

<!-- _paginate: false -->

## Code punt: een statusupdate en blik op de toekomst

<!-- _class: codeoverheid no-title-banner -->

Samen. Beter. Bouwen.

<code class="push">Tom Ootes & Jan Klopper · 15 December 2026</code>

- **Open source ontwikkelen** Veilige git repositories met pull requests, issue
  tracking, en code reviews.
- **Overheidsbrede samenwerking** Zoek en hergebruik bestaande oplossingen van
  andere overheidsorganisaties.
- **Soeverein en veilig** Gehost op Nederlandse overheidsinfrastructuur.
- **Aansluiten** Kosteloos voor alle overheidsorganisaties.

## Over Tom

<!-- _class: invert -->

<div class="two-columns">
  <ul>
    <li>Tom Ootes</li>
    <li>Developer.overheid.nl (2023)</li>
    <li>Open Source, Developer Advocate</li>
    <li>Community, outreach</li>
    <li>Muzikant/ muziekliefhebber</li>
  </ul>
  <div>
    <img src="./img/tom.png" alt="Tom Ootes">
  </div>
</div>

<!--
Kort eerst iets over mijzelf.

Ik ben Tom, werk al sinds 2023 aan developer.overheid.nl. Als freelancer
veel verschillende overheidsprojecten gedaan. Vind het mooi om daaraan te
werken omdat we met developer.overheid.nl een gemeenschappelijk platform
hebben om developers op eenduidige manier software te laten bouwen.

Mijn rol is developer advocate wat betekent dat ik me verdiep in wat developers
nodig hebben om bijvoorbeeld compliant te kunnen worden aan een standaard.

-->

## Over Jan

<!-- _class: invert -->

<div class="two-columns">
  <ul>
    <li>Jan Klopper</li>
    <li>Developer.overheid.nl (2025)</li>
    <li>OpenKAT architect en maintainer.</li>
    <li>Security, Internet standaarden.</li>
  </ul>
  <div>
    <img src="./img/jan-klopper.webp" alt="Jan KLopper">
  </div>
</div>

<!--
Kort eerst iets over mijzelf.

Zo'n 25 jaar 'in het vak', en daar in alles gezien van hardware, netwerken
tot css en alles er tussen. De laatste paar jaar vooral in Crisis-ict rollen.
Architect en maintainer van OpenKAT bij MinVWS, daarna developer overheid in
de rol Implementatieadviseur internet standaarden, met een voorkeur voor
security.
-->

## Agenda

<!-- _class: invert -->

1. Kort: code.overheid.nl
2. Waarom ook al weer een code platform?
3. Waarom nu: actualiteit, EU-strategie & digitale soevereiniteit
4. Status sinds launch
5. Federatief werken, een beslisboom met duizend takjes
6. Snoeien
7. Demo
8. Toekomst/ oproep

## code.overheid.nl

Een eigen code'forge', waarop de overheid code kan publiceren, ontwikkelen en
beheren. Soeverein, met eigen beleid, keuzes en ontwikkelpad.

## Waarom ook al weer een code platform?

- Publiek geld, publieke code
- Iedereen kan bijdragen/ voorstellen doen
- Verzoeken doen tot wijzigingen van de code
- Souverein hosten, ontwikkelen, builden
- Samenwerkenhoe , gedeeld eigenaarschap

## actualiteit, digitale soevereiniteit

<!-- _class: invert -->

<div class="two-columns">
  <img src="./img/digid-overname.jpg" alt="Staatssecretaris verbiedt Amerikaanse overname van bedrijf achter DigiD">
  <img src="./img/nos-techbedrijven.jpg" alt="NOS: Techbedrijven deelden namen Nederlandse ambtenaren met VS">
</div>

## Als route naar digitale soevereiniteit

- Zelf code hosten, bouwen, en builded
- Slim in grillige geopolitieke context
- Ook grote forges steeds minder stabiel

## Status sinds launch

<!-- _class: invert -->

- Na launch breed gedragen, en sindsdien in 'public beta'.
- Honderden repositories en gebruikers.
- Tientallen aangesloten organisaties.
- Nu al verhuisd van infra
- Veel open vragen

## Forgejo

- Open Source alternatief Github
- Performance
- Wordt al gebruikt binnen overheid (Kadaster/ Alliander)

![bg right:45% 60%](./img/forgejo.svg)

## Codeberg e.V. (eingetragener Verein)

- Een Forgejo instance
- Non-profit, iedereen kan lid worden
- Financiering gaat via ledenconstructie
- Verkleint de kans op botsende commerciële belangen (GitLab)

<img src="./img/codeberg-banner.jpg" alt="De banner van codeberg.org" class="img-centered" style="width: 100%;">

## Federatief samenwerken: een beslisboom met duizend takjes

![bg right:45% 90%](./img/kerstboom.svg)

<!-- _class:  list-text-small -->

- Hoe gaan we samen werken? Pr's inschieten?
- Wie?
- Wie is eigenaar?
- Wie modereert?
- Wie niet?
- welke technische oplossing? (en waarom vorderd die niet?)

## Demo!

<!-- _class: demo -->

[Start de demo →](https://poc-codepunt.rijks.app/explore/repos#presentatie)

## Snoeien, fieldlab digilab

![bg right:45% 90%](./img/gesnoeide-boom.svg)

- Met de botte bijl snel 'hakken'.
- Is dit echt wat we nodig hadden?
- Is dit wat de EU collega's ook nodig hebben? Samen bouwen?

## Toekomstbeeld

- Volwassen hosting (Fundament)
- Simpele onboarding voor organisaties.
- Tooling rond kwaliteit, build attestation, provenance
- De plek voor code, docs, runners, artifacts en kwaliteitsbewijzen

## Oproep

- Meldt je aan via codeplatform@rijksoverheid.nl
- Schrijf mee aan
  [issues op code.overheid.nl](https://code.overheid.nl/code/docs/issues)

<div class="meetup">
  <img src="./img/qr-adr-0002.svg" alt="QR-code naar ADR-0002 op toon.rijks.app" />
  <p><strong><a href="https://toon.rijks.app/code-overheid/adr-0002/">Lees ADR-0002</a></strong><br>of scan de QR-code</p>
</div>
