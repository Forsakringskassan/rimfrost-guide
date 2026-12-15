<script setup lang="ts">
/** The chain a new uppgift is made of, from the portal down to the process. */
const chain = [
  { c: "portal", name: "Portalen", sub: "Finns redan. Hittar vyn via regelns sökväg.", repo: "portal-handlaggare, portal-bff", from: "", contract: "", next: "LADDAR VYN · MODULE FEDERATION" },
  { c: "portal", name: "Vyn", sub: "Det handläggaren ser och fyller i", repo: "regel-<namn>-fe", from: "template-micro-fe", contract: "", next: "ANROPAR · REST" },
  { c: "portal", name: "BFF:en", sub: "Vyns enda väg in. Loggar vem som såg vad.", repo: "regel-<namn>-bff", from: "template-micro-fe-bff", contract: "regel-<namn>-bff-openapi", next: "ANROPAR · REST" },
  { c: "regel", name: "Regeln", sub: "Skapar uppgiften i OUL och svarar processen", repo: "regel-<namn>", from: "template-regel-…", contract: "regel-<namn>-openapi", next: "FRÅGA OCH SVAR · KAFKA" },
  { c: "process", name: "Processteget", sub: "Skickar frågan till regeln och väntar", repo: "regel-<namn>-subprocess", from: "template-regel-subprocess", contract: "", next: "ANROPAS FRÅN" },
  { c: "process", name: "Processen", sub: "Oftast en befintlig, t.ex. VAH", repo: "process-<namn>", from: "template-process (bara för en ny process)", contract: "" },
];
</script>

<template>
  <section id="bygga">
    <div class="head">
      <p class="eyebrow">Bygga</p>
      <h2>Bygg en ny uppgift</h2>
      <p class="lede">
        En ny uppgift för handläggaren byggs av färdiga mallar. Varje mall blir ett eget repo, och kontrakten skrivs
        först så att delarna kan byggas mot dem.
      </p>
    </div>

    <h3 class="sub-head first">Delarna och hur de hänger ihop</h3>
    <p class="order">
      Kedjan är densamma för en manuell regel, en komplettering och en kommunicering. Det som skiljer är vilken
      regelmall man utgår från. <code>&lt;namn&gt;</code> står för uppgiftens namn, t.ex. <code>rtf-manuell</code>.
    </p>
    <div class="chain">
      <template v-for="l in chain" :key="l.name">
        <div class="layer" :data-c="l.c">
          <div class="nm"><b>{{ l.name }}</b><small>{{ l.sub }}</small></div>
          <div class="info">
            <span class="chip">{{ l.repo }}</span>
            <span v-if="l.from" class="meta">från <code>{{ l.from }}</code></span>
            <span v-if="l.contract" class="meta" data-c="kontrakt">implementerar <span class="chip">{{ l.contract }}</span></span>
          </div>
        </div>
        <div v-if="l.next" class="connector">{{ l.next }}</div>
      </template>
    </div>

    <h3 class="sub-head">I den här ordningen</h3>
    <ol class="steps order">
      <li><div><b>Regelns kontrakt</b><span><code>regel-&lt;namn&gt;-openapi</code> från <code>template-regel-{manuell|komplettering|kommunicering}-openapi</code>. Beskriver vad vyn kan läsa och ändra i uppgiften. Släpp en version innan regeln och BFF:en byggs mot den.</span></div></li>
      <li><div><b>Regeln</b><span><code>regel-&lt;namn&gt;</code> från motsvarande regelmall. Implementerar kontraktet. Ramverket ger resten: att uppgiften skapas i OUL, att handläggaren kan markera den som klar och uppgiftsbeskrivningen. Sökvägen i <code>uppgift.path</code> i <code>config.yaml</code> bestämmer både regelns adress och vilken vy portalen öppnar.</span></div></li>
      <li><div><b>Processteget</b><span><code>regel-&lt;namn&gt;-subprocess</code> från <code>template-regel-subprocess</code>. Skickar frågan till regeln över Kafka och väntar på svaret, med tidsgräns och nya försök. En komplettering får inget eget processteg utan läggs i samma processteg som regeln den står före.</span></div></li>
      <li><div><b>In i processen</b><span>Lägg till processteget i en befintlig process: ett beroende, ett anrop i processens BPMN med ett nytt aktivitets-id, och samma id i <code>processbeskrivning.json</code>. Mallen <code>template-process</code> behövs bara för en helt ny process.</span></div></li>
      <li><div><b>Vyns kontrakt</b><span><code>regel-&lt;namn&gt;-bff-openapi</code> från <code>template-micro-fe-bff-openapi</code>. Anropen vyn gör mot sin BFF. <span class="pill p-warn">På väg</span></span></div></li>
      <li><div><b>BFF:en</b><span><code>regel-&lt;namn&gt;-bff</code> från <code>template-micro-fe-bff</code>. Implementerar vyns kontrakt och anropar regeln med modellerna från regelns kontrakt. Bygger på <code>framework-bff</code>, som bland annat loggar vem som såg underlaget.</span></div></li>
      <li><div><b>Vyn</b><span><code>regel-&lt;namn&gt;-fe</code> från <code>template-micro-fe</code>. Vue och FKUI, laddas in i portalen med Module Federation. Talar om för portalen när uppgiften är klar.</span></div></li>
      <li><div><b>Koppla in</b><span>Lägg till regeln, BFF:en och vyn i <code>rimfrost-kubernetes</code> och registrera vyn i portalens route-manifest. Portalen behöver inte byggas om.</span></div></li>
    </ol>

    <h3 class="sub-head">Tre sorters uppgift</h3>
    <div class="tbl-wrap">
      <table>
        <thead><tr><th>Uppgift</th><th>Mallar för regeln</th><th>Det teamet skriver</th><th>Vem sätter utfallet</th></tr></thead>
        <tbody>
          <tr><td><b>Manuell regel</b></td><td class="mono">template-regel-manuell<br />template-regel-manuell-openapi</td><td>Läsa och ändra underlaget och vad som händer när handläggaren är klar.</td><td>Regeln, när handläggaren är klar.</td></tr>
          <tr><td><b>Komplettering</b></td><td class="mono">template-regel-komplettering<br />template-regel-komplettering-openapi</td><td>Om yrkandet behöver kompletteras, vad vyn visar och hur svaret sparas. Kan prenumerera på ändrade identiteter.</td><td>Alltid JA. Saknas inget svarar regeln direkt, utan uppgift.</td></tr>
          <tr><td><b>Kommunicering</b></td><td class="mono">template-regel-kommunicering<br />template-regel-kommunicering-openapi</td><td>Läsa och ändra underlaget. Kommentar och kundens svar finns redan i ramverket.</td><td>Ramverket, utifrån hur kunden svarade.</td></tr>
        </tbody>
      </table>
    </div>
    <p class="callout after">
      Vyn, BFF:en och vyns kontrakt byggs från samma tre mallar för alla sorterna, och varje uppgift får ett eget par
      av vy och BFF. En <b>maskinell regel</b> behöver bara <code>template-regel-maskinell</code> och ett processteg:
      ingen vy, ingen BFF och inget kontrakt.
    </p>

    <h3 class="sub-head">Det som måste stämma överens</h3>
    <div class="tbl-wrap">
      <table>
        <thead><tr><th>Vad</th><th>Var det står</th><th>Måste vara samma som</th></tr></thead>
        <tbody>
          <tr><td><b>Regelns sökväg</b></td><td><code>uppgift.path</code> i regelns <code>config.yaml</code></td><td><code>@Path</code> i regelns controller. Sista ledet, t.ex. <code>rtf-manuell</code>, är nyckeln i portalens route-manifest. Hela sökvägen är slutet på BFF:ens <code>BACKEND_URL</code>.</td></tr>
          <tr><td><b>Kafka-topics</b></td><td>Regelns <code>application.properties</code></td><td>Processtegets <code>application.properties</code> och meddelandenamnen i dess BPMN. Gäller requests, responses och cancelled.</td></tr>
          <tr><td><b>Vyns namn</b></td><td>Federation-namn och exponerad komponent i vyns <code>vite.config.ts</code></td><td><code>scope</code> och <code>module</code> i portalens route-manifest.</td></tr>
          <tr><td><b>Vyns inställningar</b></td><td>Den globala variabeln <code>__&lt;NAMN&gt;_ENV__</code> i vyn</td><td>Vyns namn i <code>rimfrost-kubernetes</code>, med versaler och understreck.</td></tr>
          <tr><td><b>Aktivitets-id</b></td><td>Anropet i processens BPMN</td><td>Steget i processens <code>processbeskrivning.json</code>.</td></tr>
        </tbody>
      </table>
    </div>
  </section>
</template>

<style scoped>
.first { margin-top: 0; }
.order { max-width: 44rem; }
.chain { display: grid; gap: 0.6rem; margin-top: 1.25rem; }
.layer { display: grid; grid-template-columns: 11rem minmax(0, 1fr); gap: 1.25rem; align-items: center; padding: 1rem 1.25rem; border-radius: 12px; border: 1px solid var(--line); border-left: 4px solid var(--lc); background: var(--surface); }
.nm { display: grid; gap: 0.15rem; }
.nm b { font: 600 1.02rem var(--f-display); }
.nm small { color: var(--muted); font-size: 0.82rem; line-height: 1.35; }
.info { display: flex; flex-wrap: wrap; align-items: center; gap: 0.4rem 0.8rem; }
.meta { color: var(--muted); font-size: 0.85rem; display: inline-flex; align-items: center; gap: 0.4rem; flex-wrap: wrap; }
.chip { font: 400 0.78rem/1 var(--f-mono); padding: 0.42rem 0.6rem; border-radius: 7px; background: var(--ls); color: var(--lc); }
.connector { display: flex; align-items: center; gap: 0.6rem; padding-left: 12.25rem; color: var(--faint); font: 500 0.72rem var(--f-mono); letter-spacing: 0.05em; }
.connector::before { content: ""; width: 1px; height: 1.1rem; background: var(--line); }
.after { margin-top: 1.5rem; }
td code, .steps code { overflow-wrap: anywhere; }
@media (max-width: 700px) {
  .layer { grid-template-columns: minmax(0, 1fr); }
  .connector { padding-left: 1.25rem; }
}
</style>
