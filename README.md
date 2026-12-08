# Ta bort dig från Ratsit, MrKoll, Hitta och de andra

En guide för att få bort ditt namn, din adress och din ålder från svenska söktjänster och sedan från Google. Med BankID tar det runt en halvtimme.

> **Senast verifierad:** december 2026. Sajterna byter länkar och flöden ibland, och IMY:s beslut kan överklagas. Hittar du något som inte stämmer längre? [Öppna en issue](../../issues) eller skicka en PR.
>
> Det här är ingen juridisk rådgivning, bara en sammanställning av vad som fungerade i praktiken.

*English: A step-by-step guide (in Swedish) for removing your personal data from Swedish people-search sites (Ratsit, MrKoll, Hitta, Merinfo, Eniro, Birthday, Upplysning) and cleaning up the results on Google, based on the CJEU ruling C-199/24 and IMY's decisions in November 2026.*

## Varför det går nu

- **EU-domstolen, 9 juli 2026 (mål C-199/24):** ett utgivningsbevis gör inte automatiskt en persondatabas till journalistik. GDPR kan alltså gälla för sajterna.
- **IMY, 3 november 2026:** MrKoll och Upplysning fick kritik för att de inte raderat uppgifter när folk begärt det (artikel 17 GDPR).
- **Begränsning:** dina uppgifter kommer från folkbokföringen och är fortfarande allmänna handlingar. Det här gör dig svårare att hitta, inte osynlig. Uppgifterna kan också dyka upp igen om du flyttar.

## Steg 1 - Sajterna med BankID

Gör dem i den här ordningen. Välj "neka" när cookie-rutorna dyker upp.

| Sajt | Länk | Tänk på |
|---|---|---|
| Ratsit | `ratsit.se/tabort` | Kan ta upp till 24 timmar innan du försvinner. |
| MrKoll | `mrkoll.se/om/ta-bort/` | Välj full radering, inte bara "dölj". |
| Merinfo | `merinfo.se/ta-bort-mina-uppgifter` | Klicka på "Gå vidare". Klicka **inte** på "Återaktivera profil" efteråt. |
| Eniro | `uppdatera.eniro.se/person` | Sök på ditt namn, logga in och välj att ta bort dig. Du blir dold, inte raderad. |
| Hitta | `hitta.se/kontakta-oss/ta-bort-kontaktsida` | Sök fram dig och klicka på "Ta bort". Kolla efteråt att profilen verkligen är borta. Gör också ditt telefonnummer hemligt hos din operatör, annars kan du publiceras igen. |

Sajterna varnar för att tjänster som slår upp din adress automatiskt (bud, energibolag med flera) kan sluta fungera. I praktiken betyder det oftast att du får fylla i adressen manuellt någon gång.

## Steg 2 - Sajterna som kräver mejl

**Birthday.se:** mejla `info@birthday.se`. Du får tillbaka en BankID-länk via tjänsten "Mina Uppgifter" (minauppgifter.se), som drivs av ett annat bolag. Där gör du så här:
1. Verifiera dig med BankID.
2. Välj **"Raderad från registret"**, inte "Delvis synlig".
3. Säg nej till "Mina Händelser" (99 kr/år) och till att dela uppgifter.

**Upplysning.se:** söktjänsten är pausad, men de har kvar sin databas. Mejla `info@upplysning.se` så att du inte dyker upp när de öppnar igen.

### Mejlmall

Skicka inte med personnummer eller ID-kopia. Om de behöver verifiera dig får de be om det.

```
Ämne: Begäran om radering av personuppgifter (artikel 17 GDPR)

Hej,

Jag begär att ni raderar alla personuppgifter ni har om mig, både i ert publika sök och i era interna system. Bekräfta gärna när det är gjort. Behöver ni verifiera min identitet, återkom så löser vi det (BankID-länk fungerar bra).

Namn: [För- och efternamn]
Adress: [Gatuadress, postnummer, ort]

Vänliga hälsningar,
[Namn]
```

Tips: skicka från ett Gmail-alias som `dittnamn+gdpr@gmail.com`. Då ser du om adressen läcker vidare. Spara de skickade mejlen.

## Steg 3 - Rensa Google (efter några dagar)

Gamla sökträffar ligger kvar ett tag fast sidorna är borta. Sök på `"Förnamn Efternamn"` och kolla vad som ligger kvar.

**A. Sidor som är borta** (personsidor hos MrKoll, Merinfo, Hitta och liknande)
1. Gå till `search.google.com/search-console/remove-outdated-content` medan du är inloggad på Google.
2. Klicka på **Ny begäran**, låt första alternativet vara valt och klicka på **Nästa**.
3. Klistra in sökträffens exakta länk. Högerklicka på träffen och välj "Kopiera länkadress".
4. Om Google säger att sidan finns kvar: skriv ett ord som syns i det gamla utdraget men inte på sidan längre, till exempel ditt gatunamn.

**B. Söksidor som fortfarande visar din adress i utdraget** (Hittas och Eniros söksidor)

Där fungerar verktyget ofta inte, eftersom sidorna byggs upp med JavaScript. Gör så här i stället:
1. Klicka på de tre prickarna bredvid träffen och välj **Ta bort resultat**.
2. Välj **Mina personliga uppgifter visas**, sedan **Kontaktuppgifter** och **Hemadress**.
3. Fyll i namn och adress exakt som de står i träffen och skicka.

Beslutet mejlas till det Google-konto du är inloggad med.

## Steg 4 - Följ upp

- Sök på dig själv på varje sajt efter ett par dagar.
- Har en sajt inte svarat på ditt mejl inom en månad kan du anmäla dem till IMY (`imy.se`). Spara skärmdumpar och de skickade mejlen som underlag.

---

## Prompt att klistra in i Claude

Prompten fungerar i vilken Claude som helst, du behöver ingen särskild app:

- **Bara chatten (claude.ai eller appen):** Claude ger dig länkarna och guidar dig, och du klickar själv. Det räcker gott.
- **Med Claude i Chrome (webbläsartillägget):** Claude kan öppna sidorna åt dig i din egen Chrome, där du redan är inloggad på Google. Det är smidigast för steg 3.
- **BankID** signerar du alltid själv i mobilen, oavsett vilken variant du använder.

Påminnelsen i punkt 7 fungerar bara om din Claude kan schemalägga uppgifter. Annars lägger du den i kalendern.

Om du vill att Claude guidar dig och kollar resultatet, klistra in det här:

```
Jag vill ta bort mina personuppgifter (namn, adress, ålder) från svenska
söktjänster: Ratsit, MrKoll, Hitta, Merinfo, Eniro, Birthday.se och
Upplysning.se, och sedan rensa gamla träffar på Google.

Bakgrund: EU-domstolens dom 9 juli 2026 (C-199/24) och IMY:s beslut
3 november 2026 innebär att kommersiella söktjänster omfattas av GDPR
artikel 17. Kontrollera gärna att det fortfarande stämmer.

Gör så här:
1. Sök först efter aktuella borttagningslänkar för varje sajt, eftersom de
   kan ha ändrats.
2. Guida mig en sajt i taget. Om du har tillgång till en webbläsare, öppna
   sidorna åt mig så att jag bara behöver signera med BankID. Klicka aldrig
   i BankID-steget åt mig och fyll aldrig i personnummer.
3. Varna mig om en sajt erbjuder att "dölja" i stället för att radera, och
   om uppsäljning (betaltjänster, "dela uppgifter").
4. Skriv mejl till sajterna som kräver det, utan personnummer och ID-kopia.
5. Kontrollera efteråt att jag verkligen är borta genom att söka på mitt
   namn på varje sajt.
6. Hjälp mig sedan ta bort gamla Google-träffar: verktyget "Uppdatera
   inaktuellt innehåll" för borttagna sidor och "Ta bort resultat" /
   "Resultat om dig" för träffar som fortfarande visar min hemadress.
7. Om du kan, lägg in en påminnelse om några dagar för att kolla om allt
   är borta.

Mitt namn är [För- och efternamn] och jag bor i [ort].
```

---

## Licens

Texten är licensierad under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Du får dela och bearbeta den fritt, så länge du anger källan. Hela licenstexten finns i [LICENSE](LICENSE).
