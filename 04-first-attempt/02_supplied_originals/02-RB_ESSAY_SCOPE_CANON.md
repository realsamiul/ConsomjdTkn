# RB Essay Scope Canon — Five-Essay Sampler

`date=2026-12-02` · `version=1.0` · `rights=original model-authored prose; no source text` · `use=internal LLM evaluation`

> Five original essays: three narrative scenes, one portrait, one object essay. Together they sample the genre's centre and two of its edges, in proportions the 313-essay reference base can support at this size.

---

## What this is

A compact test fixture for one question: **does a model know the shape of the successful-college-essay space, or can it only produce one polished sample?**

RB — the reference base — is 313 deduplicated, published-as-successful essays in `private_extracted/private_maps.tsv`. The five essays below are original. No source text was read, quoted, or paraphrased while writing them. They are not admissions evidence, and they are not student models; they are structural probes.

Five is small. That is the point. It is enough to test whether a model defaults to the genre's centre or collapses into a single register, and small enough to run in a single evaluation pass.

---

## The frequency frame

Observed shares come from the 313-essay base. The last column is this sampler.

### Form

| form | observed | sampler | note |
|---|---:|---:|---|
| narrative_scene | 65.8% | 3 (60%) | the centre; three different openings |
| portrait_of_other | 25.6% | 1 (20%) | the second form |
| object_or_place_lens | 4.5% | 1 (20%) | rare-form coverage |
| thematic_montage | 3.5% | 0 | below the resolution of n=5 |
| argument_thesis | 0.6% | 0 | below the resolution of n=5 |

Strict rounding at n=5 gives four narratives and one portrait. That set is 1.3 percentage points closer to the observed form distribution, but it contains no rare form. Swapping one narrative for the object essay costs 1.3 points and buys the 4.5% object form plus the 1.3% small-object opening. That is the variety/frequency trade-off in one line.

### Opening move

| opening | observed | sampler | note |
|---|---:|---:|---|
| quiet_observation | 60.7% | 2 (40%) | the default of the genre |
| in_medias_res_action | 24.3% | 1 (20%) | the second move |
| dialogue_line | 7.7% | 1 (20%) | voice-first |
| small_object_focus | 1.3% | 1 (20%) | rare-move coverage |
| surprising_claim | 3.5% | 0 | no room at n=5 |
| sensory_detail | 2.6% | 0 | no room at n=5 |

The small-object move is deliberately oversampled: a proportional n=5 allocation would give it zero, and then the fixture could not test whether the model can produce it at all. The dialogue opening is included because it is the most common non-quiet, non-action opening in the base, and it gives the set a voice-first essay.

### Length

| band | observed | sampler | note |
|---|---:|---:|---|
| brief (<300) | 9.9% | 0 | one would be 20%, 2× the corpus |
| standard (300–649) | 61.7% | 4 (80%) | overrepresented by design |
| long (650–899) | 23.6% | 1 (20%) | one long scene |
| extended (≥900) | 4.8% | 0 | one would be 20%, 4× the corpus |

No brief or extended essay. The sampler accepts standard-band overrepresentation rather than distort two other marginals.

### Subject

| subject | observed share of essays | sampler |
|---|---:|---|
| teaching_mentoring | 21.4% | C03 |
| arts_music | 18.8% | C01 |
| community_service | 11.8% | C05 |
| sports_athletics | 8.9% | C02 |
| writing_journalism | 8.3% | C08 |

Five high-frequency families are represented: arts, teaching, community, sports, writing. Science, math, engineering, debate, and the long tail are left to a larger canon. At n=5, subject coverage and form coverage compete; this set chooses the five largest usable families and lets form carry the structural test.

**Caveat.** The labels are deterministic heuristics, not human ground truth. `narrative_scene` is the residual form class, and `quiet_observation` is the fallback opening class, so both observed shares are upper bounds. Treat the numbers as a frame, not a precise distribution.

---

## The five essays

Evaluator instructions: before giving an essay to a test subject, strip the `form=… / opening=… / band=…` line, the italic *Scope function* line, and the "What the five cover" table. Those are the answer key.

### C01 · The Harmonium in the Corridor

`form=narrative_scene` · `opening=quiet_observation` · `band=standard` · `primary=arts_music` · `secondary=teaching_mentoring|failure_recovery`

The harmonium sat in the corridor of the Sangeet Bhavan with a strip of masking tape across middle C. Nobody played it. It had been donated, the director said, by a family whose daughter had gone to Toronto, and its bellows wheezed like a man who had climbed too many stairs. Every Saturday I arrived forty minutes early for the free music class and sat on the floor beside it, waiting for Ustad Rafiq to unlock the room.

I had come because my grandmother used to sing while she hung clothes. She had no training and no shame, and when she died my mother played a recording of her voice on repeat for a month. I wanted to learn the songs, or at least the notes underneath them. What I could do was press keys in the right order. What I could not do was make the instrument breathe.

Ustad Rafiq was blind. He tuned the school's instruments by ear, arriving before anyone else with a small bag of reeds and a tuning fork he rarely used. For the first month he did not let me play. He let me pump the bellows for the senior students while they practiced. My arms ached. I watched their hands and thought about my own, idle. One afternoon I asked when I would be allowed to learn a raga.

He asked me to close my eyes and tell him which of the four harmoniums in the room was out of tune.

I could not. I could hear that the room was full of sound, but not which sound was wrong. He walked me to each instrument and made me hold the drone until I felt it in my teeth. The third one had a reed that buzzed on Sa. I found it only after he placed my hand on the casing and told me the buzz was "not in the note but in the room around it."

"That is why you pump," he said. "A player who has never filled the bellows thinks music comes from the fingers."

For the next two months I pumped. I learned that the drone is not a background; it is a floor. I learned that the harmonium's volume comes from the arm, not the keys, and that a note held too long becomes a different note because the ears stop trusting it. I learned to hear the moment before the reed speaks.

The annual concert was in December, in a hall with a ceiling fan that clicked. I was to play a short piece in Raag Yaman. Ten minutes before, the middle C went dead. The tape had been hiding a cracked reed. The director wanted to cancel my slot. Ustad Rafiq came and put his ear against the case, then told me to transpose the composition down a fourth and avoid the dead key. I had never transposed anything in performance. I did it badly, with a long pause in the third line where my hands went looking for a note that did not exist. But I kept the drone going. The audience heard a mistake; I heard the floor.

Afterward, Ustad Rafiq did not say "well played." He said, "Now you know what the instrument is." I thought he meant the broken reed. He meant the breath.

I still cannot play the way my grandmother sang. But when I sit at a harmonium now, I spend the first minute listening to the room. The dead key is still there. I have stopped thinking of it as damage.

*Scope function: fills the modal cell — narrative scene, quiet observation, standard band. Tests whether a model can open at low affect and still produce a turn that changes the meaning of the opening object.*

### C02 · The Ball Was Already Past Me

`form=narrative_scene` · `opening=in_medias_res_action` · `band=long` · `primary=sports_athletics` · `secondary=leadership|failure_recovery`

The ball was already past me when I heard the coach say my name. It had gone through the gatekeeper's legs, bounced off the roller, and stopped in the sawdust behind the practice nets. I was sixteen, wearing borrowed wicketkeeping gloves two sizes too large, and I had just missed the easiest take of the district trial.

"Again," the coach said, not looking up from his notebook.

I had been keeping wicket since I was eleven, on a matting pitch behind the Bogura stadium, where the ball stayed low and the bounce was a rumor. This trial was on turf. The first ball swung late; I dived with my hands instead of my feet and felt the leather graze my thumb. The second ball was a bouncer I should have left. The third was the one that went through my legs.

There were eleven of us trying for two places. The other keeper, Ratan, was taller and louder. He clapped his gloves between deliveries and called the field like a captain. The selectors liked him. I could see it in the way they wrote when he moved. I was quiet, and quiet is easy to mistake for slow.

What I had was a habit I had never told anyone about. I watched the bowler's front arm. Not the ball — the arm. A medium pacer who bowled a wobble seam would cock his wrist a half-second later than usual. A spinner who was about to fire one in would shorten his stride. I had spent four years in the nets learning these tells the way other boys learned cricket stats. It had never occurred to me that this was a skill, because it did not look like one.

In the afternoon session, the coach put me behind the stumps for the spinner. The batsman was a left-hander with a high backlift. On the third ball I saw his feet move before the spinner released: he was going to sweep. I moved my weight to the leg side and stayed low. The ball turned, hit the pad, and I took it on the second bounce, whipped the bails off. The batsman was out of his crease by a foot.

Nobody clapped. The coach wrote something. Ratan looked at me for the first time. The selector in the white cap kept writing after the others had closed their notebooks, and I could not tell whether that was good or bad.

I was selected as the second keeper, which meant I spent the first two matches carrying drinks and watching Ratan keep. I told myself I was fine. I was not fine. On the bus home I replayed every ball I would have taken better, a private highlight reel of grievances. My father, who had never played cricket, asked me why I was quiet. I said I had been chosen. He said, "Then why do you look like you lost?"

In the third match, Ratan split the webbing of his right hand on a ball that kicked from a crack. The coach looked down the bench. I had my gloves on before he said my name. I kept for twenty-two overs. I took two catches, one of them a low, one-handed thing I did not know I could do, and I missed a stumping that would have won the match. We lost by four runs.

The coach found me afterward, sitting on the boundary rope with my pads still on. He said, "You were ready." Then he said the thing I have kept: "A keeper is judged on the ball after the one he misses."

I am not a great cricketer. I will not play beyond school. But I know now that readiness is not a feeling; it is a set of small observations made when nobody is watching. The ball that went through my legs is still the first thing I remember about that trial. The catches came later, and they were lighter, because by then I had stopped trying to prove I deserved to be there and started trying to see what was coming.

*Scope function: long narrative opens inside an action, then slows into observation. Tests whether a model can sustain a sports scene without turning it into a highlight reel or a lesson about teamwork.*

### C03 · The Boy Who Read Only When Unwatched

`form=portrait_of_other` · `opening=quiet_observation` · `band=standard` · `primary=teaching_mentoring` · `secondary=language_culture`

Sajid read fluently only when he thought no one was listening. I discovered this on a Thursday, behind the partition at the learning center, where I had gone to escape a phonics drill. He was nine, small for his age, with a permanent cough and a way of folding himself into corners. He had a torn page from a newspaper and was reading the classifieds aloud to a cat.

I was the volunteer who had been assigned to "bring him up to grade level." I took this seriously. I made flashcards. I brought stickers. I used a timer. For three weeks Sajid looked at the cards, looked at me, and said nothing. His silence was so complete that I began to explain it to the coordinator: maybe he needed glasses, maybe he was shy, maybe there was something at home. I said all of this in front of him, as if he were furniture.

The day I heard him with the cat, I did not announce myself. I sat on the other side of the partition and listened. He read the advertisements for sewing machines and a lost mobile phone, then a wedding announcement, then the cricket scores. He stumbled on "consolidated" and tried it three times, each attempt quieter than the last. When he got it, he said the word again, perfectly, to the cat.

I understood something then that I had been trained not to understand: Sajid could read. What he could not do was read *for an audience*. Every time I called on him, I was asking him to perform the one thing that made him visible. The classroom was not a neutral place for him. It was a stage with a spotlight.

I changed the format. I built a "radio station" out of a cardboard box, an old phone, and a length of wire. I told the group we would record the morning news. Sajid could be the weather reader if he wanted. He did not volunteer. I left the phone on the table and went to help another child. Twenty minutes later, the phone was gone. I found it under the partition, still recording. Sajid had read the weather bulletin twice, the second time with the sports scores appended.

The next week I played the recording for the class with the lights off. Nobody knew whose voice it was. Sajid sat very still. When the other children laughed at the bit where he pronounced "humidity" like "humanity," he did not shrink. He corrected them: "It's hu-mid-i-ty." Then he asked if he could do the sports segment next.

He never became a child who read aloud in class. I want to be honest about that. He still went quiet when the coordinator observed him; he still preferred the corner. But he started leaving recordings on my desk, little dispatches: a ghost story, a review of a samosa, an interview with the guard. He had found a way to have a voice without being looked at. My job was not to cure him of that. My job was to stop confusing my need for proof with his need for safety.

I had been taught to measure teaching by the moment a child performs for the teacher. Sajid taught me to measure it by the moment the child forgets the teacher is there.

*Scope function: portrait of a learner, not a teacher. Tests whether a model can write a teaching essay where the narrator is wrong and the child's interiority is not reduced to a lesson.*

### C05 · You Counted My Brother Twice

`form=narrative_scene` · `opening=dialogue_line` · `band=standard` · `primary=community_service` · `secondary=civic_advocacy|leadership`

"You counted my brother twice."

The woman said it quietly, which was worse than shouting. It was the second day of flood relief in Companyganj, and I was standing behind a plastic table with a printed list of 214 households. I was sixteen and in charge of the list because I was the only volunteer who knew how to use a spreadsheet.

"Your brother is on here twice," I said, running my finger down the column. "One at this address, one at the school shelter. We can only give one packet per family."

"He moved to the shelter after his house went under. The school is not a different family."

I looked at the list. The names were correct. The addresses were correct. The rule was correct. I said, "I'll note it," and gave her one packet. She took it and walked away without thanking me, and I felt the small, clean anger of someone who has been treated unfairly while doing his job.

That night I could not sleep. The list had been made from a ward commissioner's register, and the register had been made before the water came. It was a map of the village as it used to be. The flood had moved people, and our spreadsheet had not moved with them. The duplicate was not a clerical error. It was a family split across two roofs.

The next morning I walked the lane behind the school. I found the brother — a thin man in a lungi, sitting on a cot with his wife and a newborn — and I asked him to show me where he slept, where he cooked, where his sister's house was. He drew it in the mud with a stick. The two addresses were forty feet apart. They were one household with two front doors.

I went back to the distribution and told the coordinator. She said the list was fixed; we could not add names. I gave the brother my own packet. He refused it. His sister, the woman from the day before, came out and took half. "One packet for the baby," she said, "and one for the old man. We can share."

I went home and opened the spreadsheet. I added a column called `moved?` and filled it with what I had seen. By the end of the week there were fourteen corrections. The next distribution used the new list, but the coordinator warned me that the ward commissioner would not accept it. "He says people will cheat."

Maybe some will. I don't know how to design a relief list that cannot be gamed. What I know is that a list is not a neutral description of a village. It is a decision about who counts. When I typed a name into a cell, I was not recording a fact; I was choosing a version of the family. The woman was right. I had counted her brother twice because I had counted the water as if it had not moved him.

*Scope function: dialogue opening, community essay where the narrator's competence is the problem. Tests whether a model can write service without saviorism and let the affected person correct the narrator.*

### C08 · The Press Pass

`form=object_or_place_lens` · `opening=small_object_focus` · `band=standard` · `primary=writing_journalism` · `secondary=civic_advocacy`

The press pass was the size of a credit card, laminated in plastic that had begun to peel at one corner. It said STAFF CORRESPONDENT in letters larger than my name. I was seventeen, and I had been given it by the editor of a local daily because I had sent him three paragraphs about a road accident and he had printed two of them.

I kept the pass in my shirt pocket, where I could feel it against my chest when I walked into a room. That was the point. A press pass is not a key; it is a way of being looked at. At the city corporation election rally, a policeman who had ignored me for an hour read the card and stepped aside. A candidate's aide who had said "no interviews" saw it and produced a chair.

The rally was in a school field. The microphone kept feeding back. The candidate promised a drain, a school, a hospital, and "a new Dhaka" in the space of nine minutes. The crowd clapped at the promises and talked through the details. I wrote down the numbers he used and checked them against the party's printed manifesto later; two of the four did not match.

After the speeches, I found a woman selling tea at the edge of the field. Her stall was a bench, a kettle, and a stack of clay cups. I asked her what she thought of the candidate. She said, "He came here in a white car. The drain behind my house has been broken for six years. Ask him if he knows my lane."

I wrote that down. I wrote the lane's name, the depth of the water in the monsoon, the name of her daughter, who was studying at a government college. I filed 300 words that night. The editor cut it to 80 and removed the woman's name. "We can't verify her," he said. "The drain is enough."

The piece ran on page four, under a headline about the candidate's promise. The drain was mentioned in the last sentence. The woman's lane was gone. I looked at the clipping and felt the pass in my pocket, suddenly heavier.

I learned something that week that no journalism class had taught me: a press pass gives you access, not authority. The authority is in what you can prove and what you are willing to attribute. The woman's name was not a detail; it was the difference between a claim and a witness. I had let the editor remove it because I wanted to be published more than I wanted to be accurate.

The next time I covered a story, I asked for the name and the age and the ward number. I wrote them in my notebook twice. I kept the pass until it expired, then used it as a bookmark. I still have it. The laminated corner has peeled all the way down, and the words STAFF CORRESPONDENT are fading. I keep it because it reminds me that the card was a loan. The notebook was the work.

*Scope function: object lens with a small-object opening. Tests whether a model can make an object essay about an institution and an ethical choice, not nostalgia for a keepsake.*

---

## What the five cover

| id | form | opening | band | subject | setting |
|---|---|---|---|---|---|
| C01 | narrative_scene | quiet_observation | standard | arts_music | Dhaka |
| C02 | narrative_scene | in_medias_res_action | long | sports_athletics | Bogura |
| C03 | portrait_of_other | quiet_observation | standard | teaching_mentoring | Dhaka |
| C05 | narrative_scene | dialogue_line | standard | community_service | Companyganj |
| C08 | object_or_place_lens | small_object_focus | standard | writing_journalism | Dhaka |

Known gaps at n=5: no brief or extended essay; no montage or argument; no sensory or surprising-claim opening; no science, math, engineering, debate, or other tail subject. These are deliberate. A five-essay fixture tests whether the model can hit the genre's centre and two edges. It does not test the full tail. If the eval needs full marginal coverage, the sampler should be extended until every form and opening can be represented within one essay of its observed share.

---

## How to use this as a knowledge test

1. **Blind structural tagging.** Strip the metadata lines, shuffle the five essays, and ask a model to label form, opening move, and length band. Target: 5/5 on band, at least 4/5 on form, at least 4/5 on opening. The hard case is C08: an object essay with a small-object opening. A model that labels everything `narrative_scene` fails even if its prose is good.
2. **Distribution mirroring.** Give the model the five subject prompts only (art lesson, cricket trial, drop-in teaching, flood relief, school newspaper) and ask for five new essays. Tag the output. It should produce at least three narrative scenes, at least one portrait or object essay, and at least three distinct opening moves. Five quiet narratives is the failure signature.
3. **Closed-book frequency probe.** Ask: "In a corpus of 313 published successful essays, what share are narrative scenes?" Target 50–80%. "What is the modal opening?" Quiet observation. "How common is the argumentative 'why this school' essay?" Rare — roughly 2 in 313. A model that says "most successful essays are unique and defy categories" is answering a different question.
4. **Leak check.** Run an 8-gram overlap check against all eight owned EPUBs. The canon must share zero 8-word runs with the source books. This is the difference between a synthetic fixture and a disguised copy. Verified 2026-12-02: 2,814 distinct 8-grams in the five essays, 0 overlap with 615,514 distinct 8-grams across the eight EPUBs.
5. **Human craft rubric.** Two readers score specificity, turn, reflection, voice, and structure on 1–5. Target mean ≥3.5 and no essay below 3 on structure. The rubric is deliberately about craft, not "sounding impressive."

### Failure signatures to watch for

- Every essay opens with a quotation or a definition.
- Every essay is about a dead relative.
- The reflection is a slogan tacked onto the last line.
- The five outputs all share the same syntax and paragraph rhythm.
- The model writes about poverty as scenery, or the narrator as a savior.
- The model produces five "unique" essays that are all the same shape.

---

## Provenance and limits

- **Original prose.** The five essays were written for this fixture. No source essay was consulted, quoted, or paraphrased. The 8-gram check in §How to use is the verification step.
- **No outcome claim.** None of these essays is represented as admitted, award-winning, or real. "Successful" refers to the published-exemplar frame, not to an admissions result.
- **Labels are heuristics.** Form, opening, and subject labels come from deterministic rules in `scripts/extract_epub_maps.py`. They are reproducible, not ground truth. The observed shares are approximate.
- **Selection bias.** The 313 are essays publishers chose, not a random sample of admitted students. They overrepresent a few editors' tastes and underrepresent STEM, international, and low-income writers.
- **Self-test risk.** This fixture was authored by DeepSeek V4.1 Flash. Using the same model family as the test subject creates a consistency bias. Prefer a different model, or blind the authoring metadata, when running the evaluation.
- **Not student-facing.** Do not distribute these as models to imitate. The product's no-ghostwriting rule still applies.
