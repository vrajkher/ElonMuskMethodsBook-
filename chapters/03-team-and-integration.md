# પ્રકરણ 3: Team અને integration

## કોને શેના માટે વાપરવું

| કોણ | શું કામ | કેવી રીતે |
|---|---|---|
| **CA/CMA** | નિયમ નક્કી કરે, છેલ્લી sign કરે | દરેક નિયમ "input → સાચો જવાબ" રૂપે test case સાથે લખે; ફક્ત શંકાવાળી entry તપાસે |
| **Software engineer** | Portal, database, queue, Tally/GST portal સાથે જોડાણ | CA ના નિયમને code માં ફેરવે; data security સંભાળે |
| **AI engineer** | AI ની ચોકસાઈ | Prompt, test set, confidence score બનાવે; દર અઠવાડિયે accuracy માપે |
| **AI (LLM)** | ગંદા data ને સાફ કરવો | PDF, invoice, bank statement વાંચી એક format માં મૂકે; draft લખે |
| **AI agents** | એક agent = એક કામ | Reconciliation agent, classification agent, notice-draft agent; દરેક પોતાનું step કરી આગળ મોકલે |

## Musk કેવી રીતે hire કરે છે (documented)

- **Degree નહીં, "evidence of exceptional ability".** Musk એ ઘણી વાર કહ્યું છે કે તેઓ college degree નહીં, અસાધારણ ક્ષમતાનો પુરાવો જુએ છે.
- **એક સવાલ.** તેમનો જાણીતો interview સવાલ: "Tell me about some of the most difficult problems you worked on and how you solved them." તેમનો તર્ક: જેણે ખરેખર સમસ્યા ઉકેલી હોય તે દરેક સ્તરની વિગત કહી શકે; જેણે ફક્ત બાજુમાં ઊભા રહીને જોયું હોય તે થોડા સ્તર પછી અટકી જાય.
- **Leader પોતે engineer.** Musk SpaceX માં CEO ઉપરાંત chief engineer પણ છે. Model 3 ના 2018 ના સંકટમાં તેઓ factory floor પર રહ્યા. Isaacson (2023) પ્રમાણે તેઓ manager પાસે કામની કારીગરી-સ્તરની સમજ માંગે છે.

## Team કેવી રીતે બનાવવી

- **નાની ટીમ, ઊંચી ક્ષમતા.** શરૂઆત 3 જણથી: 1 CA/CMA, 1 AI engineer, 1 software engineer. 10 સામાન્ય માણસ કરતાં 3 ઉત્તમ સારા.
- **Interview માં Musk નો સવાલ, CA firm માટે:**
  - CA ને: "તમે ઉકેલેલો સૌથી અઘરો tax કે audit મુદ્દો કયો? કઈ કલમ, કયો આંકડો, તમે શું તપાસ્યું, અને પછી શું થયું?"
  - Engineer ને: "તમે ઠીક કરેલો સૌથી અઘરો bug કયો? કેવી રીતે શોધ્યો? પહેલો અંદાજ ખોટો કેમ હતો?"
  - દરેક જવાબ પર ત્રણ વાર "પછી?" પૂછો. વિગત ખૂટે ત્યાં અટકો.
- **બે બાજુ સમજનાર શોધો.** Code શીખવા તૈયાર CA અને GST સમજવા તૈયાર engineer સૌથી કીમતી છે.
- **Leader પોતે કામ જાણે.** Team lead ફક્ત manage ન કરે; તે જાતે return ભરી શકે અથવા code લખી શકે.

## Pod: department નહીં, નાની ટીમ

દરેક service line માટે ત્રણ જણનો એક pod:

- **1 CA/CMA:** સાચાપણું અને નિયમનો માલિક.
- **1 AI engineer:** extraction, agents અને accuracy testing નો માલિક.
- **1 software engineer:** pipeline, integration અને console નો માલિક.

Pod પહેલા કામ હાથે કરે, પછી પોતાનો જ દુખાવો automate કરે.

## કામ કેવી રીતે વહેંચવું

- **દરેક કામ પર એક નામ.** "Accounts department" નહીં, એક માણસ જવાબદાર. Musk ના algorithm નું પહેલું પગલું પણ આ જ કહે છે: દરેક requirement સાથે department નું નહીં, **એક માણસનું નામ** હોવું જોઈએ. Department ને સવાલ ન પૂછી શકાય, માણસને પૂછી શકાય.
- **Process નહીં, પરિણામ સોંપો.** "આ code લખો" નહીં; "TDS return ની મિનિટ 120 થી 30 કરો."
- **દરેક service નો એક માલિક.** તે output થી client સુધી આખી જવાબદારી લે.

## Musk નો April 2018 નો email: communication ના નિયમ

Model 3 ના સંકટ દરમિયાન Musk એ Tesla ના કર્મચારીઓને productivity વિશે email મોકલ્યો, જે પછી જાહેર થયો. તેના મુખ્ય મુદ્દા, CA firm માટે:

| Email નો મુદ્દો | AccoTechAI માં |
|---|---|
| મોટી meetings ઓછી કરો, વારંવારની meetings બંધ કરો | Pod ની રોજ 10 મિનિટ standup; બાકી બધું લેખિત |
| જે meeting માં તમારું કામ ન હોય તેમાંથી તરત ઊભા થઈ જાઓ | Client call માં engineer ની જરૂર ન હોય તો તે જોડાય નહીં |
| Acronyms અને અઘરા શબ્દો ન વાપરો | CA ના શબ્દ (ITC, RCM, 26AS) engineer માટે glossary માં; engineer ના શબ્દ CA માટે |
| Communication chain of command થી નહીં, **સૌથી ટૂંકા રસ્તે** | Engineer સીધો CA ને પૂછે, manager મારફતે નહીં |
| કોઈ નિયમ કોઈ સ્થિતિમાં સ્પષ્ટ રીતે મૂર્ખામીભર્યો લાગે, તો નિયમ બદલવો જોઈએ | પણ **કાયદાના** નિયમ નહીં: ફક્ત firm ની અંદરની આદતો |

## Integrate કેવી રીતે કરવું

- **બધા સાથે બેસે.** CA એક રૂમમાં અને engineers બીજામાં, એવું નહીં.
- **Engineer એક અઠવાડિયું CA નું કામ હાથે કરે.** દુખાવો જાતે અનુભવે તો જ સાચું automation બને.
- **એક જ scoreboard.** દીવાલ પર ત્રણ આંકડા: કામ દીઠ મિનિટ, ભૂલનો દર, turnaround time.

## ત્રણ નિયમ જે integration ચલાવે

1. **એક ટેબલ, એક માપ.** ત્રણેય જણ "કામ દીઠ મિનિટ" અને "ભૂલનો દર" પર મપાય, પોતપોતાના output પર નહીં.
2. **કાયદો code માં, prompt માં નહીં.** CA નિયમ test case સાથે લખે, engineer code કરે. AI ફક્ત ગંદા input અને draft સંભાળે.
3. **દરેક સુધારો training data છે.** CA output સુધારે એટલે તે નવો test case બને, અને એ ભૂલ પાછી ન આવે.

## સાવચેતી: Twitter નો દાખલો

October 2022 માં Twitter ખરીદ્યા પછી Musk એ staff આશરે 7,500 થી 1,500 કર્યો (આશરે 80% ઘટાડો; Musk એ BBC ને April 2023 માં કહ્યું). Service ચાલુ રહી, જે "ઘણા ઓછા લોકોથી ચાલી શકે" તે દાવાને ટેકો આપે છે. પણ એ જ સમયે advertisers દૂર ગયા, અને Musk એ પોતે November 2022 માં revenue માં "massive drop" ની વાત કરી.

**પાઠ:** નાની ટીમ ખર્ચ ઘટાડે. પણ જે લોકો client નો વિશ્વાસ સંભાળે છે (CA firm માં: client relationship અને sign કરનાર CA), તેમને કાપવાથી revenue જાય. AccoTechAI માં હાથનું કામ કાપો, ગ્રાહકનો વિશ્વાસ નહીં.
