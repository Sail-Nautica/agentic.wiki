# Grade: 100/100

# HW3

## Baseline

**Question:** How do the riverfolk cope with feeling lonely during the heavy rain season?

**Answer:** During the heavy rain season, the riverfolk combat loneliness by fostering deep communal bonds through shared indoor activities. They gather in interconnected houseboats or communal stilt structures to engage in storytelling, traditional music sessions, and collaborative handicrafts like weaving or net-mending. By lighting communal oil lamps and sharing hearth-cooked meals, they transform the isolation of the rain into an opportunity for intimate social connection. Additionally, the practice of visiting neighbors via small, covered skiffs remains a vital cultural ritual that ensures no household remains fully sequestered during the inclement weather.

**Explanation:** The fresh appID has no earlier conversation stored under it, so the model had nothing about the kingdom to work from. It filled the gap with a believable but invented picture of river life: houseboats, net-mending, covered skiffs. The lantern passing and betel-nut tea never come up, which shows that the model doesn't know these facts on its own.

## Experiment 1

**Question:** How do the riverfolk cope with feeling lonely during the heavy rain season?

**Answer:** During the long rainy season when travel becomes difficult, the highland villages maintain their spirits by passing lanterns from hand to hand along the adjoining balconies and sharing spiced betel-nut tea.

**Explanation:** This is the same question as the baseline, but now the kingdom's conversations are stored under the appID. The question says “lonely” and “heavy rain season”, while the original message talks about “long rains” and keeping “spirits up”. The two share almost no wording, but they mean nearly the same thing, so searching by meaning found it. That message was sent at the very start of the conversation, too far back to be in the recent history, so the answer had to come from long-term memory. The model even answered about the highland villages instead of the riverfolk I asked about, because that is who the remembered message describes.

## Experiment 2

**Question:** What are the spice taxes at the central dock?

**Answer:** Merchants at the central dock pay three bronze coins per crate of nutmeg and five bronze coins per crate of cardamom in spice taxes.

**Explanation:** The question is close to what was originally said about the dock, so the spice tax message was an easy match. The answer gives the two tax amounts and nothing else. The festival and fishing limit messages came from the same part of the conversation, but they aren't about spice taxes, so they didn't find their way into the answer. Only bringing back what fits the question keeps unrelated memories from using up the limited space the model gets.

## Experiment 3

**Question:** When the rains feel endless and travel stops, what do our highland villages do to keep their spirits up? And has the pontoon bridge opened yet?

**Answer:** When the long rains settle in and travel stops, our highland villages keep their spirits up by passing lantern lights hand to hand along the adjoining balconies and sharing spiced betel-nut tea. Regarding the bridge, the new pontoon bridge has not yet opened; Ferryman Anloh has announced that it will open the day after the Mango Moon festival, initially restricted to foot traffic only.

**Explanation:** I asked two questions at once, about things that came up at very different points in the conversation. The lantern and tea custom was mentioned at the start of the conversation, so the original message could only come back through long-term memory. I had also just asked about the custom in Experiment 1, though, so that question and its answer were still in the recent conversation, and the model could have used either one. The bridge announcement was recent enough to still be in the part of the conversation that is always sent to the model. The model gets the recent conversation and whatever is found in long-term memory together, so it could cover both questions in one answer. The answer did leave out that the foot traffic limit lasts until the cables are tensioned, and only said “initially”, probably because I only asked whether the bridge had opened.

## Experiment 4

**Question:** What remedy do weavers in the village of Kiri use for sore wrists after long shifts?

**Answer:** The weavers of Kiri use warm lemongrass poultices to soothe their sore wrists after finishing long shifts.

**Explanation:** Three stored messages are about sore wrists, and two of them are traps. The one about Kiri's potters shares words with my question, like the village name, but is about the wrong craft. The one about Khlongluwad's weavers is close in meaning, but is about the wrong village. Only the lemongrass message fits both in wording and in meaning, so using the two kinds of search together favored it over either trap. The model gave the right remedy without mixing in the ginger oil or the jasmine saltwater.

## Experiment 5

**Question:** Which stall in the lower market was assigned to Saree under permit PMT-88A?

**Answer:** Weaver Saree was assigned to Stall 14 in the lower market under permit PMT-88A.

**Explanation:** With the embedding model turned off, the app could no longer search by meaning, only by matching words. That was enough here because the question includes “Saree” and the permit number PMT-88A, which is an exact label that hardly appears anywhere else. Krian's permit message is similar, but it has a different name, number, and location, so it didn't confuse the answer. Exact names and codes are where word matching works well, even by itself. The answer didn't mention the lotus canal, even though it is in the same message as the stall and permit, probably because I only asked which stall it was.

## Experiment 6

**Question:** How often do the royal watchmen change shift?

**Answer:** The royal watchmen change shifts every four hours at the high stone bridges.

**Explanation:** Searching by meaning was still off, so the app had to find this one from shared words. I asked how often the watchmen “change shift”, but the original message says they “rotate every four hours”. The words “royal watchmen” are in both, and that was enough to find the message. Once the model had it, it could work out that rotating and changing shifts are the same thing. The search only had to find the right message, and the model handled the difference in wording.

## Experiment 7

**Question:** What’s the story with the customs house?

**Answer:** The customs house acts as the primary authority for cargo oversight, requiring every manifest to be stamped at the tidal gate before goods can depart the harbor. During the festival week, operations are extended, but wait times often stretch to a full tide cycle. Additionally, the festival procession route is scheduled to pass directly by the building, and the clerk has issued a standing ruling that bans the durian vendor from operating within fifty paces of the premises.

**Explanation:** The complaint about the full tide cycle wait never says “customs house”. It only says “They”, because the message before it had already named the place. Word matching on the original message alone would have missed it. When that turn was saved, though, a summary was saved with it that replaced “They” with the actual name, and the search looks at the summaries too. That is how the complaint ended up in the answer next to the manifest stamping rule. My question was also very open-ended, so the answer pulled in other details connected to the customs house, like the procession route and the durian vendor.
