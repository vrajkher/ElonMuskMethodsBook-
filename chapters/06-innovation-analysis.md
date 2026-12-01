# પ્રકરણ 6: Innovation analysis — કઈ પદ્ધતિ કયો નિર્ણય બદલે

પહેલાં પાંચ પ્રકરણ "શું કરવું" કહે છે. આ પ્રકરણ પૂછે છે: **કયો business નિર્ણય બદલાય છે, અને આપણે ખોટા હોઈએ તો કેવી રીતે ખબર પડે?**

દરેક પદ્ધતિ માટે એક જ ઢાંચો:

1. **નિર્ણય:** આ પદ્ધતિ કયો business નિર્ણય બદલે છે.
2. **Musk નો દાખલો:** તેમણે આ પદ્ધતિ ક્યાં વાપરી, અને તે constraint પર કેમ કામ કરી.
3. **હાલની ધારણા:** આજનો રસ્તો કઈ ધારણા કે constraint પર ઊભો છે.
4. **શું બદલાય:** product, process અથવા market entry માં.
5. **અપેક્ષિત અસર:** customer value, ખર્ચ અથવા capacity પર.
6. **વ્યૂહરચના vs પરિણામ:** શું ધાર્યું હતું અને ખરેખર શું થયું.
7. **નાનો test:** અને કયું પરિણામ નિર્ણય બદલશે.

> નોંધ: Musk ના દાખલા જાહેર સ્રોતો પરથી છે (અંતે યાદી અને [સ્રોત પરિશિષ્ટ](appendix-sources.md)). CA firm અને AccoTechAI પર તેનો ઉપયોગ આ પુસ્તકનું વિશ્લેષણ છે, તેમની સલાહ નહીં.

## એક નજરમાં

| # | પદ્ધતિ | બદલાતો નિર્ણય | Musk નો દાખલો | Test નું નિર્ણાયક માપ |
|---|---|---|---|---|
| 1 | First principles + idiot index | કઈ service પહેલી પસંદ કરવી | SpaceX, 2001–02: rocket નો કાચો માલ ભાવનો ~2% | હાથના કામનો ખર્ચ-હિસ્સો ≥ 75%? |
| 2 | 5-step algorithm (કાઢો, પછી automate) | Code ક્યારે અને કયા step માટે લખવો | Tesla Model 3, 2018: વધારે પડતું automation | કાઢેલાં step માંથી કેટલાં પાછાં ઉમેરવાં પડ્યાં? |
| 3 | Reusability | એક platform કે દરેક client માટે custom | Falcon 9 booster reuse, 2015 થી | નવી firm ની કેટલી files હાલના intake માં ચાલે? |
| 4 | ઝડપી iteration, test article પર | ફેરફાર કેવી રીતે release કરવા | Starship SN8–SN15, 2020–21 | Golden set પર દર અઠવાડિયે સુધારો? |
| 5 | Market entry નો ક્રમ (Master Plan) | શરૂઆતનો ભાવ | Tesla Roadster, 2006–12 | ઝડપ માટે firms પૂરો ભાવ આપશે? |

---

## 1. First principles + idiot index → પહેલી service કઈ?

**નિર્ણય:** કઈ service પહેલી બનાવવી, અને તેમાં 50% ભાવ ખરેખર શક્ય છે કે નહીં.

### Musk નો દાખલો: SpaceX, 2001–02

Musk એ મંગળ mission માટે Russia પાસેથી જૂનાં ICBM ખરીદવાનો પ્રયત્ન કર્યો. ભાવ ઘણો ઊંચો લાગ્યો. તેમણે પૂછ્યું: rocket શેનો બને છે? Aluminium, titanium, copper, carbon fibre. 2012 ના Wired interview માં તેમણે કહ્યું કે કાચા માલનો ખર્ચ સામાન્ય launch ભાવનો **લગભગ 2%** નીકળ્યો.

**Constraint પર કેમ કામ કર્યું:** "Rocket મોંઘું જ હોય" એવી ધારણા હતી. 2% નો આંકડો બતાવે છે કે ખર્ચ physics માં નહીં, બનાવવાની રીતમાં છે. રીત બદલી શકાય. એટલે ખરીદવાને બદલે જાતે બનાવવાનો નિર્ણય લીધો.

### હાલની ધારણા

"CA નું કામ અઘરું છે એટલે મોંઘું છે." અને પ્રકરણ 1 ની પોતાની ધારણા: "Engagement નો 70–80% ભાગ હાથનું કામ છે." આ બીજી ધારણા આપણે હજુ **માપી નથી**.

### શું બદલાય (process)

Service ને લોકપ્રિયતા પરથી નહીં, **ખર્ચના વિભાજન** પરથી પસંદ કરો. દરેક step નો ખર્ચ ₹ માં માપો, મિનિટમાં નહીં. CA ની એક મિનિટ article assistant ની મિનિટ કરતાં મોંઘી છે, અને નિર્ણયની મિનિટ મોટે ભાગે CA ની જ હોય.

### ગણિત: 50% ભાવ ક્યારે શક્ય?

ધારો કે ખર્ચ = નિર્ણય (J) + હાથનું કામ (M), અને J + M = 1. Automation હાથના કામને 80% ઘટાડે, નિર્ણયને નહીં:

- નવો ખર્ચ = J + 0.2 × M = 1 − 0.8 × M
- 50% ભાવે **નુકસાન ન થાય** તે માટે: M ≥ 62.5%
- 50% ભાવે **20% margin** માટે (ખર્ચ ≤ 0.4): M ≥ 75%

એટલે પ્રકરણ 1 નો "70–80%" ખરેખર સીમા પર છે. 70% હોય તો margin ફક્ત ~12% રહે.

### અપેક્ષિત અસર

- **ખર્ચ:** સૌથી મોટો બગાડ પહેલાં કપાય.
- **જોખમ:** ખોટી service પર મહિનાઓ બગડતા પહેલાં ખબર પડે.

### વ્યૂહરચના vs પરિણામ (SpaceX)

| | |
|---|---|
| **વ્યૂહરચના** | સસ્તું નાનું rocket (Falcon 1) નાના satellite માટે. |
| **પરિણામ** | પહેલાં ત્રણ Falcon 1 launch નિષ્ફળ (2006, 2007, 2008). ચોથું 28 Sept 2008 એ સફળ. Falcon 1 એ 2009 માં ફક્ત એક commercial mission કર્યું અને પછી બંધ થયું. ધંધો Falcon 9 અને NASA cargo contract (Dec 2008) થી ચાલ્યો. |
| **શીખ** | First principles એ ખર્ચનું માળખું સાચું શોધ્યું. પણ પહેલું product અને બજાર ખોટું નીકળ્યું. Idiot index બગાડ ક્યાં છે તે બતાવે, ખરીદનાર કોણ છે તે નહીં. |

### નાનો test (2 અઠવાડિયાં)

- **શું:** 5 firms માં 20 GST 2B reconciliation. દરેક step નો સમય stopwatch થી, કોણે કર્યું તેની નોંધ સાથે.
- **દરેક મિનિટને tag:** "હાથનું" (ભેગું કરવું, type, match, client પાછળ દોડવું) અથવા "નિર્ણય" (ITC eligibility, mismatch નો અર્થ, sign).
- **માપ:** ₹ માં હાથના કામનો હિસ્સો (M).

| પરિણામ | નિર્ણય |
|---|---|
| M ≥ 75% | આ service સાથે આગળ વધો. |
| 62.5% ≤ M < 75% | 50% ભાવે નફો પાતળો. ભાવ લક્ષ્ય 60% કરો, અથવા નિર્ણયના કામને પણ ઘટાડવાનો રસ્તો શોધો. |
| M < 62.5% | 50% ભાવે નુકસાન. આ service પહેલી નહીં; TDS return પર એ જ test કરો. |

---

## 2. 5-step algorithm → code ક્યારે લખવો?

**નિર્ણય:** પહેલી service માં કેટલું automate કરવું, અને કયા ક્રમમાં.

### Musk નો દાખલો: Tesla Model 3, 2017–18

Tesla એ Model 3 માટે ભારે automated line બનાવી અને 2017 ના અંત સુધીમાં અઠવાડિયે 5,000 car નું લક્ષ્ય રાખ્યું. Line અટકતી રહી. 13 April 2018 એ Musk એ લખ્યું: *"Excessive automation at Tesla was a mistake. To be precise, my mistake. Humans are underrated."*

ત્યાર પછી robots કાઢ્યા, અને જે step જરૂરી જ નહોતાં તે પણ કાઢ્યાં. Musk એ પોતે (CBS interview અને earnings call માં) એક દાખલો આપ્યો: battery pack પર fiberglass mat મૂકતો robot, જેને તેમણે "fluffer bot" કહ્યો. Robot ને fluff ઉપાડવામાં તકલીફ પડતી હતી. તપાસતાં mat નો આખો step જ બિનજરૂરી નીકળ્યો અને કાઢી નખાયો (Isaacson, 2023 માં પણ વર્ણન). Fremont parking lot માં tent માં એક સાદી નવી assembly line (GA4) ઊભી થઈ. Tesla ના Q2 2018 production update (2 July 2018) પ્રમાણે June ના છેલ્લા અઠવાડિયે લગભગ 5,000 Model 3 બન્યાં.

2021 માં Musk એ 5-step algorithm જાહેરમાં સમજાવી ત્યારે કહ્યું: "I've personally made the mistake of going backwards on all five steps multiple times", અને Model 3 નો દાખલો આપ્યો: પહેલાં automate, પછી ઝડપ, પછી સરળ, અને છેલ્લે કાઢવું.

**Constraint પર કેમ કામ કર્યું:** Bottleneck production rate હતો. જે step જરૂરી જ ન હોય તેને automate કરવાથી ફક્ત નવા અટકવાના મુદ્દા વધે છે. પહેલાં કાઢવાથી line ટૂંકી થઈ, અને પછી જે બચ્યું તે ઝડપી કરી શકાયું.

### હાલની ધારણા

"Firm આજે જે working papers અને checklist બનાવે છે, તે બધું જરૂરી છે, એટલે બધું automate કરો." Automation કંપની માટે આ સૌથી સહેલી ભૂલ છે, કારણ કે code લખવું એ જ આપણું કામ લાગે છે.

### શું બદલાય (process)

Code નો એક પણ line લખતાં પહેલાં:

1. Firm ની checklist ના દરેક step પર એક નામ અને એક કારણ લખો: કઈ કલમ, કયો નિયમ, અથવા client ની કઈ માંગ.
2. જે step નું કારણ ન મળે તે કાઢો.
3. બચેલી checklist **હાથે** 2 અઠવાડિયાં ચલાવો.
4. તે પછી જે step સૌથી વધુ મિનિટ ખાય તે પહેલું automate કરો.

### અપેક્ષિત અસર

- **ખર્ચ:** ઓછો code લખવો અને જાળવવો પડે.
- **Capacity:** પહેલી service વહેલી live થાય.
- **Customer value:** Client પાસેથી ઓછા documents માંગવા પડે.

### વ્યૂહરચના vs પરિણામ (Tesla)

| | |
|---|---|
| **વ્યૂહરચના** | પૂરેપૂરી automated factory; 2017 ના અંત સુધી અઠવાડિયે 5,000. |
| **પરિણામ** | લક્ષ્ય લગભગ છ મહિના મોડું, અને ઓછા automation સાથે પૂરું થયું. ઉકેલ વધુ robots નહીં, પણ કાઢવું અને સાદી line હતો. |
| **શીખ** | Automation ઝડપ વધારે, પણ ત્યારે જ જ્યારે step જરૂરી હોય. |

### નાનો test (4 અઠવાડિયાં, ઓછામાં ઓછો code)

- **શું:** 5 firms ની GST 2B checklist ભેગી કરો. દરેક step માટે firm ના partner ને કારણ પૂછો. કારણ વગરનાં step કાઢો.
- **ચલાવો:** ટૂંકી checklist થી 30 GSTIN હાથે, દરેક CA ની review સાથે.
- **માપ:** (a) ભૂલનો દર, જૂની checklist ની સરખામણીએ; (b) કેટલાં કાઢેલાં step પાછાં ઉમેરવાં પડ્યાં; (c) GSTIN દીઠ મિનિટ.

| પરિણામ | નિર્ણય |
|---|---|
| ભૂલ ન વધી, અને 0 step પાછાં ઉમેર્યાં | પૂરતું કાઢ્યું નથી. વધુ step કાઢી ફરી ચલાવો. |
| ભૂલ ન વધી, અને ~10% step પાછાં ઉમેર્યાં | યોગ્ય સ્તર. હવે સૌથી મોંઘું step automate કરો. |
| ભૂલ વધી | જે step કાઢવાથી ભૂલ આવી તે પાછું ઉમેરો અને તેને rule spec માં test case બનાવો. |

---

## 3. Reusability → એક platform કે custom કામ?

**નિર્ણય:** દરેક firm ના format અને process પ્રમાણે custom setup કરવો, કે બધા clients ને એક જ intake, schema અને rules engine પર લાવવા. અને બચતનો ફાયદો કોને મળે.

### Musk નો દાખલો: Falcon 9 booster reuse

Rocket દરેક launch પછી ફેંકી દેવાતું. એટલે launch નો મોટો ખર્ચ hardware હતો. SpaceX એ booster પાછું ઉતારીને ફરી ઉડાડવાનું નક્કી કર્યું. Musk એ કહ્યું હતું કે લાંબા ગાળે ખર્ચમાં ઘટાડો "probably in excess of a factor of 100" હોઈ શકે.

- પહેલું landing: 21 Dec 2015.
- પહેલું reflight: 30 March 2017 (SES-10).
- ત્યાર પછી એક-એક booster 20 થી વધુ વાર ઊડ્યું છે.

**Constraint પર કેમ કામ કર્યું:** Constraint "દરેક flight નવું hardware માંગે" હતો. Reuse એ constraint ને જ દૂર કર્યો. પણ reuse ત્યારે જ ફાયદો આપે જ્યારે flights ઘણી હોય. SpaceX એ Starlink થી પોતાની માંગ જાતે ઊભી કરી, અને મોટા ભાગની Falcon 9 flights Starlink માટે છે.

### હાલની ધારણા

"દરેક CA firm અલગ છે; Tally નું version, Excel નો format અને working paper બધું અલગ. એટલે દરેક માટે થોડું custom કરવું પડશે." આ સાચું હોય તો દરેક નવો client નવું hardware છે, અને ખર્ચ ક્યારેય ઘટશે નહીં.

### શું બદલાય (product)

- એક standard ledger schema (પ્રકરણ 2). Client નો data intake માં schema માં બદલાય; schema ક્યારેય client પ્રમાણે ન બદલાય.
- Custom કામ "ના", અથવા અલગ setup fee સાથે.
- **Market:** શરૂઆતમાં એવો segment પસંદ કરો જેના input સરખા હોય (જેમ કે ફક્ત Tally Prime વાપરતી firms).
- **શરૂઆતની volume:** AccoTechAI ની પોતાની firm નથી, એટલે 3–5 design partner firms (પ્રકરણ 0, 4) આપણું Starlink છે. તેમનું કામ queue ને ભરેલી રાખે.

### અપેક્ષિત અસર

- **Capacity:** નવી firm onboard કરવાનો સમય દિવસો થી કલાકો.
- **ખર્ચ:** GSTIN દીઠ ખર્ચ volume સાથે ઘટે.
- **Customer value:** દરેક client ને બીજા બધા clients ની સુધારણા (નવા test cases) નો ફાયદો મળે.

### વ્યૂહરચના vs પરિણામ (SpaceX)

| | |
|---|---|
| **વ્યૂહરચના** | Reuse થી launch નો ખર્ચ ઘણો ઘટશે. |
| **પરિણામ** | SpaceX નો પોતાનો ખર્ચ અને launch rate બદલાયાં. પણ customer નો Falcon 9 list ભાવ ઘટ્યો નહીં: March 2022 માં $62M થી $67M થયો (SpaceX એ inflation કારણ આપ્યું). બચતનો મોટો ભાગ margin, વધુ flights અને Starlink માં ગયો. |
| **શીખ** | Reuse ખર્ચ ઘટાડે છે. એ બચત ભાવમાં આપવી કે નહીં તે **અલગ નિર્ણય** છે. આપણે 50% ભાવનું વચન આપ્યું છે, એટલે એ નિર્ણય પહેલેથી લીધો છે; પણ તેને ખર્ચ ઘટ્યા પછી જ પૂરો કરી શકાય. |

### નાનો test (client 2 થી 5 onboard કરતી વખતે)

- **નિયમ:** Client 2 થી 5 માટે એક પણ custom code નહીં. જે ન ચાલે તેની ફક્ત નોંધ.
- **માપ:** (a) નવી firm ની કેટલી % files હાલના intake માં સીધી ચાલી; (b) onboarding ના કલાક; (c) 10 અને 50 GSTIN પર GSTIN દીઠ ખર્ચ.

| પરિણામ | નિર્ણય |
|---|---|
| ≥ 80% files ચાલી, onboarding ≤ 8 કલાક | Platform model સાચું. વધુ firms ઉમેરો. |
| 80% થી ઓછી files ચાલી | Segment સાંકડો કરો (એક software, એક પ્રકારની firm), અથવા setup fee રાખો. |
| 50 GSTIN પર ખર્ચ 10 GSTIN કરતાં ઓછો નથી | Reuse આપણો lever નથી. ખર્ચ બીજે છે (જેમ કે client પાછળ દોડવું). ત્યાં ધ્યાન આપો. |

---

## 4. ઝડપી iteration → ફેરફાર કેવી રીતે release કરવા?

**નિર્ણય:** નવા rules, prompts અને agents ક્યાં અને કેટલી ઝડપથી test કરવા, અને નિષ્ફળતા ક્યાં ચાલે.

### Musk નો દાખલો: Starship SN8–SN15, 2020–21

SpaceX એ ઉપર જઈ, ફરી, પાછા ઉતરવાનો test સસ્તા prototype પર વારંવાર કર્યો:

| Prototype | તારીખ | પરિણામ |
|---|---|---|
| SN8 | 9 Dec 2020 | Landing વખતે તૂટ્યું |
| SN9 | 2 Feb 2021 | Landing વખતે તૂટ્યું |
| SN10 | 3 March 2021 | ઉતર્યું, થોડી મિનિટ પછી ફાટ્યું |
| SN11 | 30 March 2021 | ઉડાન દરમિયાન ફાટ્યું |
| SN15 | 5 May 2021 | સફળ landing |

**Constraint પર કેમ કામ કર્યું:** આ landing ની રીત નવી હતી. Simulation બધું ન કહી શકે. દરેક prototype સસ્તું હતું, તેમાં માણસ કે customer નો માલ નહોતો. એટલે નિષ્ફળતા ફક્ત માહિતી હતી, નુકસાન નહીં.

### હાલની ધારણા

બે ઊંધી ધારણાઓ, બંને ખોટી:

- "Tax માં ભૂલ ન ચાલે, એટલે ધીમે ધીમે, પૂરું થાય પછી જ બદલો." આનાથી શીખવાની ઝડપ મરી જાય.
- "Startup છીએ, ઝડપથી live કરો." આનાથી client ને penalty મળે (પ્રકરણ 4).

### શું બદલાય (process)

Starship નો સાચો પાઠ: **નિષ્ફળતા test article પર, customer પર નહીં.**

- **Golden set:** ગયા quarters ના, પહેલેથી CA એ sign કરેલા, 200 GSTIN-month નો data અને સાચા જવાબ. આ આપણું test article છે.
- **Shadow mode:** દરેક નવો ફેરફાર પહેલા golden set પર ચાલે. ત્યાં જેટલું તૂટવું હોય તૂટે.
- **અઠવાડિયે એક release** golden set પર, પણ client ને જતું દરેક output CA ની sign પછી જ.

### અપેક્ષિત અસર

- **Capacity:** સુધારાની ઝડપ વધે, client નું જોખમ વધ્યા વગર.
- **ખર્ચ:** ભૂલ client પહેલાં પકડાય, એટલે rework ઓછું.
- **Customer value:** Sign થયેલા output ની ગુણવત્તા સ્થિર રહે.

### વ્યૂહરચના vs પરિણામ (Starship)

| | |
|---|---|
| **વ્યૂહરચના** | ઝડપી prototype થી landing શીખવું; Musk એ 2021 માં જ orbital પ્રયત્નની વાત કરી હતી. |
| **પરિણામ** | Landing પાંચ મહિનામાં, પાંચમા પ્રયત્ને શીખાયું. પણ પહેલી પૂરી stack ની ઉડાન 20 April 2023 એ થઈ અને તે પણ નિષ્ફળ ગઈ. |
| **પછીનું પરિણામ** | Iteration ચાલુ રહ્યું: 13 October 2024 એ (Flight 5) Super Heavy booster ને launch tower ના "chopsticks" arms એ હવામાં પકડ્યું. એટલે પદ્ધતિ કામ કરી, પણ મૂળ તારીખો કરતાં ઘણી મોડી. |
| **શીખ** | Component સ્તરે iteration ઝડપી શીખવે છે. આખી system ની તારીખ માટે તે વચન નથી. Client ને તારીખ iteration ની ઝડપ પરથી નહીં, golden set ના પરિણામ પરથી આપો. |

### નાનો test (4 અઠવાડિયાં)

- **શું:** Golden set બનાવો. દર અઠવાડિયે એક release.
- **માપ:** Golden set પર (a) ચોકસાઈ, (b) CA ની review મિનિટ, (c) confidence threshold થી નીચેની entries જે ખરેખર ખોટી હતી તેનો હિસ્સો.

| પરિણામ | નિર્ણય |
|---|---|
| 4 માંથી 3 અઠવાડિયામાં સુધારો | Weekly cadence ચાલુ રાખો. |
| 3 અઠવાડિયાં કોઈ સુધારો નહીં | Iteration bottleneck નથી. Input data ની ગુણવત્તા અથવા rule spec ને જુઓ. |
| કોઈ release golden set ની ચોકસાઈ ઘટાડે | Release રોકો. Golden set ને release gate બનાવો. |
| 2 અઠવાડિયાં સતત golden set પર કોઈ material ભૂલ નહીં | Shadow થી live (CA sign સાથે) પર જાઓ. |

---

## 5. Market entry નો ક્રમ → શરૂઆતનો ભાવ

**નિર્ણય:** પહેલા દિવસથી 50% ભાવે વેચવું, કે શરૂઆત બજાર ભાવની નજીક ઝડપ (speed) વેચીને કરવી અને ખર્ચ ઘટે તેમ ભાવ ઘટાડવો.

### Musk નો દાખલો: Tesla નો 2006 Master Plan

2006 ના "Secret Master Plan" blog post માં ક્રમ હતો: પહેલાં મોંઘી sports car, તેના પૈસાથી સસ્તી car, તેના પૈસાથી એનાથી પણ સસ્તી car.

**Constraint પર કેમ કામ કર્યું:** નવી technology ની શરૂઆતમાં unit cost ઊંચો હોય. ઓછી volume માં સસ્તી car દરેક unit પર નુકસાન કરે. મોંઘા segment માં ઊંચો ભાવ એ ઊંચો ખર્ચ ઝીલી શકે, અને તેમાંથી શીખવા અને આગળ વધવાના પૈસા મળે.

### હાલની ધારણા

પ્રકરણ 5: "બજાર ભાવથી અડધો, unit દીઠ." પણ શરૂઆતમાં આપણી મિનિટ હજુ 80% ઘટી નથી. એટલે 50% ભાવ પહેલા દિવસે નુકસાન છે, જેમ Tesla ની સસ્તી પહેલી car હોત.

### શું બદલાય (market entry)

- **પહેલી offer:** બજાર ભાવની નજીક, પણ 24 કલાકમાં turnaround અને client પાસે ઓછા સવાલ. એટલે ભાવ નહીં, **ઝડપ** વેચો.
- **ભાવ ઘટાડાનો નક્કી નિયમ:** GSTIN દીઠ મિનિટ જેટલી ઘટે, ભાવ તે પ્રમાણે ઘટે, ત્યાં સુધી કે 50% સુધી પહોંચે. આ નિયમ firms ને પહેલેથી કહો.
- **Design partners:** 2–3 firms ને જ 50% ભાવ, એ શરતે કે તેઓ data અને feedback આપે.

### અપેક્ષિત અસર

- **ખર્ચ / cash:** પહેલા unit થી નુકસાન નહીં.
- **Customer value:** શરૂઆતમાં ઝડપ, પછી ભાવ. બંનેનું વચન માપી શકાય તેવું.
- **જોખમ:** જો firms ફક્ત ભાવ જ જુએ, તો શરૂઆત ધીમી.

### વ્યૂહરચના vs પરિણામ (Tesla)

| | |
|---|---|
| **વ્યૂહરચના** | Roadster → સસ્તી Model S → સસ્તી Model 3. NYT DealBook (March 2009) પ્રમાણે Tesla ને Model S $50,000 થી ઓછામાં આવવાની આશા હતી. |
| **પરિણામ** | Roadster નો base ભાવ 2009 માં $109,000 થયો, અને કેટલાક પહેલેથી order આપેલા customers માટે પણ ભાવ વધ્યો, જેથી નારાજગી થઈ. ક્રમ અંતે કામ કર્યો અને Tesla mass market સુધી પહોંચી, પણ દરેક પગથિયું ધાર્યા કરતાં મોડું અને મોંઘું આવ્યું. |
| **શીખ** | (1) ક્રમ સાચો હતો. (2) Order લીધા પછી ભાવ વધારવાથી વિશ્વાસ તૂટે છે. એટલે આપણો ભાવ ફક્ત **નીચે** જાય તેવો નિયમ રાખો, અને શરૂઆતનો ભાવ એટલો રાખો કે તેને વધારવો ન પડે. |

### નાનો test (sales pitch, 4 અઠવાડિયાં)

- **શું:** 20 firms, randomly બે જૂથમાં.
  - **Offer A:** બજાર ભાવના 50%, 3 દિવસ turnaround.
  - **Offer B:** બજાર ભાવના 90%, 24 કલાક turnaround, અને લેખિત ભાવ-ઘટાડાનો નિયમ.
- **માપ:** Paid pilot પર sign કરનાર firms નો દર.
- **ગણિત:** Revenue A = 0.5 × conv_A, B = 0.9 × conv_B. Revenue સરખી થાય જ્યારે conv_B ≈ 0.56 × conv_A. પણ B પર પહેલા દિવસથી margin છે અને A પર નુકસાન, એટલે સીમા "અડધો" રાખી છે.

| પરિણામ | નિર્ણય |
|---|---|
| conv_B ≥ conv_A નો અડધો | Offer B થી શરૂ કરો; 50% ભાવ ખર્ચ ઘટ્યા પછી. |
| conv_B < conv_A નો અડધો | આ બજાર ભાવ પર જ ખરીદે છે. Offer A, પણ નુકસાનની મર્યાદા નક્કી કરો (જેમ કે પહેલા 3 મહિના, મહત્તમ N GSTIN). |
| બંનેમાં 2 થી ઓછી firms | સમસ્યા ભાવ નથી, વિશ્વાસ છે. Data security અને CA sign-off ને pitch ના કેન્દ્રમાં લાવો. |

> 10–10 firms નો sample નાનો છે. આ test દિશા બતાવે, સાબિતી નહીં. પરિણામ સીમા પર હોય તો sample બમણો કરો.

---

## આપણી પોતાની યોજના: વ્યૂહરચના, પરિણામ નહીં

આ પુસ્તકના આંકડા હજુ **ધારણાઓ** છે. Musk ના દરેક દાખલામાં વ્યૂહરચના અને પરિણામ અલગ નીકળ્યાં; આપણામાં પણ નીકળશે. કયો test કઈ ધારણાને તપાસે છે:

| પુસ્તકની ધારણા | ક્યાં | સ્થિતિ | કયો test |
|---|---|---|---|
| Engagement નો 70–80% ભાગ હાથનું કામ | પ્રકરણ 1 | માપ્યું નથી | Test 1 |
| હાથના કલાક ~80% ઘટી શકે | પ્રકરણ 5 | માપ્યું નથી | Test 2 અને 4 |
| 50% ભાવે નફો | પ્રકરણ 5 | Test 1 ના M પર આધાર | Test 1 અને 5 |
| Intake, queue અને console દરેક client અને service માં ફરી વપરાય | પ્રકરણ 2 | માપ્યું નથી | Test 3 |
| એ જ દિવસે turnaround | પ્રકરણ 4 | માપ્યું નથી | Test 4 અને 5 |

## Test નો ક્રમ

| અઠવાડિયું | Test |
|---|---|
| 1–2 | Test 1: ખર્ચનું વિભાજન. M < 62.5% હોય તો અહીં જ service બદલો. |
| 3–6 | Test 2: કાઢો અને હાથે ચલાવો. સાથે Test 5: sales pitch. |
| 5 થી | Test 4: golden set અને weekly release. |
| Client 2–5 | Test 3: custom code વગર onboarding. |

દરેક test નો એક માલિક, એક આંકડો, અને પહેલેથી લખેલો નિયમ: "આ પરિણામ આવે તો આ નિર્ણય." પરિણામ જોયા પછી નિયમ ન બદલો.

## સ્રોત

- Chris Anderson, "Elon Musk's Mission to Mars", *Wired*, Oct 2012 — rocket નો કાચો માલ ~2%. https://www.wired.com/2012/10/ff-elon-musk-qa/
- Elon Musk, X/Twitter post, 13 April 2018 — "Excessive automation at Tesla was a mistake." Bloomberg અને LA Times માં નોંધાયેલું.
- Tesla, Q2 2018 vehicle production and deliveries update, 2 July 2018.
- Walter Isaacson, *Elon Musk*, Simon & Schuster, 2023 — Model 3 production અને 5-step algorithm.
- Everyday Astronaut, Starbase tour with Elon Musk, Aug 2021 — 5-step algorithm અને "going backwards on all five steps" નું વિધાન.
- Space.com, "SpaceX catches giant Starship booster with 'Chopsticks' on historic Flight 5", Oct 2024.
- "SpaceX reusable launch system development program", Wikipedia — "factor of 100" નું વિધાન અને reuse ની તારીખો.
- Michael Sheetz, "SpaceX raises prices for launches and Starlink due to inflation", *CNBC*, 23 March 2022.
- Elon Musk, "The Secret Tesla Motors Master Plan (just between you and me)", Tesla blog, 2 Aug 2006.
- "The Roadster Points the Way for Tesla Motors", *NYT DealBook*, 23 March 2009.

## આગળ

આ tests ને પહેલા 90 દિવસના કામમાં કેવી રીતે ગોઠવવા તે [પ્રકરણ 7](07-first-90-days.md) માં છે.
