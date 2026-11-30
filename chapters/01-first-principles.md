# પ્રકરણ 1: First principles અને reverse engineering

## Musk એ first principles ક્યાં વાપર્યા

First principles એટલે: "બીજા આમ કરે છે" પરથી નહીં, પણ કોઈ વસ્તુ ખરેખર શેની બનેલી છે તે પરથી વિચારવું. Musk ના બે જાણીતા દાખલા:

**1. Rocket (2001–02).** Russia પાસેથી જૂનાં ICBM ખરીદવાનો પ્રયત્ન મોંઘો પડ્યો. Musk એ rocket ના કાચા માલ (aluminium, titanium, copper, carbon fibre) નો ખર્ચ ગણ્યો. 2012 ના Wired interview માં તેમણે કહ્યું કે તે સામાન્ય launch ભાવનો **લગભગ 2%** હતો. નિષ્કર્ષ: ખર્ચ physics માં નથી, બનાવવાની રીતમાં છે. એટલે SpaceX એ rocket જાતે બનાવ્યું.

**2. Battery.** લોકો કહેતા કે battery pack $600 પ્રતિ kWh છે અને ઘણો સસ્તો નહીં થાય. Musk એ પૂછ્યું કે battery શેની બનેલી છે (cobalt, nickel, aluminium, carbon, polymer, steel can) અને London Metal Exchange ના ભાવે તેનો ખર્ચ કેટલો. જવાબ: લગભગ **$80 પ્રતિ kWh**. એટલે બાકીનો ખર્ચ જોડવાની રીતમાં છે, અને તે ઘટાડી શકાય.

બંને દાખલામાં એક જ પગલાં:

1. બજાર ભાવ અને "હંમેશાં આમ જ હોય" ને બાજુ પર મૂકો.
2. વસ્તુને તેના મૂળ ઘટકોમાં તોડો.
3. દરેક ઘટકનો સાચો ખર્ચ ગણો.
4. ફરક જેટલો મોટો, એટલી તક મોટી.

## CA firm પર: ખર્ચ ખરેખર ક્યાં છે?

CA/CMA નું કામ અઘરું છે એટલે મોંઘું નથી. તે કલાકોને લીધે મોંઘું છે: data ભેગો કરવો, type કરવો, મેળવવો, તપાસવો અને client પાછળ દોડવું.

- આ પુસ્તકની **ધારણા** છે કે engagement નો આશરે 70–80% ભાગ આવું હાથનું કામ છે.
- ફક્ત 20–30% ભાગ સાચો નિર્ણય (judgment) છે.

આ આંકડો હજુ **માપ્યો નથી**. [પ્રકરણ 6](06-innovation-analysis.md) નો Test 1 તેને બે અઠવાડિયામાં માપે છે. તે સાચો હોય તો જ 50% ભાવ શક્ય છે: હાથના કલાકો લગભગ 80% ઘટે ત્યારે. માણસોને 10% ઝડપી બનાવવાથી તે નહીં થાય.

**CA firm નો "2%":** Rocket માં કાચો માલ હતો; CA firm માં કાચો માલ છે **નિર્ણયની મિનિટ**. Client જે fee આપે છે, તેમાંથી કેટલો ભાગ ખરેખર CA ના નિર્ણય માટે છે? બાકીનો ભાગ "બનાવવાની રીત" છે, અને તે બદલી શકાય.

## First principles: CA નું કામ ખરેખર શું છે?

પરંપરા કાઢી નાખો તો દરેક કામ આ ચાર ભાગનું બનેલું છે:

**Data આવે → નિયમ લાગે → શંકાવાળી entry પર માણસ નિર્ણય લે → sign થયેલું output**

એટલે ચાર જ મશીન જોઈએ:

1. ગંદા documents ને સાફ data માં ફેરવવાની રીત.
2. કાયદાને code તરીકે લાગુ કરવાની રીત.
3. માણસને ફક્ત શંકાવાળી entry બતાવવાની રીત.
4. Filing અથવા report બનાવવાની રીત.

બાકીનું બધું આદત છે, અને આદત કાઢી શકાય.

## Musk ની જેમ પૂછવાના પાંચ સવાલ

આ પુસ્તકનું અનુમાન: Musk CA firm ની કોઈ પણ process જુએ તો આ પ્રકારના સવાલ પૂછે, કારણ કે તેમના documented કામમાં આ જ ઢાંચો દેખાય છે.

| સવાલ | તેનો સ્રોત | CA firm માં ઉદાહરણ |
|---|---|---|
| "આ શેનું બનેલું છે?" | Rocket અને battery | GST return = invoice data + 2B data + matching નિયમ + CA નો નિર્ણય |
| "દરેક ઘટકનો સાચો ખર્ચ કેટલો?" | Idiot index | Return ના ₹ 5,000 માંથી CA ના નિર્ણયની મિનિટ કેટલા ₹ ની? |
| "આ requirement કોણે આપી? નામ શું?" | 5-step algorithm, step 1 | "આ working paper કેમ બને છે?" "Senior એ કહ્યું હતું." "કયા senior? કયા કાયદા હેઠળ?" |
| "આ step કાઢી નાખીએ તો શું તૂટે?" | 5-step algorithm, step 2 | Client ને દર મહિને ત્રણ reminder email; એક પૂરતો? |
| "ભૌતિક (અહીં: કાયદાકીય) મર્યાદા શું છે?" | First principles | Due date, sign અને documents રાખવાની ફરજ કાયદો માંગે છે; ત્રણ સ્તરની review નહીં |

## Reverse engineering: output થી પાછળ ચાલો

> નોંધ: "Reverse engineering" આ પુસ્તકનો શબ્દ છે, Musk નો documented શબ્દ નથી. વિચાર એ જ છે: અંતિમ જરૂરિયાતથી શરૂ કરો અને જે તેને ન જોઈએ તે ન બનાવો.

Architecture ઉપરથી નીચે design ન કરો. છેલ્લા sign થયેલા output થી શરૂ કરો અને દર વખતે પૂછો: "આના માટે શું જોઈએ?"

### ઉદાહરણ: GST 2B reconciliation

1. **Output:** matched/unmatched report અને ITC claim નો આંકડો, CA ની sign સાથે.
2. **એના માટે શું જોઈએ?** દરેક purchase invoice પર tag: matched, mismatched, અથવા missing.
3. **એના માટે શું જોઈએ?** Purchase register અને 2B data એક જ format માં.
4. **એના માટે શું જોઈએ?** Tally export, Excel, PDF અને portal JSON માંથી data કાઢવો.

દરેક જવાબ એક module બને છે. Output ને જે ન જોઈએ તે module ક્યારેય ન બનાવો.

## Musk ના દાખલામાંથી એક ચેતવણી

First principles એ SpaceX માટે ખર્ચનું માળખું સાચું શોધ્યું. પણ પહેલું product, Falcon 1, પહેલાં ત્રણ launch માં નિષ્ફળ ગયું (2006, 2007, 2008), અને ચોથા સફળ launch પછી પણ તેનું બજાર બહુ નાનું નીકળ્યું. ધંધો Falcon 9 અને NASA ના cargo contract થી ચાલ્યો.

**પાઠ:** First principles બતાવે છે કે બગાડ **ક્યાં** છે. ગ્રાહક **કોણ** છે અને શું ખરીદશે, તે ફક્ત બજારમાં test કરીને ખબર પડે ([પ્રકરણ 6](06-innovation-analysis.md), Test 5).

## આગળ

આ module ને layer માં કેવી રીતે ગોઠવવા તે [પ્રકરણ 2](02-architecture.md) માં છે.
