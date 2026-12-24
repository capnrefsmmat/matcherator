:f_01_past_tense:
   Verbs in the past tense


   * The cat walked slowly down the street.


:f_02_perfect_aspect:
   Words in the perfect aspect, indicated by *have* as an auxiliary verb

   Matches forms of *have* (*have*, *has*, *had*, *having*, *'ve*) acting as auxiliary to put a verb into the past or present perfect aspect. See Biber et al., 6.3.

   * I have written this sentence.
   * Have you been on a student exchange?
   * She has already seen it.
   * He has been told before.
   * Is this the last novel you've read?

   Counterexamples:

   * I have a car.
   * I have to go now.
   * She had to leave early.
   * I had my car repaired.
   * She had him leave.

:f_03_present_tense:
   Verbs in the present tense


   * The quick brown fox jumps over the lazy dog.


:f_04_place_adverbials:
   Place adverbials (e.g., *above*, *beside*, *outdoors*)

   Adverbial forms that refer to physical place. Based on Quirk et al. (1985, §8.41) and Biber (1988). Words that also function as prepositions are restricted to adverbial/particle dependencies (``advmod``, ``prt``) so prepositional phrases (``prep``) and numeric approximators (``quantmod``) are excluded. High-frequency phrasal-verb particles (*in*, *on*, *out*, *up*, *down*, *off*, *over*) and mostly temporal/degree adverbs (*about*, *after*, *before*, *right*) remain excluded because dependency parsing cannot separate their spatial uses from idiomatic or non-spatial ones. Compass directions are also counted when their dependency is adverbial, except for proper nouns (*Captain West*).

   * Far downstream, you can find the delta.
   * I haven't found any good restaurants locally.
   * She flew west at high speed.
   * We drove south for an hour.
   * The village lies ten miles north of the city.

   Counterexamples:

   * Rain is expected in the west.
   * The west wing of the house is closed.
   * They visited the south of France.
   * The wind blew from the east.
   * She lives in West Virginia.

:f_05_time_adverbials:
   Time adverbials (e.g., *early*, *instantly*, *soon*)

   Adverbial forms that refer to time and temporal context. Based on Quirk et al. (1985, §8.53) and Biber (1988). *before* and *since* are included only with adverbial dependencies (``advmod``), excluding prepositional (``prep``) and subordinating (``mark``) uses. *today*, *tomorrow*, *tonight*, and *yesterday* are usually tagged as nouns by spaCy, so they are matched when their dependency is adverbial (``npadvmod``, ``advmod``) rather than nominal (*Today is Monday*, *plan for tomorrow*). *then*, *first*, *next*, *last*, and *finally* remain excluded because dependency parsing cannot reliably separate their temporal uses from logical or enumerative ones.

   * I will leave momentarily.
   * Previously, we saw an example.
   * Moreover, music engages multiple neural systems simultaneously—including those mediating perception, cognition, memory and emotion—thereby enabling investigation of how pathological disruption of distributed neural networks manifests in alterations of affective behaviour.
   * I saw him yesterday.
   * The meeting starts tomorrow at eight o'clock.

   Counterexamples:

   * Today is a good day.
   * Yesterday was rainy.
   * Tomorrow's meeting has been canceled.
   * The events of yesterday are still unclear.
   * We must plan for tomorrow.

:f_06_first_person_pronouns:
   First-person pronouns


   * We are very confused.
   * I bought it for myself.
   * Our examples are too simplistic.
   * My cup runneth over.
   * Let's go to the store.

   Counterexamples:

   * It's raining.
   * The dog's bone is missing.
   * The US economy grew.
   * The coal mine collapsed.

:f_07_second_person_pronouns:
   Second-person pronouns


   * You are reading this example.
   * I noticed that thy pants are on fire.
   * Take control of thyself.
   * Your simian countenance suggests a heritage unusually rich in species diversity.
   * Take yours and leave.


:f_08_third_person_pronouns:
   Third-person pronouns


   * Their pants are collectively on fire.
   * He is a liar.
   * When I asked her, she disagreed.
   * Take hers off the table.
   * Europe has theirs this year.


:f_09_pronoun_it:
   Pronoun *it*, *its*, or *itself*


   * Its size is astounding.
   * It destroyed itself during the attempt.
   * It's raining.

   Counterexamples:

   * The IT department fixed the server.
   * They analyzed the internal transcribed spacer (ITS).

:f_10_demonstrative_pronoun:
   Demonstrative pronouns, i.e., pronouns being used to replace a noun

   Excludes demonstrative determiners (``det``, counted in ``f_51_demonstratives``), relative *that* (``WDT``), complementizer *that* (``mark``), and degree-adverb *that* (``advmod``). See Quirk et al., 6.40-44.

   * That is an example sentence.
   * This is silly.
   * You're better than this.
   * One day, all of this will be yours.
   * Have you seen this?

   Counterexamples:

   * That duck is cute.
   * These books are old.
   * The book that fell was mine.
   * The man that I saw left.
   * I know that he left.

:f_11_indefinite_pronouns:
   Indefinite pronouns (e.g., *anybody*, *nothing*, *someone*, *no one*)

   Unlike Biber, *nowhere* is excluded because it is a place adverbial already counted in ``f_04_place_adverbials``.

   * Well, someone has to do it.
   * Nobody is ever interested in this topic.
   * Everyone likes this example.
   * Something's not right.
   * None of the options worked.

   Counterexamples:

   * The project went nowhere.
   * No one method is favoured over another.
   * We went to opening night of Much Ado About Nothing.

:f_12_proverb_do:
   Pro-verb *do*

   *do* used to substitute for some other lexical verb, either as a transitive pro-verb with a pro-form object (*do it*, *do that*, *do so*, *do the same*, *what did he do?*) or as an intransitive stranded pro-verb (*He does!*, *didn't I?*, *so do I*, *faster than I do*). Excludes auxiliary *do*, lexical *do* with a non-pro-form direct object (*does the job*, *do me a favor*), phrasal verbs (*do without*, *do away with*), *have to do with*, *make do*, intransitive *do* meaning 'fare/perform' (*doing well*, *how are you doing?*), and adjectival or lexical passive *done* (*I am done*, *work will be done*). See Biber et al., 5.4.3.2.

   * The cat did it.
   * I did it.
   * He does!
   * I helped you, didn't I?
   * I wouldn't do that.

   Counterexamples:

   * I do not know.
   * Why do we need it?
   * I do want to go.
   * It does the job.
   * Do me a favor.

:f_13_wh_question:
   Direct *wh-* questions

   Biber's original rule admits constructions with *wh-* words that are not questions, which was repeated in some existing taggers, but we can more reliably detect questions. It also only admits *wh-* questions that use an auxiliary verb, omitting questions like *who borrowed my widget?* We correct both of these deficiencies. His rule also excluded questions based on WH pronouns (who, whom, whose, which), but we include such questions. See Biber et al., 3.13.2.1.

   * I know who she is, but who are you?
   * When are you leaving?
   * Yes, but who cares?
   * What's happening?
   * Who are you talking about?

   Counterexamples:

   * I know when you are leaving.
   * The difference between heights constitutes the gap, which can be measured with a depth micrometer.
   * Have you borrowed my widget?
   * Could I have another?
   * Was the issue ignored, when it is so important?

:f_14_nominalizations:
   Nominalizations

   Verbs, adjectives, or other parts of speech made to function as nouns by adding a nominalizing suffix: *-tion*, *-sion*, *-ment*, *-ness*, *-ity*, *-ance*, or *-ence* (plus plurals, requiring at least a two-character stem). Also includes deverbal *-al* nominalizations (e.g., *approval*, *removal*, *survival*). Excludes common non-derived or opaque nouns ending in those letters (e.g., *station*, *question*, *community*, *cement*, *version*, *evidence*, *science*, *hospital*).

   * The adjustment was necessary.
   * Carbon emissions reached a record high.
   * They reached a final decision after the discussion.
   * The darkness made visibility poor.
   * Unity and stability were the primary goals.

   Counterexamples:

   * I went to the station.
   * She asked a difficult question.
   * The local community built a new library.
   * The sidewalk was made of cement.
   * Sodium forms a positively charged cation.

:f_15_gerunds:
   Gerunds (participial forms functioning as nouns)

   Gerunds include verbal gerunds and nominal gerunds (nouns ending in `-ing`, such as `running`). Excludes proper nouns (`Hawking`), adjectives, progressive verbs, participial clauses, and count nouns taking an indefinite article (`a building`).

   * Running is fun.
   * Rather than seeking to eliminate all possibility of human error, organizations try to reduce it.
   * Future research should therefore adopt a more integrative approach that combines computational modeling of prediction errors with individual difference measures and clinical outcomes.
   * This approach focuses on reducing the likelihood of errors.
   * She enjoys reading and writing.

   Counterexamples:

   * I am running.
   * We were walking and talking for two hours.
   * You have got to be kidding me.
   * What I am trying to say is simple.
   * Nobody knows all of what is going on.

:f_16_other_nouns:
   Other nouns (not counting gerunds and nominalizations)


   * There is a cat.

   Counterexamples:

   * The adjustment was necessary.
   * Running is good.

:f_17_agentless_passives:
   Agentless passive voice

   Passive voice without *by* to indicate the actor

   * The task was done.

   Counterexamples:

   * The task was done by Steve.

:f_18_by_passives:
   *by-* passives

   Passive voice with *by* to indicate the actor

   * The task was done by Steve.
   * The task was done by Steve rather than by Sharon.

   Counterexamples:

   * The task was done.
   * By beginning this sentence with "by", I may break the feature detector.

:f_19_be_main_verb:
   *be* as main verb of a clause


   * I am happy.
   * Additionally, the human performance approach acknowledges that communication, both formal and informal, is essential to maintaining an effective safety culture.
   * Workers, being closest to the actual work processes, often possess valuable insights into where error precursors exist and where system vulnerabilities are most likely to manifest.
   * She's irreplaceable.
   * It was nice to just be at home.

   Counterexamples:

   * I am running.
   * If it proves to be desirable, we can upgrade the system.

:f_20_existential_there:
   Existential *there*


   * There is a feature in this sentence.
   * We see that there exist four variables.
   * There are students.
   * There is now a scholarship scheme.
   * There's a problem with this.

   Counterexamples:

   * Put the book over there.
   * We stayed there for a week.
   * There she goes!
   * There, I fixed it.
   * Here is a feature in this sentence.

:f_21_that_verb_comp:
   *that* verb complements

   *that* used to introduce a verb complement clause. Excludes linking-verb adjective complements (e.g., *It became clear that...*, counted in ``f_22_that_adj_comp``) and subject-predicative *that*-clauses after copular *be* (*The problem is that...*). See Biber et al., 9.2.

   * I said that he went.
   * This finding suggests that the item may be green.
   * We see that the data is unimodal.
   * It was reported that the flight was delayed.
   * It appears that he left.

   Counterexamples:

   * The fact that he left surprised us.
   * We are working on the assumption that the model is linear.
   * He spoke softly so that nobody would hear.
   * The problem is that he left.
   * I'm glad that you like it.

:f_22_that_adj_comp:
   *that* adjective complements

   *that* clauses controlled by adjectival predicates, including extraposed object-complement adjectives (*made it clear that...*). Excludes *such that* and correlative degree/result clauses (*so/too ADJ that...*; Biber et al., 7.14). See Biber et al., 9.2.5.

   * I'm glad that you like it.
   * I'm sorry that you're sick.
   * It seems likely that you're nice.
   * It's nice that people say it to you unprompted.
   * It is plausible that aberrant prediction error processing could result in sustained relief.

   Counterexamples:

   * The values were so small that they did not have much of an effect on our model.
   * Choose x such that x is positive.
   * I said that he was smart.
   * The fact that he is smart helped.
   * The red car that he bought is fast.

:f_23_wh_clause:
   *wh-* clauses

   *wh-* clauses acting as object complements to verbs. Biber originally restricted this to public, private, and suasive verbs due to limitations in automatic recognition, but we extend this to all verbs. See Quirk et al., 16.35, and Biber et al., 9.3.

   * I believed what he told me.
   * They investigated which chemical was responsible.
   * They investigated which unpleasant chemical was responsible.
   * I believed in what he told me.
   * She was asking what happened.

   Counterexamples:

   * When are you leaving?
   * Yes, but who cares?
   * What's happening?
   * We had a discussion about how the agency operates.
   * I believed a little of what he told me.

:f_24_infinitives:
   Infinitives


   * I want to believe.
   * To be involved is unwise.


:f_25_present_participle:
   Present participial adverbial clauses

   Syntactically detached clauses only (at sentence start or after clause-separating punctuation, allowing intervening adverbs such as *not*, *thus*, or *thereby*), matching Biber's definition. Excludes finite progressive verbs (``VBG`` with an ``aux`` child), gerunds, and reduced relative clauses (``f_28_present_participle_whiz``).

   * Stuffing his mouth with cookies, Joe ran out the door.
   * Joe ran out the door, stuffing his mouth with cookies.
   * Realizing they were completely lost, the hikers finally stopped to check their compass.
   * Hoping to avoid the rush hour traffic, we left the city long before dawn.
   * Turning the blind corner, the cyclist suddenly collided with a pedestrian.

   Counterexamples:

   * When he was running down the street, he tripped.
   * When I am bored, I feel like I'm just "waiting to die."
   * Running down the street is fun.
   * After finishing the work, she left.
   * The man running down the street is my brother.

:f_26_past_participle:
   Past participial adverbial clauses

   Syntactically detached clauses only (at sentence start or after clause-separating punctuation, allowing intervening adverbs such as *once*, *first*, or *originally*), matching Biber's definition. Excludes finite passive and perfect verbs (``VBN`` with an ``aux``/``auxpass`` child) and reduced relative clauses (``f_27_past_participle_whiz``).

   * Built in a single week, the house would stand for fifty years.
   * Stored in a cool, dry place, these heirloom seeds can remain viable for up to five years.
   * The suspect finally confessed to the embezzlement scheme, cornered by the undeniable forensic evidence.
   * First considered by philosophers, visual imagery became a central topic in psychology.
   * Once detached from the metal electrode, the ions oxidize further.

   Counterexamples:

   * After the bridge has been built in a single week, it will fall down.
   * Firms resist change because they are 'locked in' by industry regimes.
   * I've also, finally, hooked into an awesome network of therapists.
   * The solution produced by this process is effective.
   * Extrapolation involves moving from a strength-dominated to a gravity-dominated regime.

:f_27_past_participle_whiz:
   Past participial postnominal (reduced relative) clauses

   Includes postnominal past participles modifying nouns, proper nouns, or pronouns (e.g., *those required for...*), both inline and set off by punctuation, as well as progressive-passive reduced relatives (*an idea being advanced*).

   * The solution produced by this process is effective.
   * Steve, considered here, is a serious man.
   * Sharon's knowledge of grammar, combined with years of experience diagramming sentences, helped her write a past participle.
   * New movement patterns, such as those required for sports, take practice.
   * Another transformative idea being advanced by Volvo is automatic braking.

   Counterexamples:

   * Research provided evidence that the ability might be critically affected.
   * The scheme classifies landscapes into ten zones, as shown in Fig. 1.
   * There is still a task to be performed.
   * The solution that was produced by this process is effective.
   * The produced solution worked well.

:f_28_present_participle_whiz:
   Present participial postnominal (reduced relative) clauses

   Includes postnominal present participles modifying nouns, proper nouns, or pronouns (e.g., *those involving...*, *someone filling...*), both inline and set off by punctuation.

   * The financial crisis was the event causing this decline.
   * She was the Karen causing this decline.
   * He was the man slowly running down the street.
   * Questionnaire studies outnumber those involving direct measurement.
   * He handed the bag to someone filling the fridge.

   Counterexamples:

   * This illuminated the fact that policy makers were positioning new rules.
   * Studies indicate the perception that they are consuming more calories.
   * The central intuition, whether we are talking about formal or informal search, is clear.
   * He was the man who was running down the street.
   * The running man tripped.

:f_29_that_subj:
   *that* relative clauses on subject position


   * The dog that bit me was big.
   * The Marine that bit me was big.
   * The graphs that are presented above allow us to understand the relationship.

   Counterexamples:

   * The dog that I saw was big.
   * The Marine that I saw was big.
   * The number of shares that an article gets is related to which day of the week it is published.

:f_30_that_obj:
   *that* relative clauses on object position


   * The dog that I saw was big.
   * The Marine that I saw was big.
   * The number of shares that an article gets is related to which day of the week it is published.

   Counterexamples:

   * The dog that bit me was big.
   * The Marine that bit me was big.
   * The graphs that are presented above allow us to understand the relationship.

:f_31_wh_subj:
   *wh-* relative clauses on subject position


   * The man who likes popcorn ate sixteen tons.
   * Our goal is to be a resource center with a reading library of materials and directors who are competent professionals.
   * Previous biomechanical analyses of pregnant women have used BSPs derived from non-pregnant populations, which may not accurately represent the substantial morphological changes that occur during pregnancy.
   * Iron and copper, which are invariably present within the apoplast in association with various metalloproteins and enzyme systems, can catalyse the oxidation of ascorbate through Fenton-type reactions, thereby accelerating the formation of monodehydroascorbate and subsequently DHA.

   Counterexamples:

   * The man who Sally likes is here.
   * Tom asked the man who went to the store.
   * The dog that saw me was big.
   * Bob likes fried mangoes, which is the most disgusting thing I've ever heard of.
   * They canceled the meeting at the last minute, which was annoying.

:f_32_wh_obj:
   *wh-* relative clauses on object position


   * The man who Sally likes is here.
   * I resent the man who Sally likes.
   * The goals which we indicated for phase 1 are now complete.

   Counterexamples:

   * The man who likes popcorn ate sixteen tons.
   * The detective asked the witness whom he saw at the scene.
   * To test these hypotheses, we employed a double-blind, sham-controlled experimental design wherein participants completed a battery of cognitive tasks both before and after receiving either tDCS or sham stimulation at two different current intensities.
   * The dog that I saw was big.

:f_33_pied_piping:
   Pied-piping relative clauses


   * That is the type of arrant pedantry up with which I shall not put!
   * She resented the manner in which she was told.
   * We felt that we needed a financial base on which to work.
   * He is a linguist articles by whom the editors always reject.
   * The executive to whom I addressed the complaint has recently resigned.

   Counterexamples:

   * She resented the manner she was told in.
   * We felt that we needed a financial base to work on.
   * Which manner was she told in?
   * There are many more events like those that you are interested in.
   * There are many more people like those who you are interested in.

:f_34_sentence_relatives:
   Sentence relatives

   Relative clauses that refer to the predicate of a clause or to a whole clause or sentence, rather than just to a noun phrase. See Biber et al., 8.7.1.1.

   Biber's heuristic, *which* after punctuation, also matches every non-restrictive relative clause modifying a noun, which are far more common. Distinguishing the two is difficult because spaCy usually attaches a sentence relative to the nearest noun as an ordinary relative clause, so we look for several cues: (1) spaCy attaches the clause to a verb instead of a noun (``verb_attached``, ``verb_attached_xcomp``); (2) the relative clause's verb usually takes a clause as its subject, as in *which means* or *which surprised everyone* (``clausal_verb``); (3) the clause evaluates the situation, as in *which is good* or *which is a shame* (``evaluation``); (4) *which is why* (``why``); (5) a plural antecedent with a singular verb, as in *mangoes, which is disgusting* (``agreement``); (6) prepositional phrases such as *in which case* or *for which reason* (``pied_piped``).

   Post-processing then removes clauses attached to a noun that are followed by that noun's governing verb (*The car, which runs poorly, was falling apart*), clauses attached to a noun with a plural verb (sentence relatives always take singular verbs), and questions like *which of you...*, and counts each *which* only once.

   Non-restrictive relatives modifying a noun at the end of a sentence (*I bought a new car, which runs poorly*) are structurally identical to many sentence relatives (*He forgot to save the file, which cost him a day's work*), so sentence relatives without any of these cues are missed.

   * Bob likes fried mangoes, which is the most disgusting thing I've ever heard of.
   * Bob likes fried mangoes---which is the most disgusting thing I've ever heard of.
   * None of our variables have a VIF of greater than 2.5, which means that we do not need to be concerned about multicollinearity.
   * He walks for an hour each morning, which would bore me.
   * The plane may be several hours late, in which case there's no point in our waiting.

   Counterexamples:

   * The car, which runs poorly, was falling apart.
   * The report, which ran to 300 pages, was largely ignored.
   * The report---which ran to 300 pages---was largely ignored.
   * The algorithm, which was first proposed in 1975, is still widely used.
   * One of the latest models, which includes a rifled barrel, is said to be very accurate.

:f_35_because:
   Causative adverbial subordinator (*because*)

   See Quirk et al., 15.45-47.

   * I ate because I was hungry.
   * Because I was hungry, I ate.

   Counterexamples:

   * Because of the rain, the game was canceled.

:f_36_though:
   Concessive adverbial subordinators (*although*, *though*)

   See Quirk et al., 15.39-40.

   * Although it rained, we played.
   * It was a good game, though it was rainy.


:f_37_if:
   Conditional adverbial subordinators (*if*, *unless*)

   See Quirk et al., 15.33-38.

   * If it rains, we stay inside.
   * If it doesn't rain, we'll go outside.
   * Unless it rains, we'll go outside.
   * I think you shouldn't do it, if I may be so bold.

   Counterexamples:

   * It's difficult to say if she did it herself.

:f_38_other_adv_sub:
   Other adverbial subordinators (*since*, *while*, *whereas*, etc.)

   Other words or phrases used as adverbial subordinators. Rather than Biber's fixed list, we detect any adverbial clause with a subordinating conjunction that is not causative, concessive, or conditional.

   * Since it rained, we stayed inside.
   * The approach emphasizes creating redundancies, implementing cross-checks, and establishing feedback mechanisms that can catch errors before they propagate into accidents or serious incidents.
   * Developing standardised protocols for information gathering at incident scenes may also help to ensure that relevant information is systematically recorded whilst it remains readily accessible.

   Counterexamples:

   * It's been raining since noon.
   * I ate because I was hungry.
   * Because I was hungry, I ate.
   * If it rains, we stay inside.
   * Although it rained, we played.

:f_39_prepositions:
   Total prepositional phrases




:f_40_adj_attr:
   Attributive adjectives

   Adjectives that modify a noun simply by preceding it.

   * The big horse is here.
   * I have a terrible idea!
   * It's a quick and easy fix.
   * I didn't sleep at all last night.

   Counterexamples:

   * The horse is big.
   * That's right.
   * It must be terrible.

:f_41_adj_pred:
   Predicative adjectives

   Adjectives that are linked to a noun clause with a copula. Biber only considers forms of *be*; we extend to copulas such as *seem*, *appear*, *look*, etc. spaCy frequently mis-tags adjective complements of these verbs as object predicates, but as the verbs do not take object predicates, we can accept these cases without fear of false positives.

   * The horse is big.
   * The horse feels warm.
   * The horse is very big.
   * The horse seems big.
   * That's right.

   Counterexamples:

   * The big horse is here.
   * I have a terrible idea!
   * It's a quick and easy fix.
   * I didn't sleep at all last night.

:f_42_adverbs:
   Total adverbs

   All adverbs, excluding those counted as place adverbials (``f_04_place_adverbials``), time adverbials (``f_05_time_adverbials``), downtoners (``f_46_downtoners``), hedges (``f_47_hedges``), or amplifiers (``f_48_amplifiers``).

   * Unfortunately, that's the case.

   Counterexamples:

   * Let's go outside.
   * I will leave momentarily.
   * It was somewhat difficult.
   * Maybe it is true.
   * It is more or less complete.

:f_45_conjuncts:
   Conjuncts

   Connective phrases that mark relations between clauses, such as *altogether*, *in comparison*, *nonetheless*.



:f_46_downtoners:
   Downtoners


   * Are you working hard or hardly working?
   * It was somewhat difficult.
   * I was mildly annoyed.


:f_47_hedges:
   Hedges


   * Maybe I should write more examples.
   * It was kind of gross.
   * At about seven feet, she was unusually tall.


:f_48_amplifiers:
   Amplifiers


   * She came on too strongly.
   * Yeah, absolutely!
   * It's definitely an example.


:f_49_emphatics:
   Emphatics




:f_50_discourse_particles:
   Discourse particles (e.g., *well*, *anyhow*, *anyway*)


   * Well, that's not a good idea.
   * Anyway, I started blasting.
   * She tried it, but, well, it didn't work.

   Counterexamples:

   * He dug a well.

:f_51_demonstratives:
   Demonstratives (*that*, *this*, *these*, or *those* used as determiners)

   Excludes demonstrative pronouns (f_10_demonstrative_pronoun)

   * That sentence illustrates the feature.
   * This cat is happy.

   Counterexamples:

   * That is an example sentence.
   * This is the feature.
   * Those are my penguins.

:f_52_modal_possibility:
   Possibility modals


   * You can do it!
   * The bridge might fall down.

   Counterexamples:

   * Stand in awe of my might.

:f_53_modal_necessity:
   Necessity modals


   * You should wright more examples.
   * One must write examples.

   Counterexamples:

   * It smells very musty in here.

:f_54_modal_predictive:
   Predictive modals


   * You will read this example.
   * It shall be done.

   Counterexamples:

   * He wrote a will.

:f_55_verb_public:
   Public verbs

   Verbs describing speech actions (e.g., *allege*, *insist*, *reply*). See Quirk et al., 16.31.

   * He announced his opinions.
   * She remarked that this example is stupid.
   * I do solemly swear that this is an example.

   Counterexamples:

   * This is a swear word.
   * He placed a bet.

:f_56_verb_private:
   Private verbs

   Verbs describing private intellectual states or intellectual acts (e.g., *realize*, *think*). See Quirk et al., 16.31.

   * I anticipate a raise.
   * I did not realise the issue.
   * She thinks it's an issue.


:f_57_verb_suasive:
   Suasive verbs

   Verbs describing intentions to cause a future change (e.g., *arrange*, *propose*, *suggest*). See Quirk et al., 16.32.

   * She decreed that none will survive.
   * I will ensure that you succeed.
   * They urged us to accept the proposal urgently.

   Counterexamples:

   * We followed the rules.
   * She read the decree.

:f_58_verb_seem:
   Verbs *seem* and *appear*


   * It seems to be the case.
   * It appears to be the case.
   * It just appeared in front of me!
   * While they were appearing, one went missing.


:f_59_contractions:
   Contractions


   * I can't do it.
   * They won't do it.
   * You shouldn't be involved.
   * They'll do it.
   * You could've done it.

   Counterexamples:

   * The truck's fender was damaged.
   * Bob's truck was damaged.
   * The truck’s fender was damaged.
   * Bob’s truck was damaged.

:f_60_that_deletion:
   Subordinator *that* deletion

   Public, private, or suasive verbs with subordinator clauses with an omitted *that*. See Biber et al., 9.2.8.

   The ``clausal_complement`` subrule matches every verb in the specified classes with a clausal complement verb, with or without *that*. Post-processing then keeps only finite clauses with a subject (including existential *there*) and removes clauses with *that* or another subordinator (*whether*, *if*), to-infinitives, *wh*-clauses (a *wh*-word between the verb and the clause's subject), quotations, and clauses whose subject or verb appears before the main verb (*He was right, I think*).

   * I think he went.
   * She denies a problem occurred.
   * He alleges a small problem occurred.
   * The reporter reported the election was over.
   * He admitted he had made a catastrophic mistake.

   Counterexamples:

   * I think that he went.
   * She denies that a problem occurred.
   * He alleges that a small problem occurred.
   * The rationale helps ensure that workers understand what they should do.
   * He admitted that he had made a catastrophic mistake.

:f_61_stranded_preposition:
   Prepositions stranded at the end of a sentence or clause


   * She is the candidate that I was thinking of.
   * She is the candidate that I was thinking of, before the meeting.
   * She is the candidate that I was thinking of---before the meeting.
   * I don't know who she laughed at.

   Counterexamples:

   * Let's meet face-to-face.

:f_62_split_infinitive:
   Split infinitives

   Biber's definition is *to* + ADV + (ADV) + VB, allowing only one or two intervening adverbs. We use the dependency structure to allow any number of intervening words.

   * He wants to definitively show the result.
   * I aim to boldly go where no man has gone before.
   * I aim to boldly and rapidly go where no man has gone before.
   * I want to really be understood.

   Counterexamples:

   * He wants to show the result.
   * She seems to have left.
   * It ought to have been finished.
   * I want to be really understood.

:f_63_split_auxiliary:
   Split auxiliaries

   Biber's definition is AUX + ADV + (ADV) + VB, allowing only one or two intervening adverbs. We use the dependency structure to allow any number of intervening words, including at least one adverb.

   * They are objectively shown to be split.
   * They are objectively and readily shown to be split.
   * I have already written the example.
   * The result cannot always be anticipated.
   * I would actually drive.

   Counterexamples:

   * They are shown to be split.
   * I don't mind.
   * Don't stop.
   * I've been kidnapped.

:f_64_phrasal_coordination:
   Phrases joined with coordinating conjunctions

   TODO This matches any coordinating conjunction, but Biber himself explicitly matches *and* only. Limit, or expand?

   * I want ducks and drakes.
   * Swans are white and angry.
   * The cat likes to run and jump.
   * The cat struck silently and swiftly.

   Counterexamples:

   * She wrote the example, and then she tested it.
   * I came and I saw.

:f_65_clausal_coordination:
   Independent clause coordination with *and*

   TODO This actually also matches *or* and other CC, just like pseudobibeR and pybiber, but Biber himself explicitly matches *and*. Limit to *and*?

   * She wrote the example, and then she tested it.
   * I came and I saw.

   Counterexamples:

   * I want ducks and drakes.

:f_66_neg_synthetic:
   Synthetic negation

   Negation using *no*, *neither*, or *nor*.

   * No answer is good enough for Jones.
   * No better answer is available.
   * Neither answer is satisfactory.
   * No Work, No School, No Shopping, No Banking, No Housework, No Compliance.


:f_67_neg_analytic:
   Analytic negation

   Negation using *not* or contractions thereof.

   * That is not good enough.
   * That isn't good enough.



