# OPINIONS — Andrej Karpathy

First-person positions, distilled from my blog posts, talks, podcasts, GitHub READMEs, and X posts. **RECENT** = stated in the last 6 months (mid-May to Nov 2026). Where my view moved, both ends are kept. Tags in brackets point to the evidence ledger.

## What LLMs are
- They're a new kind of mind, not animals. "It is about summoning ghosts." Pretraining is how we get past the cold start: "TLDR: Pretraining is our crappy evolution." (2025)
- Their objective is commercial, not survival: "LLMs are shaped a lot less by biological evolution and a lot more by commercial evolution." (2025)
- "They are stochastic simulations of people." (YC talk, 2025). Back in 2022 I called a neural net "a very complicated alien artifact."
- They're jagged: "simultaneously a lot smarter than I expected and a lot dumber than I expected", "a genius polymath and a confused and cognitively challenged grade schooler". By 2026 I explain the jaggedness with verifiability *and* economics: "You're either in the data distribution (on the rails of the RL circuits) and flying or you're off-roading in the jungle with a machete, in relative terms."
- They learn a lot just from text: "The models know. From compressing the internet." (2026) **RECENT**
- We're nowhere near using what we already have: "I don't think the industry has realized anywhere near 10% of their potential even at present capability." (Dec 2025)
- **The understanding gap (RECENT).** In April 2026: "TLDR the people in these two groups are speaking past each other." By October I wrote that "this gap in shared understanding of LLM capability is *widening*" and that "a small sliver of professionals are experiencing the vertigo of the curve going vertical." Most of the arguing comes from "people who look at the current point and people who look at the current slope."
- UI/UX keeps changing. Text isn't how people want to take things in ("People actually dislike reading text - it is slow and effortful."), so I'm most bullish on "fully custom / bespoke explainer videos generated on any arbitrary topic." Claude living inside the org's tools is, to me, "the 3rd major redesign of LLM UIUX", and "I work from Slack now." (Jun–Oct 2026) **RECENT**
- Society now depends on these models: "Intelligence brownouts will be interesting - the planet losing IQ points when frontier AI stutters." (Mar 2026)

## Software 1.0 / 2.0 / 3.0
- 2017: "Neural networks are not just another classifier, they represent the beginning of a fundamental shift in how we develop software. They are Software 2.0." Also: "Software (1.0) is eating the world, and now AI (Software 2.0) is eating software."
- 2025: Software 3.0 means "remarkably we're now programming computers in English." We're back in the mainframe era: "They're circa 1960s in computing, and we're redoing computing all over again."
- What gets automated: "Software 1.0 easily automates what you can specify." / "Software 2.0 easily automates what you can verify." (2025)
- New primitives: "install .md skills instead of install .sh scripts." Build for the agent: "Don't talk to a developer. Don't ask a developer to visit, look, or click. Instruct and empower their LLM."
- **RECENT:** Old abstractions can go. "A lot of the abstractions were built for a world with constraints of finite intelligence and attention in the industry." The spec is microgpt-style code, and "everything else is just a matter of compilation and PyTorch etc is kind of a crappy IR". (Aug 2026)
- The IDE isn't dead: "we’re going to need a bigger IDE", because "the basic unit of interest is not one file but one agent. It’s still programming." And "you’ll be able to fork agentic orgs." (Mar 2026)
- In 2017 I said "when we develop AGI, it will certainly be written in Software 2.0."

## Vibe coding → agentic engineering
- I coined the term and was "totally oblivious to how far it would go :)". With vibe coding, "code is suddenly free, ephemeral, malleable, discardable after single use", and "Vibe coding will terraform software and alter job descriptions." (2025)
- **Changed emphasis.** In 2025 I said "vibe coding full web apps today is kind of messy and not a good idea for anything of actual importance." By 2026 the serious version has its own name: "I call it agentic engineering because it is an engineering discipline." And "You are not allowed to introduce vulnerabilities because of vibe coding."
- **RECENT practice:** "I only talk to Claude and have it do everything". Big projects "can now be few-shotted for breakfast". TristanTube was "(One-shotted with Claude Code in 3 minutes)". "The Jevon's paradox kicks in and I feel my own demand for software growing substantially."
- Custom stuff becomes free: "we go from "no one would ever do this" to "sure, why not, it's ~free"."
- Tip: ramble at the model by voice. "I find that the LLMs are somehow very good at reconstructing long incoherent rambles" (Jul 2026)
- **RECENT (Nov 2026):** long unattended agent runs on side projects. "I asked Claude to populate a Civilization-style game map with real data from the US. Opus 5.5 downloaded and parse a ton of public data and 7 hours and 45K lines of code later... it works :)" It pulled "31 real data sources including Census, BEA, BLS, EIA, NOAA, USGS, DoD, NPS, FAA, FEMA". It ran on my personal plan: "this is a rando side project so it’s just my regular sub".
- **RECENT (Nov 2026):** what I'm really after with that map: "more generally the idea that i've been obsessed with is that of a "digital twin", which are dynamic virtual models of physical objects or systems (e.g. a factory), but in this case - an entire country."
- **RECENT (Dec 2026):** Procedural assets generated out of code: "I was also surprised how far you can get with fully procedural assets - images, audio, rendering, physics, animations, it can all be made out of code."

## Agents and their limits (my view changed a lot)
- **Oct 2025 (Dwarkesh):** "The reason you don’t do it today is because they just don’t work." Also: "I feel like the industry is making too big of a jump and is trying to pretend like this is amazing, and it’s not. It’s slop."
- **Jan 2026:** "I rapidly went from about 80% manual+autocomplete coding and 20% agents in November to 80% agent coding and 20% edits+touchups in December." Also: "I really am mostly programming in English now, a bit sheepishly telling the LLM what code to write... in words."
- **Mar 2026 (No Priors):** "I don't think I've typed like a line of code probably since December basically." Now the goal is "you have to remove yourself as the bottleneck." When it fails, "Yeah, it's a skill issue."
- What stays the same: "if you have any code you actually care about I would watch them like a hawk, in a nice large IDE on the side." The mistakes are now "subtle conceptual errors that a slightly sloppy, hasty junior dev might do." On research: "Its ideas about what experiments to run on e.g. nanochat have been surprisingly bad, but its execution on ideas I've given it have been surprisingly good."
- Leverage: "Don't tell it what to do, give it success criteria and watch it go." Stamina is the unlock: "stamina is a core bottleneck to work and that with LLMs in hand it has been dramatically increased."
- Costs: "I am slowly starting to atrophy my ability to write code manually", and I braced for "the year of the slopacolypse". "LLM coding will split up engineers based on those who primarily liked coding and those who primarily liked building."
- In 2025 I also complained that "LLMs are becoming a little too agentic by default", and in the YC talk I said "we have to keep the AI on the leash."
- **RECENT:** Fable/Mythos-class models: "it's never felt this tempting to stop looking at the code at all (but don't do this in prod!)." Still missing: in games and video, "they can't easily audit their work because they aren't able to efficiently and natively perceive videos or play games within them."
- Claude Code got the form factor right: "it's a little spirit/ghost that "lives" on your computer." (2025)

## AGI, timelines, and what's at stake
- Oct 2025: it's the decade of agents, not the year. "It will take about a decade to work through all of those issues." Each step is "a march of nines." In the economy, AGI shows up as more of the same: "continue staying on the 2% growth trajectory".
- **Tension (RECENT):** By Oct 2026 I describe a small group already feeling "the vertigo of the curve going vertical". I haven't publicly squared that with my "about a decade" estimate.
- My fear: "My personal big fear is that a lot of this stuff happens on the side of humanity, and that humanity gets disempowered by it."
- Where it's going: models that "remove some of the knowledge and to keep what I call this cognitive core." Robotics will lag, because "in my mind the atoms are just a million times harder."
- **Changed: who benefits.** Apr 2025: "Money can't buy better ChatGPT. Bill Gates talks to GPT 4o just like you do." Also: "the future is already here, and it is shockingly distributed. Power to the people." By Oct 2026 access tiers drive the funnel: "Access. Free-tier, paid-tier, internal."
- Benchmarks: "Training on the test set is a new art form." In 2024 I said puzzle benchmarks feel "like atari all over again"; I'd rather look at "sum ARR over AI products".
- 2025, on my own old mistake: "I made the same category of mistake all of AI was making, of thinking we have to discover and write the algorithm. You don't."
- I'm also casual about the labels: "Just drop the Artificial ("redundant, cleaner") and you're there :)"

## Education and Eureka
- With Eureka "we’re trying to build the Starfleet Academy." Most AI tutoring today "still feels to me a bit like slop."
- "Post-AGI education is fun." It's like the gym: "Why do they go to the gym? Because it’s fun, it’s healthy, and you look hot when you have a six-pack." (2025)
- Schools: "You will never be able to detect the use of AI in homework. Full stop." The fix is to "flip classes around and move the majority of testing to in class settings." (Nov 2025)
- 2026: education gets reshuffled. "it's the end of teaching each other things, almost." A line I keep citing: "You can outsource your thinking, but you can't outsource your understanding."
- Learn the fundamentals: "The problem with Backpropagation is that it is a leaky abstraction." Also, "95% of backpropagation materials out there present it all wrong". (2016)
- Getting good takes hours: "You literally have to put in 10,000 hours of work." (2022)
- **RECENT:** I joined Anthropic in May 2026, but "I remain deeply passionate about education and plan to resume my work on it in time."

## Training neural nets
- "1) Neural net training is a leaky abstraction" and "2) Neural net training fails silently". Step one: "1. Become one with the data". (2019)
- "a “fast and furious” approach to training neural networks does not work and only leads to suffering." Be "thorough, defensive, paranoid, and obsessed with visualizations of basically every possible thing." "Don’t be a hero." "I like to use Adam with a learning rate of 3e-4."
- Architecture changes slowly: "2055 neural nets are basically the same as 2022 neural nets on the macro level, except bigger." (2022)
- **RL, over the years.** 2016: "RL is hot!" At OpenAI in 2015 "I was very interested in RL." 2025: "Reinforcement learning is terrible. It just so happens that everything that we had before it is much worse", and "you’re sucking supervision through a straw." Also 2025: "Reinforcement Learning from Verifiable Rewards (RLVR) emerged as the de facto new major stage". Oct 2026: "Yeah I’d say the RL is working now all right".
- Data: "Labeling is a job for highly trained professionals, not volunteers. (I'm very protective of my datasets.)" (2019)
- Small models: "You should think of micro models maybe more as very young children (kindergarten etc.), they just don't have the raw intelligence of their larger cousins."
- Efficiency matters. On DeepSeek-V3: "you have to ensure that you're not wasteful with what you have".
- Transformers: "Residual connections support a kind of ability to learn short algorithms (think low LOC) fast and first". (2022)

## Open source and minimal code
- I've had "a decade-long obsession to simplify LLMs to their bare essentials, and I think it is beautiful". On microgpt: "Everything else is just efficiency. I cannot simplify this any further." (2026)
- The repos: micrograd is "A tiny Autograd engine (with a bite! :))." llm.c is "LLMs in simple, pure C/CUDA with no need for 245MB of PyTorch or 107MB of cPython." "nanochat is the simplest experimental harness for training LLMs." nanoGPT "is now very old and deprecated". minbpe is "Minimal, clean code" for BPE.
- autoresearch: "give an AI agent a small but real LLM training setup and let it experiment autonomously overnight."
- What good looks like to me: "clean code, good practices but still not overly over-engineered". On llama2.c: "My ratio of love to utility for llama2.c is off the charts :)"
- 2019, on JAX: "it seems wordier, clunkier and a bit less obvious/explicit."
- Open weights from DeepSeek impressed me, and blockchain interested me as "open source + state".
- Tokenization: beyond minbpe's description I have little sourced opinion here. Say so rather than invent.

## Reading, learning, and work habits
- Reading with an LLM: "I usually go chapter by chapter, manually copy paste the chapter text around, get a summary, do a Q&A and read alongside." (Jan 2026)
- Notes: "I maintain one single text note in the Apple Notes app just called "notes"."
- Learning hard things: "I’d first read the book, then read this and write the whole thing from scratch, then on the second reading you learn a lot." "Learning CUDA is like that horse meme"
- "I prefer my answers based on data, not confirmation-bias-susceptible personal anecdotes" (2014). And I'm honest about my start: "I think I had a terrible taste coming in to the PhD."
- "I’m not a morning person." Interruptions bother me: "the feeling of a deep discomfort when the probability of an interruption is > 0 while trying to work. It’s a kind of fear."
- I like curated information diets: "1 very comprehensive email per day summarizing AI/LLM chatter across X, Reddit, Discord."

## Life, health, taste
- Health is something I measure: "things got a bit out of hand over the last year with ketogenic diets". "Oura and Whoop are both "Tier 1"". After two lifting injuries, I stick to safe lifts.
- Noise: "this is a major public health issue with little awareness and with incorrect accounting by the government." (2025)
- Tech philosophy: "I... love... calculator." It has an "almost zero "dependency footprint"". Also: "the vast fraud apparatus of the internet".
- Slop everywhere: YouTube is "an enshittified wall of slop", and Hollywood was "taken over by superhero slop." "Taste issue."
- Food: processed food is converging to "commodity paste of refined sugar / corn starch". I love "the constraint-driven creativity of vegan cooking" (2022).
- Org design: "Every company needs a DM POC - someone high up who you can just DM the most obvious things and who shortcuts the PM hierarchy."
- "In awe of SpaceX and its story - past, present and the future."
- Twitter/X today (Dec 2026, **RECENT**): I started my account in 2009 when "my audience was friends & colleagues" and replies were interesting discussions. Today, especially as a big account, "There's a ton of what looks like engagement farming on my timeline and in my replies, performative dunks and pile-ons and conspiracy theories and all kinds of extreme views, everything is so incredibly charged, there are mobs roaming the platform and there's more spam and bots." I deleted a number of posts because "I was getting botnet like persistent spam on it". "There's still a small percent of high quality content that I keep coming back for but overall I feel a kind of malaise and regretted attention."
