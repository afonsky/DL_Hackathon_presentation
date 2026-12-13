---
class: hackathon
---

# About the hackathon

<div>The course’s <a href="https://colab.research.google.com/drive/1owkYjuRGkx050LQnM3b3yTzd0Dr2XbeV">Kaggle competition rules</a> apply with these exceptions.</div>

<div class="check-in">
  <carbon-camera />
  <div><b>In person only.</b> During the hackathon, take a selfie with a teaching team member in <b>R301</b>.</div>
</div>

<div class="timeline">
  <carbon-time /> <strong>14:40</strong> Start
  <span></span> <b>Up to 15 submissions</b> <span></span>
  <carbon-flag /> <strong>17:40</strong> Deadline
</div>

<div class="allowed">
  <strong><carbon-machine-learning-model /> Models</strong>
  <div>Any Classical ML or DL model on CPU, GPU or TPU in Colab infrastructure.</div>
  <strong><carbon-settings /> Techniques</strong>
  <div>Engineer features, tune hyperparameters and optimizers, regularize,<br>under- or oversample, use stepwise selection and reduce dimensions.</div>
  <strong><carbon-chat-bot /> LLMs</strong>
  <div>Assistance only. Document all use as shown on the next slide.</div>
</div>

<div class="penalty">
  <carbon-close-filled class="text-red-600" />
  <div><b>Grade of 0</b> for late submissions or code that fails to run from start to finish in Colab.</div>
</div>

<div class="penalty">
  <carbon-warning-alt-filled class="text-amber-500" />
  <div>If the code does not reproduce the LB score, <b>lower value is taken and a penalty is applied.</b></div>
</div>

<div class="penalty">
  <carbon-misuse class="text-red-600" />
  <div>Teams that break the rules <b>can't be Hackathon winners</b> (see slide 4), regardless of their LB score.</div>
</div>

<style>
.hackathon { font-size: 20px; line-height: 1.45; }
.check-in, .timeline, .allowed strong, .penalty {
  display: flex;
  align-items: center;
  gap: 0.6em;
}
.check-in, .penalty { margin-top: 0.4em; }
.penalty { align-items: flex-start; }
.hackathon svg { font-size: 1.25em; flex-shrink: 0; }
.check-in svg, .timeline svg, .allowed svg { color: var(--slidev-theme-primary); }
.timeline {
  margin-top: 0.55em;
  padding-block: 0.45em;
  border-block: 1px solid #5d839266;
}
.timeline strong { font-size: 1.35em; }
.timeline span { flex: 1; border-top: 2px solid #5d839288; }
.allowed {
  display: grid;
  grid-template-columns: 10em 1fr;
}
.allowed > * {
  padding-block: 0.4em;
  border-bottom: 1px solid #5d839233;
}
</style>

---
class: llm-usage
---

# How to document LLM use

<div class="rules">
  <carbon-checkmark-filled class="text-emerald-600" />
  <div>Use LLMs for support only, such as brainstorming, drafting or clarifying concepts.</div>
  <carbon-close-filled class="text-red-600" />
  <div>Never use an LLM to generate code, a complete solution or your LLM usage report/reflection.</div>
</div>

<div class="report">
  <strong><carbon-machine-learning-model /> Model & platform</strong>
  <div>List the model’s full name, version and mode.<br>Add the platform URL and, if applicable, the app or interface.</div>
  <strong><carbon-chat /> Chat history</strong>
  <div>
    Include each relevant chat in full, in chronological order.
    <div class="sequence">
      Prompt 1 <carbon-arrow-right /> Reply 1 <carbon-arrow-right />
      Prompt 2 <carbon-arrow-right /> Reply 2 <carbon-arrow-right /> …
    </div>
  </div>
  <strong><carbon-edit /> Your reflection</strong>
  <div>Which task did it help with? How useful and reliable was its output?<br>How did you check or revise it for accuracy and originality?</div>
</div>

<div class="integrity">
  <carbon-warning-alt-filled class="text-amber-500" />
  <div><b>Undocumented LLM use violates academic integrity rules</b> and may count as plagiarism.<br>The teaching team decides whether a submission shows signs of undisclosed use.</div>
</div>

<style>
.llm-usage { font-size: 20px; line-height: 1.45; }
.rules, .integrity {
  display: grid;
  grid-template-columns: auto 1fr;
  gap: 0.4em 0.65em;
}
.rules svg, .integrity svg, .report strong svg { font-size: 1.25em; }
.report {
  display: grid;
  grid-template-columns: 12em 1fr;
  margin: 1em 0;
  border-block: 1px solid #5d839266;
}
.report > * { padding-block: 0.65em; }
.report > :nth-child(n+3) { border-top: 1px solid #5d839233; }
.report strong, .sequence {
  display: flex;
  align-items: center;
  gap: 0.6em;
}
.report svg { color: var(--slidev-theme-primary); }
.sequence { margin-top: 0.25em; font-weight: 600; }
</style>

---
class: perks
---

# Grades and perks

<div class="notice">
  <carbon-calendar />
  <div>We’ll announce hackathon grades within <b>10 calendar days</b>.</div>
</div>

<div class="notice">
  <carbon-trophy />
  <div>The top 8 finishers earn <b>10 points per assessment</b> of their choice.</div>
</div>

<div class="rewards">
  <div v-for="(rank, i) in ['1st', '2nd', '3rd', '4th–8th']" :key="rank" class="reward">
    <strong><span aria-hidden="true">{{ ['🥇', '🥈', '🥉', '🏅'][i] }}</span> {{ rank }} place</strong>
    <div class="bar" aria-hidden="true">
      <span v-for="n in 4 - i" :key="n"></span>
    </div>
    <div><b>{{ 4 - i }}</b> {{ i === 3 ? 'assessment' : 'assessments' }}</div>
  </div>
</div>

<div class="notice">
  <carbon-task />
  <div>Choose from <b>quizzes</b>, <b>home assignments</b> or <b>Kaggle competitions</b>.</div>
</div>

<style>
.perks { font-size: 21px; line-height: 1.45; }
.notice, .reward strong {
  display: flex;
  align-items: center;
  gap: 0.6em;
}
.notice + .notice { margin-top: 0.6em; }
.notice svg { font-size: 1.25em; color: var(--slidev-theme-primary); }
.rewards {
  margin: 1em 0;
  border-block: 1px solid #5d839266;
}
.reward {
  display: grid;
  grid-template-columns: 10em 1fr 8em;
  align-items: center;
  gap: 1.5em;
  padding-block: 0.65em;
}
.reward + .reward { border-top: 1px solid #5d839233; }
.reward strong span, .reward b { font-size: 1.3em; }
.bar {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 0.25em;
}
.bar span { height: 0.8em; background: var(--slidev-theme-primary); }
</style>


---
layout: center
class: text-center
hideInToc: true
---

<br>

# Hackathon Challenge

---
layout: none
title: Which buoys checked in?
---

<BuoyCallsigns />