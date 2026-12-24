# Governance-advies

## Principes

1. **Data minimaliseren**: neem alleen velden op die nodig zijn voor het doel.
2. **Classificatie bij inname**: label records als `openbaar`, `intern` of `vertrouwelijk` en koppel `access_roles`.
3. **Maskering bij upload**: verwijder directe identifiers en generaliseer quasi-identifiers zoals exacte datums en adressen.
4. **Aparte pseudoniemen**: gebruik per bron verschillende pseudoniemen en leg geen koppeltabel in het AI-systeem.
5. **Rolgebaseerde toegang**: een burger ziet alleen openbare data; een raadslid ziet een beperkte set; een ambtenaar ziet meer, maar niet alles.
6. **Scheiding van taken**: voer gevoelige koppelingen alleen uit in een beveiligde clean room door een onafhankelijke partij.
7. **DPIA en disclosure review**: laat een privacy-effectbeoordeling en een disclosure review uitvoeren voordat datasets worden gedeeld.
8. **Audit logs**: log wie welke data heeft opgevraagd en waarom.
9. **Retentie**: verwijder gegevens zodra ze niet meer nodig zijn.
10. **Heridentificatietests**: test met een motivated intruder en meet het heridentificatierisico.

## Specifiek voor dit scenario

Plaat een ziekenhuisrekening, schadeclaim en gemeente melding niet met exacte datum, locatie en asset-ID in dezelfde AI-toegankelijke dataset. Gebruik maandelijkse aggregatie, regionale locaties en aparte pseudoniemen per bron. Openbare nieuwspatronen kunnen als context dienen, maar alleen op gebeurtenisniveau en zonder namen.

## Bronnen

- [NIST SP 800-188: De-Identifying Government Datasets](https://csrc.nist.gov/pubs/sp/800/188/final)
- [ICO: Anonymisation guidance](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-sharing/anonymisation/)
- [Autoriteit Persoonsgegevens: Gegevens pseudonimiseren](https://www.autoriteitpersoonsgegevens.nl/themas/beveiliging/beveiliging-van-persoonsgegevens/gegevens-pseudonimiseren)
