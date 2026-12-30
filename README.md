# Työnohjaus – lähialueiden työnjako (testiversio)

GitHub Pages -testisovellus ilman karttanäkymää.

- 50 ELISA-, 50 VK- ja 50 GC-harjoitustyötä Vantaalla.
- Työt ryhmitellään niiden koordinaattien perusteella etäisyysrajan (500 m, 1 km, 2 km, 3 km) ympärille.
- Valitse koko työryhmä, useita ryhmiä tai yksittäisiä töitä ja anna ne urakoitsijalle.
- Jo varatut osatyöt pysyvät aikaisemmalla urakoitsijalla, ja uusi urakoitsija saa vain osaamisalueensa vapaat osatyöt.
- Lisäksi työlista, työn tilat ja yksinkertainen urakoitsijanäkymä.
- Ryhmät ovat aluksi **vain harjoitustesti**: simuloiduista sijainneista ei saa tehdä todellisia työpaketteja.
- Oikeita osoitteita ja koordinaatteja voi tuoda CSV-tiedostosta muodossa `työnumero;osoite;lat;lon`. Osoiterekisterihaku on kokeellinen, eikä sen toimivuutta ole varmennettu.
- Tallennus on vain selaimen paikallisessa tallennustilassa. Ei kirjautumista eikä yhteistä tietokantaa.
- Ei sisällä aikaisempien v31–v39-versioiden kaikkia laajennettuja työnohjausominaisuuksia.
- Julkiseen GitHub-repositorioon ei saa tallentaa asiakas- tai henkilötietoja.

## Julkaisu GitHub Pagesiin

Avaa Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save.

Sovellus: https://nixonisti.github.io/tt-testi/

Päivitä sivu saadaksesi uusimman version. Nykyiset testityöt ja työnjaot säilyvät samassa selaimessa; Palauta testitiedot nollaa ne.
