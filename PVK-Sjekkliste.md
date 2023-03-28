# PVK Sjekkliste

## 1) Personopplysninger
Behandling av personopplysninger i Skribenten er begrenset til det som skjer ved produksjon av brev. Utenfor produksjon, vil det ikke være personopplysninger i denne komponenten. 
 
På bakgrunn av bestilling fra saksbehandler, sender Pesys, informasjon til Skribenten, inkludert personopplysninger, og hvilken mal som skal benyttes for å kunne gi bruker forståelig informasjon i form av et brev. Forretningslogikken i valgt brevmal bestemmer hvilke personopplysninger som tilgjengeliggjøres videre til Skribenten.

Funksjonene til Skribenten er begrenset til å ta informasjonen som er mottatt fra Pesys i malen som er bestilt, og flette det sammen med det forhåndsbestemte innholdet i malen.

Skribenten er et redigeringsverktøy for saksbehandler som tilrettelegger for at saksbehandler kan tilpasse informasjonen i brevet. 

Når brevet ferdigstilles, sendes brevet tilbake til Pesys. Ingenting blir lagret i Skribenten, all informasjon “glemmes”. Det vil settes en makstid på hvor lenge et brev kan ligge som kladd før det slettes fra Skribenten 

Datagrunnlaget og personopplysningene som sendes inn vil variere fra brev til brev. 

- Målinger på hvordan saksbehandlere bruker løsningen
- Målinger av hvilke brev som sendes
- Midlertidig lagring av redigert tekst i brev (kladder)
- Personlige valg som saksbehandler lagrer (f.eks favoritt brev)
 

## 2) Åpenhet & Informasjon
Brev under redigering (kladd) vil lagres midlertidig, men innen det lagres permanent (arkiv) så vil brevet også distribueres. Bruker kan be om innsyn i arkivet. Løsningen begrenser hvor lenge en kladd kan eksistere.

## 3) Formålsbegrensning
Nødvendige personopplysninger for å sammenstille et brev vil ikke lagres i løsningen, det vil kun lagres i arkiv når brevet er ferdigstilt og distribuert. Hver gang saksbehandler åpner opp kladden vil personopplysningene forespøres fra Pesys.

Personopplysninger som brukes i løsningen kommer fra sak/vedtak og formålet til løsningen er å informere bruker
om sak/vedtak.

Skribenten eksponerer personopplysninger og saksinformasjon til saksbehandler. Skribenten benytter saksbehandler
sin identitet (AzureAD) til å hente opplysninger fra Pesys, slik at om Pesys har tilgangsregler som begrenser
saksbehandlers innsyn så vil det også applisere til hvilke opplysninger Skribenten har mulighet til å hente på vegne av saksbehandler.

NAV har opplysningplikt ovenfor bruker, og dette må gjøres gjennom brev. Saksbehandler må kunne se, og potensielt redigere, brevet før det sendes. Dagens løsninger må moderniseres for å kunne vedlikeholde brevmalene.

Personopplysningene som benyttes i brev er innhentet til saksbehandlingsformål.

## 4) Lovlighet
Forvaltningsloven stiller krav til innholdet i brevet.
NAV har en lovpålagt plikt etter forvaltningsloven til å underrette parten om vedtaket og enkeltvedtakene skal grunngis. Dette følger blant annet av forvaltningsloven §§ 24, 25 og 27
Skribenten er et nytt moderne system som skal dekke det samme behovet som dagens løsninger. Det vil ikke samles inn flere personopplysninger enn hva det gjøres i dagens løsninger.

## 5) Riktighet
Skribenten vil presentere informasjonen som benyttes slik at saksbehandler kan verifisere at dette er korrekt og oppdatert før saksbehandler sender brevet. Skribenten vil ha en løsning som skal synliggjøre alle eventuelle redigeringer som saksbehandler har gjort for attestant. 

## 6) Lagringsbegrensning
Nødvendige personopplysninger for å sammenstille et brev vil ikke lagres i løsningen, det vil kun lagres i arkiv når brevet er ferdigstilt og distribuert. Hver gang saksbehandler åpner opp kladden vil personopplysningene forespøres fra Pesys (slik at saksbehandler kan se hvordan brevet blir). Det eneste som vil mellomlagres er eventuelle redigeringer saksbehandler gjør i brevteksten. Skribenten vil ikke gjøre det mulig å lagre brev eller opplysninger lokalt. Det skal innføres makstid på mellomlagring av redigering på brevtekst.

## 7) Dataminimering
Brevmalene er utformet slik at de kun benytter den informasjonen som er nødvendig for å informere bruker godt nok. Skribenten vil kun hente informasjon fra Pesys. Konsekvensene ved å bruke for lite informasjon om bruker, er at bruker ikke får god nok informasjon til å ivareta sine egne interesser.

## 8) Informasjonssikkerhet (Integritet og konfidensialitet)
I Skribenten kan man kun sende brev, det er eneste endringen man kan utføre. For tilgangsstyring benyttes AzureAD og SAF. Pesys styrer hvilke personopplysninger Skribenten har tilgang til på vegne av saksbehandler.

## 9) Ansvarlighet
N/A

## 10) Rettferdighet
Bruker må informeres. Vi ser ingen alternative måter å gjøre dette på som vi tror er bedre.