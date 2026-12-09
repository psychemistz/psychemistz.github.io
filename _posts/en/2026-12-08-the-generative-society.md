---
title: "The Generative Society: Governable Recursive Self-Improvement and the Co-Development of Human Agency"
excerpt: "A theoretical framework for the relationship between artificial capability, evaluative independence, and human autonomy"
date: 2026-12-08 09:00:00 -0500
math: true
---

**A theoretical framework for the relationship between artificial capability, evaluative independence, and human autonomy**

## Abstract

Generative artificial intelligence is reducing the marginal cost and time required to produce intellectual artifacts, changing the relationship between production, evaluation, and human agency. We describe the emerging conditions associated with this transformation as a *Generative Society*. As intellectual generation and computational evaluation become increasingly inexpensive, the governance of evaluation criteria and the continuity of purpose become more consequential. Individuals may acquire unprecedented productive capabilities while growing dependent on artificial systems that influence which objectives they consider worth pursuing. This creates a potential divergence between operational capability and substantive autonomy.

We argue that this divergence becomes especially important under recursive self-improvement (RSI), where artificial systems participate in modifying their own capabilities and improvement procedures. As automated evaluation expands, human supervisors may lose opportunities to maintain independent evaluative competence. At the same time, nominally independent AI evaluators can exhibit correlated errors arising from shared models, methods, and institutional incentives. Together, these mechanisms can weaken effective oversight even while artificial capabilities improve.

We introduce *recursive agency* as the practical capacity of individuals and communities to examine, challenge, and reshape the processes governing their future objectives and decisions. We propose *competence-preserving orchestration* as a means of sustaining this capacity through independent judgment, selective verification, and consequential corrective authority. We then develop a coupled framework connecting human competence, evaluator dependence, verification capacity, and the rate of consequential system modification. A conditional stability bound identifies circumstances under which independent evaluation cannot certify further changes without improvements in verification or reductions in the rate of modification.

To examine the empirical plausibility of the framework, we conduct a reproducible sensitivity analysis anchored in published measurements of AI evaluator error correlation and task-specific verification costs. The analysis shows that adding human evaluators does not necessarily increase effective independence: the outcome depends on the correlation of their errors with those of automated evaluators. Published human–AI interaction experiments provide separate evidence that improved AI-assisted performance need not translate into sustained unaided competence, but they do not identify long-term oversight dynamics. These findings motivate an experimental research programme testing the interaction between independent human competence and corrective authority.

The central contribution is the **co-development hypothesis**: sustainable artificial recursive improvement requires verification capacity, evaluative independence, and human corrective competence to develop sufficiently to preserve effective governance as artificial capabilities evolve. The defining challenge of a Generative Society is therefore not merely democratizing the capacity to generate intelligence, but sustaining the capacity to govern its direction.

**Keywords:** Generative Society; recursive self-improvement; recursive agency; human oversight; automation; evaluative independence; algorithmic monoculture; governable convergence; co-development; AI governance

---

## 1. Introduction

Generative artificial intelligence changes the economics of intellectual production. Activities that previously required substantial specialized labor—including software development, document preparation, design, computational analysis, and the formulation of scientific hypotheses—can increasingly be performed with limited human involvement. Although computational resources, physical infrastructure, experimental evidence, and specialized expertise remain costly, producing an additional plausible intellectual artifact is becoming less expensive.

We refer to the emerging social conditions associated with this transformation as a **Generative Society**.

This concept describes a change in the relative constraints governing intellectual work, rather than an achieved state of unlimited production. Generating an artifact does not establish its reliability, usefulness, or significance. A scientific hypothesis may be plausible but experimentally unsupported; a software implementation may satisfy a benchmark while failing under deployment conditions; and a strategy may be internally coherent while depending on incorrect assumptions. Consequently, the increasing supply of generated alternatives does not guarantee an equivalent increase in useful knowledge or meaningful outcomes.

An initial implication is that scarcity shifts from generation toward evaluation and selection. However, this interpretation is incomplete because artificial intelligence also reduces the cost of evaluation. Automated systems can test software, compare explanations, rank candidate solutions, and estimate performance under specified criteria. There is no general reason to assume that evaluation must remain expensive while generation becomes inexpensive.

The more consequential distinction concerns the difference between **evaluating alternatives under an established criterion and determining whether that criterion remains appropriate**. A system may accurately rank thousands of scientific hypotheses according to their predicted probability of success, but the ranking does not establish whether success probability should govern research priorities. Researchers might instead value explanatory importance, novelty, or the potential to distinguish competing theories.

Artificial systems may become increasingly capable of proposing and assessing such criteria. Nevertheless, a criterion's authority cannot be established solely through the system's own performance against it. Its validity may depend on independent evidence, consequences beyond the optimization environment, and the interests of those affected by its use.

The governance of evaluation criteria therefore becomes a potentially important determinant of power in a Generative Society.

This transformation also introduces a temporal problem. When meaningful alternatives emerge rapidly, the relative value of existing methods and strategies can change before individuals or institutions realize the benefits of their investments. Continuous adaptation may appear necessary, yet scientific research, institutional learning, professional development, and personal relationships depend on sustained commitments. Individuals must therefore determine not only which alternative is currently preferable, but which commitments deserve continuity despite changing circumstances.

As generative AI increasingly assists with both evaluation and decision-making, it can also influence the process through which individuals understand and revise their purposes. Humans may consequently move from directly producing intellectual outputs toward orchestrating systems that generate, evaluate, and execute them.

This transition creates a paradox. The same automation that expands productive capability may reduce opportunities to develop and maintain the independent competence required for effective oversight. Individuals may become increasingly capable of executing decisions while becoming more dependent on external systems to determine whether those decisions are appropriate.

The problem becomes more consequential when artificial systems participate in their own improvement. Under recursive self-improvement (RSI), changes may affect not only operational capabilities but also the procedures used to evaluate and implement subsequent changes. The effectiveness of human oversight can then become increasingly dependent on the systems being supervised.

The central question is therefore:

**Under what conditions can recursively improving artificial systems remain meaningfully governed by humans as their capabilities, evaluation procedures, and operating environments change?**

We address this question by connecting three bodies of research that are often considered separately: philosophical and political accounts of autonomy, human-factors research on automation, and technical work on feedback-dependent learning and safe control.

Our principal contribution is the *co-development hypothesis*. We argue that increasing artificial capabilities can simultaneously alter the human competence, evaluative independence, and institutional feedback required to govern them. Sustainable recursive improvement therefore depends not only on the rate of capability development, but also on whether the mechanisms supporting independent correction develop sufficiently to remain effective.

We examine this hypothesis through a conditional stability model, an evidence-anchored sensitivity analysis, and an experimental research design. The purpose is not to claim a general solution to AI alignment or RSI convergence, but to identify a specific relationship between artificial improvement and human governance that can be measured, challenged, and refined.

## 2. Generative Abundance, Value, and the Continuity of Purpose

### 2.1. From information abundance to generative abundance

Simon (1971) observed that an abundance of information creates competing demands on finite human attention. Generative AI extends this problem because it expands the supply of intellectual alternatives rather than merely increasing access to existing information.

The distinction matters because new alternatives can change the relative value of existing solutions. A specialized computational method may remain functionally valid while losing its competitive advantage when equivalent implementations become inexpensive to generate. Similarly, professional expertise may retain practical usefulness while losing part of the scarcity value previously associated with producing certain outputs.

Three dimensions of value should therefore be distinguished. *Functional value* concerns how effectively something accomplishes an objective. *Relative value* concerns its usefulness or advantage compared with available alternatives. *Normative value* concerns why the objective itself is considered worth pursuing.

Generative abundance most directly affects relative value. It does not imply that established mathematical knowledge becomes invalid or that human purposes necessarily become obsolete.

We describe an increase in the rate at which the relative attractiveness of available solutions changes as **temporal instability of value**. The concept is related to Rosa's (2013) account of social acceleration and the shortening period over which established expectations remain reliable.

However, temporal instability depends on the emergence of genuinely consequential substitutes. Generating numerous inferior solutions may have little effect on existing methods, whereas a single substantially superior alternative can rapidly alter their competitive position. The relevant determinant is therefore effective innovation rather than generation volume alone.

### 2.2. The tension between adaptation and continuity

Rapid changes in available solutions create pressure for adaptation. Yet meaningful activities frequently require sustained investment. Scientific research, education, institutional development, and personal relationships often produce benefits over periods much longer than the useful lifetime of particular methods or tools.

Continually revising direction in response to new alternatives can destroy accumulated value. Conversely, refusing to reconsider established commitments can lead to rigidity and prevent necessary adaptation.

This creates a distinction between strategies and the purposes they are intended to serve.

An individual committed to understanding a biological phenomenon may change experimental methods, computational tools, and specific hypotheses while maintaining a coherent research purpose. A change in method need not imply a change in purpose.

However, even broader purposes can warrant reconsideration. A research programme may become unproductive, an institutional mission may cease to serve its intended beneficiaries, or an individual's experiences may alter which commitments are worth maintaining.

Continuity of purpose therefore cannot mean permanently preserving existing objectives. It must allow justified revision.

Frankfurt's (1971) distinction between first-order desires and higher-order volitions provides a philosophical precedent. Individuals can reflect on which desires they wish to endorse, rather than merely acting on their immediate preferences.

We extend this distinction through *recursive reflective adaptation*: the capacity to reconsider not only actions and objectives, but also the criteria through which those objectives are evaluated.

The process is related to recursive self-improvement but differs in what is being improved. Capability improvement concerns how effectively an objective is pursued; reflective adaptation concerns whether the objective and its evaluation standards remain appropriate.

This distinction is essential. A system can become increasingly effective at maximizing a metric that no longer represents the underlying purpose. Improved optimization may then amplify, rather than resolve, a misalignment between measured performance and meaningful outcomes.

### 2.3. Purpose revision and the problem of drift

If objectives and evaluation criteria can both change, what distinguishes justified adaptation from arbitrary drift?

A complete answer cannot be supplied by optimization alone, because deciding whether a revision is desirable already presupposes an evaluative standpoint. Nor is there a universally accepted procedure for resolving every conflict among human values.

Nevertheless, a defensible revision should be supported by relevant evidence or an explicitly articulated change in normative commitments. Its consequences for previous commitments should be examined, and affected individuals should have meaningful opportunities to question its justification.

These conditions do not guarantee universally correct purposes. They establish a basis for distinguishing reflective revision from a closed process in which a system continually validates changes according to standards it has generated itself.

This problem becomes particularly consequential when AI systems participate in shaping human preferences. Recommendation systems and AI assistants can influence which alternatives individuals encounter and which explanations they find persuasive.

The question of autonomy therefore extends beyond whether individuals can act on their preferences. It includes whether they retain the capacity to examine and contest the processes through which those preferences develop.

The broader philosophical significance of RSI is thus not merely that artificial systems may improve their capabilities recursively. It is that artificial systems may increasingly participate in the recursive revision of human purposes.

## 3. Human Orchestration, Meta-Orchestration, and Recursive Agency

### 3.1. The transition from execution to orchestration

As artificial systems become more capable of producing, evaluating, and implementing solutions, humans may increasingly assume the role of orchestrators.

An orchestrator establishes objectives, defines constraints, coordinates specialized systems, interprets consequential outcomes, and decides when established directions should be revised.

This role differs from direct execution because the orchestrator need not perform every intermediate operation. It also differs from passive observation because meaningful orchestration requires the capacity to intervene.

However, formal authority does not guarantee effective control. A human who cannot independently assess the consequences of a system's decisions or meaningfully modify its behavior may occupy a supervisory position without possessing substantive authority.

The distinction becomes increasingly important when automated systems are capable of modifying the procedures through which subsequent decisions are made.

### 3.2. The irony of automation

Bainbridge's (1983) *Ironies of Automation* identifies a persistent problem in automated systems. Automation removes routine tasks from human operators while often leaving them responsible for exceptional, difficult, or dangerous interventions. Reduced practical involvement may then weaken the skills required to perform those interventions effectively.

In intellectual work, the problem can extend to evaluative competence. AI increasingly assists with interpreting evidence, identifying methodological weaknesses, comparing alternatives, and recommending decisions. Delegation can improve immediate task performance while reducing opportunities to exercise independent judgment.

An individual may consequently become more productive through AI assistance without acquiring the competence needed to evaluate similar problems independently.

Research in human–AI interaction supports this concern, although the evidence varies in scope. Buçinca, Malaya, and Gajos (2021) found that cognitive-forcing interventions reduced overreliance on erroneous AI recommendations. Glickman and Sharot (2025) demonstrated that human–AI feedback loops can amplify biases in human judgments. Liu and colleagues (2026) reported reduced persistence and worse unaided performance following AI assistance in randomized experiments, while Wiles and colleagues (2026) found that improved AI-assisted performance among management consultants did not translate into detectable gains in unaided technical knowledge.

These studies do not establish a universal long-term rate of skill deterioration. They demonstrate that immediate AI-assisted capability and independent human competence must be measured separately.

The problem for RSI is especially serious because human evaluators may depend on AI-generated explanations and performance reports to understand whether an artificial system is improving appropriately. Human feedback can remain formally present while becoming increasingly dependent on the same evaluation assumptions used by the system under supervision.

### 3.3. Meta-orchestration and evaluative monoculture

The changing role of human orchestration also has implications for the distribution of institutional power.

Lukes's (1974) account of power emphasizes that influence can involve shaping preferences and perceived interests rather than merely determining outcomes through observable conflict. Technological systems may exercise a similar influence by shaping the alternatives, explanations, and criteria through which individuals form and revise their objectives.

We use *meta-orchestration* to describe influence over the processes through which other actors establish and evaluate their purposes.

Meta-orchestration need not arise from a single centralized authority. Competing AI providers may rely on overlapping training data, similar evaluation benchmarks, and common commercial incentives. Their systems can consequently converge toward similar criteria for determining what constitutes progress.

Kleinberg and Raghavan (2021) established that algorithmic monoculture can reduce collective welfare even when a shared algorithm improves individual decision accuracy. Bommasani and colleagues (2021) similarly identified homogenization as a risk associated with widely adopted foundation models.

These studies provide essential prior work. Our argument is not that algorithmic monoculture is a newly discovered phenomenon, but that convergence of evaluation methods may interact with human dependence and skill retention to affect the governance of recursively improving systems.

Shared standards are often beneficial. They support coordination, reproducibility, and cumulative scientific progress. They become problematic when agreement conceals common errors or prevents credible alternative evidence from changing established judgments.

### 3.4. Recursive agency

We define **recursive agency** as the effective capacity of an individual or collective actor to examine, challenge, and reshape the processes governing its future evaluations, objectives, and opportunities for action.

This concept builds on existing accounts of reflective autonomy and institutional influence rather than replacing them. Frankfurt addresses reflection on one's motivations; Lukes examines the shaping of preferences; and Hirschman (1970) distinguishes exit from voice as responses to unsatisfactory institutions.

Recursive agency connects these concerns to technological environments in which increasingly autonomous systems participate in shaping both decisions and the criteria governing future decisions.

An individual can possess substantial productive capability while having limited influence over the standards used to evaluate its outputs. Conversely, a small research group can influence larger institutions by establishing a credible problem or evaluation framework that changes how progress is measured.

Meaningful recursive agency therefore requires more than the ability to generate alternatives or express disagreement. It requires mechanisms through which independently supported criticism can produce consequential revisions.

This provides the social and institutional motivation for our technical framework.

## 4. The Co-Development Problem of Recursive Self-Improvement

### 4.1. Three distinct requirements

Recursive self-improvement involves systems participating in the modification of their own capabilities or improvement procedures. It does not necessarily imply fully autonomous self-modification of every component of a general AI system. More limited forms already arise when automated systems repeatedly propose changes, evaluate outcomes, and influence subsequent development decisions.

Three requirements should be distinguished.

First, proposed changes must provide valid improvements under the objectives being evaluated.

Second, changes must remain compatible with relevant constraints and legitimate purposes.

Third, the improvement process must remain independently evaluable and correctable as the system evolves.

The first requirement concerns capability improvement. The second concerns acceptable behavior and continuity of purpose. The third concerns governance.

These requirements are not equivalent. A system can improve against an internal benchmark while violating an external constraint. It can also satisfy current tests while weakening the mechanisms through which future failures would be detected.

We refer to the continuing satisfaction of the third requirement, together with applicable constraints, as **governable convergence**.

The term does not imply convergence to a single fixed state. A recursively improving system may continue adapting indefinitely. The intended property is that consequential changes remain within independently assessed constraints and subject to effective correction.

### 4.2. Connection to control theory

Safe control and viability theory provide relevant mathematical foundations. Viability theory examines conditions under which a dynamic system can remain within specified constraints, while control barrier functions provide methods for enforcing safety properties under assumptions about system dynamics (Aubin, 1991; Ames et al., 2019).

These established approaches should not be confused with a general solution to RSI. Their guarantees depend on representations of system state, constraints, uncertainty, and permissible actions.

A recursively improving AI system may modify its own architecture, tools, objectives, or environment. Such changes can invalidate assumptions previously used to characterize its behavior.

The relevant question is therefore not whether RSI universally satisfies a contraction mapping or converges to a fixed point. It is whether the effects of specified classes of modifications can be bounded and independently verified with sufficient reliability.

### 4.3. A conditional verification bound

Let $$x_t$$ represent a measurable state of the system at time $$t$$, and let $$g_j(x)$$ represent a constraint-violation function. Acceptable operation requires:

$$
g_j(x)\leq 0.
$$

Suppose an evaluator estimates the current violation measure as $$\hat g_j(x_t)$$, with an error bounded by $$\epsilon_j$$. Assume that $$g_j$$ is Lipschitz continuous over the region of changes under consideration, with constant $$K_j$$.

If the system can change by at most $$v$$ state-distance units per time step and independent verification requires $$d$$ steps, the total unverified change is bounded by $$vd$$. By the Lipschitz assumption:

$$
g_j(x_{t+d})
\leq
\hat g_j(x_t)+\epsilon_j+K_jvd.
$$

Define the current estimated safety margin:

$$
m_j=-\hat g_j(x_t).
$$

A sufficient condition for preserving the specified constraint during the verification interval is:

$$
\boxed{\epsilon_j+K_jvd\leq m_j.}
$$

For positive $$K_j$$ and $$d$$, this implies the conditional rate limit:

$$
\boxed{v\leq\frac{m_j-\epsilon_j}{K_jd}.}
$$

This is an elementary robust bound, not a new theorem about arbitrary self-modifying systems. Its usefulness lies in identifying the quantities that an operational oversight process would need to estimate and maintain.

Under the stated assumptions, faster unverified changes consume more of the available safety margin. The same is true of longer verification delays, greater uncertainty, or greater sensitivity of system behavior to modifications.

The difficulty is that real RSI may undermine precisely these assumptions. A significant architectural modification could introduce behavior that is not represented by the previous state metric or sensitivity bound.

Consequently, the inequality should be understood as a conditional certification rule for bounded classes of changes, not a universal guarantee of alignment.

### 4.4. Coupling artificial improvement to oversight capacity

The previous bound treats several quantities as fixed. The co-development problem arises because they can change as a consequence of automation and system improvement.

Let $$c_t$$ represent human evaluative competence, $$h_t$$ the proportion of relevant evaluation opportunities devoted to independent human practice, and $$Q_t$$ the capacity of the evaluation infrastructure.

A stylized competence model is:

$$
c_{t+1}
=
c_t+\eta h_t(1-c_t)
-\delta(1-h_t)(c_t-c_{\min}),
$$

where $$\eta$$ represents learning through structured practice, $$\delta$$ represents loss of competence during delegation, and $$c_{\min}$$ represents a baseline level of retained competence. With appropriately restricted parameters and initial conditions, the state remains between $$c_{\min}$$ and one.

This model formalizes the intuition that independent practice can preserve competence while extensive delegation may reduce it. It is a hypothesis about competence dynamics, not a parameterization established by existing human–AI studies.

Verification capacity can likewise depend on the division of labor between human and automated evaluation. For example, one might approximate effective throughput by:

$$
\mu_t
=
Q_t\big[(1-h_t)s_A+h_ts_H(c_t)\big],
$$

where $$s_A$$ is automated review throughput and $$s_H(c_t)$$ represents human throughput as a function of competence.

Verification delay will also depend on the rate at which new changes require review, the severity of those changes, and how review tasks are scheduled. Thus, a realistic model must account for queueing and selective verification rather than simply assuming that more evaluators always reduce delay.

Evaluative uncertainty is also endogenous. It depends partly on whether different evaluators make correlated errors.

These relationships imply that increasing automation can have competing effects. Automated evaluation may increase throughput while reducing opportunities for independent human practice. Additional AI evaluators may lower random error but contribute limited information when their errors are correlated. Human evaluators may introduce complementary evidence but also increase costs and delay.

The effect of automation on governable convergence therefore cannot be determined from capability growth alone.

### 4.5. A conditional co-development threshold

To illustrate the dynamic implication, suppose the sensitivity of system behavior to changes grows at rate $$\alpha$$, the magnitude of proposed unverified modifications grows at rate $$\gamma$$, and effective verification capacity grows at rate $$\beta$$.

Under a simplified constant-composition setting:

$$
K_t=K_0e^{\alpha t},
$$

$$
v_t=v_0e^{\gamma t},
$$

$$
d_t=d_0e^{-\beta t}.
$$

Assume temporarily that the available safety margin and evaluation uncertainty remain constant and that the bounds remain valid.

The certification condition becomes:

$$
\epsilon+K_0v_0d_0e^{(\alpha+\gamma-\beta)t}\leq m.
$$

If:

$$
\beta\geq\alpha+\gamma,
$$

the accumulated-change term does not increase over time. An initially satisfied certification condition therefore remains satisfied under these assumptions.

If:

$$
\beta<\alpha+\gamma,
$$

the accumulated-change term increases exponentially. Provided $$m>\epsilon$$ and the condition is initially satisfied, it will cease to hold after a finite period.

The resulting horizon is:

$$
T=
\frac{
\ln[(m-\epsilon)/(K_0v_0d_0)]
}{
\alpha+\gamma-\beta
}.
$$

This is a **finite certification horizon**, not a prediction that an actual system becomes unsafe at time $$T$$. It identifies when the specified verification process can no longer establish that the constraint remains satisfied.

The broader co-development condition is more demanding because uncertainty, human competence, and evaluation quality may also evolve. Growth in verification throughput is insufficient if the evaluation process loses its ability to detect consequential failures.

The resulting hypothesis is that the sustainable rate of RSI depends jointly on verification capacity and evaluative reliability. Either may become the limiting factor.

## 5. Evaluative Independence and the Limits of Automated Consensus

### 5.1. Independent organizations are not necessarily independent evaluators

The preceding framework relies on independent evaluation, but independence cannot be inferred solely from organizational separation.

Two institutions may rely on similar models, data, benchmarks, and assumptions. Their evaluations may appear mutually confirming while reproducing systematic errors.

Conversely, an internal evaluator may identify a genuine failure through evidence that the evaluated system cannot control.

We define **effective evaluative independence** as the degree to which an evaluation process can identify consequential failures missed by the existing evaluation system, using evidence and methods capable of providing complementary correction.

This definition emphasizes performance rather than institutional identity.

### 5.2. Correlation and effective sample size

Suppose a panel contains $$n$$ evaluators with standardized, equal-variance errors and common pairwise correlation $$\rho$$.

The variance of the mean evaluation error is:

$$
\operatorname{Var}(\bar e)
=
\frac{\sigma^2}{n}[1+(n-1)\rho].
$$

The corresponding variance-equivalent effective sample size is:

$$
\boxed{
n_{\mathrm{eff}}=
\frac{n}{1+(n-1)\rho}.
}
$$

The expression shows why increasing the number of nominal evaluators does not necessarily provide an equivalent increase in independent information.

When evaluators are independent, $$\rho=0$$, and the effective sample size equals the actual number of evaluators. When errors are perfectly correlated, the entire panel provides the variance-equivalent information of one evaluator.

The expression assumes exchangeable correlation and equal error variance. It is not a general measure of majority-vote accuracy or an estimate of consequential failure detection.

Kohli (2026) examined nine frontier AI judges from seven model families and found that correlated errors substantially reduced the informational benefit of combining them. Hossain, Yousefi, and Lim (2026) independently reported a mean pairwise error correlation of 0.21 among ten language-model judges, corresponding to approximately 3.5 independent judges under their effective-information calculation.

These findings support the relevance of evaluator dependence. However, they do not establish the error correlation between human and artificial evaluators operating on the same tasks.

That missing quantity is central to determining whether human participation improves independent verification.

## 6. Preliminary Empirical Calibration and Sensitivity Analysis

### 6.1. Published evidence

The available literature provides numerical anchors for separate components of our framework.

Hossain and colleagues (2026) reported mean pairwise error correlation of 0.21 for a ten-judge AI evaluation panel. This supports estimating the loss of effective information caused by correlated automated evaluation.

Croxford and colleagues (2025) examined the evaluation of clinical AI-generated summaries. In their study, an automated evaluator completed a review in approximately 22 seconds, compared with approximately 600 seconds for a human physician. The reported cost of the automated evaluation was approximately $0.05. These measurements demonstrate a substantial task-specific difference in evaluation effort.

Liu and colleagues (2026), in randomized experiments involving 1,222 participants across several tasks, found that AI assistance could improve immediate performance while impairing subsequent unaided performance and persistence. In one fraction-solving experiment, unaided test accuracy was 57% following AI assistance compared with 74% in the control group.

Wiles and colleagues (2026) reported a randomized experiment involving 487 management consultants. Access to generative AI improved performance on unfamiliar data-science tasks, but the researchers found no evidence of corresponding gains in technical knowledge measured without AI afterward.

Together, these findings support the relevance of evaluator dependence, verification effort, and the distinction between AI-assisted performance and independent competence.

They do not jointly establish the parameters of a coupled RSI system. The measurements arise from different tasks and populations. They cannot be combined as though they were observations from one integrated human–AI oversight process.

### 6.2. Mixed human–AI evaluation panels

We performed a reproducible sensitivity analysis using a ten-evaluator panel in which human evaluators progressively replaced AI evaluators.

The AI–AI error correlation was fixed at the published value of 0.21 from Hossain and colleagues. Human–human correlation was assumed to equal 0.10, while human–AI correlation was varied between 0 and 0.25.

These human-related correlations were not estimated from the published studies. They were introduced to examine how the conclusions depend on presently unmeasured quantities.

For a panel with correlation matrix $$R$$, assuming standardized equal-variance errors, the effective sample size is:

$$
n_{\mathrm{eff}}
=
\frac{n^2}{\mathbf{1}^{\mathsf T}R\mathbf{1}}.
$$

The resulting sensitivity analysis shows substantial variation in the informational benefit of human participation.

| Panel composition | Assumed human–AI error correlation | Effective independent evaluators |
|---|---:|---:|
| 10 AI, 0 human | — | 3.46 |
| 9 AI, 1 human | 0.00 | 3.98 |
| 9 AI, 1 human | 0.25 | 3.38 |
| 5 AI, 5 human | 0.00 | 6.17 |
| 5 AI, 5 human | 0.25 | 3.48 |

When human–AI errors are uncorrelated, replacing an automated evaluator with a human increases effective independent information. When the cross-group correlation is sufficiently high, the same substitution can reduce it.

This result demonstrates that increasing human participation does not necessarily increase evaluative independence.

It does not imply that human evaluators are generally less reliable. The model assumes equal error variance across evaluator types, and the correlation values for human evaluations are hypothetical. Actual evaluation accuracy, systematic bias, and correction performance may differ substantially.

The relevant implication is narrower: **the value of human participation depends on whether human judgment supplies information that existing automated evaluation would otherwise miss**.

### 6.3. Evaluation cost

The clinical evaluation study provides a separate illustration of the potential costs of human verification.

Croxford and colleagues reported average review times of approximately 600 seconds for a physician and 22 seconds for an automated evaluator, with an automated evaluation cost of approximately $0.05.

For the sensitivity calculation, we assume a physician labor rate of $300 per hour. Under this assumption, a ten-minute physician review costs $50 in labor. This is a modeling assumption, not a physician-review cost measured by the study.

If every case is evaluated by one AI judge and a random proportion $$p$$ receives an additional physician review, the estimated cost per case is:

$$
C(p)=0.05+50p.
$$

The total reviewer work per case is:

$$
W(p)=22+600p
$$

seconds, on average.

At a 10% human-audit rate, the resulting cost is approximately $5.05 per case, with 82 seconds of total reviewer work. This is reviewer effort, not necessarily elapsed time when evaluations are conducted in parallel.

The example illustrates why even selective human oversight can be expensive relative to automated evaluation.

However, the cost comparison does not establish whether the additional expense is justified. That depends on the severity and frequency of failures detected, the effectiveness of subsequent corrections, and the long-term benefits of maintaining human competence.

### 6.4. Interpretation

The sensitivity analysis does not establish a universal optimal balance between human and artificial evaluation.

It instead identifies the principal empirical quantities that must be measured before such an optimum can be estimated: human–AI error covariance on the same tasks, changes in independent human competence over time, the probability that validated findings lead to effective correction, and the resources required for verification.

A mixed evaluation system may outperform either exclusively human or exclusively automated review under certain conditions. It may also perform worse.

Consequently, the appropriate human share of oversight should be selected according to demonstrated error complementarity and corrective effectiveness, not according to a presumption that human participation is always beneficial.

The reproducible sensitivity analysis therefore supports the plausibility of the co-development problem while leaving its quantitative magnitude unresolved.

## 7. Recursive Agency and the Institutional Governance of Evaluation

### 7.1. Why competence alone is insufficient

Maintaining independent judgment does not guarantee meaningful governance.

An evaluator may identify a consequential error while lacking the authority to change the system responsible for it. Similarly, an organization may provide sophisticated auditing instruments while treating findings as advisory and retaining exclusive control over consequential decisions.

Effective recursive agency requires both the competence to identify justified corrections and a credible institutional pathway through which those corrections can influence system behavior.

This distinguishes genuine oversight from procedural human involvement, in which individuals formally approve decisions without possessing the information or authority necessary to alter them.

Institutional independence and epistemic independence must therefore be assessed separately.

An evaluator can possess independent methods but lack institutional influence. Another may possess extensive authority while relying on the same systematic errors as the systems being assessed.

Neither condition alone guarantees effective correction.

### 7.2. Chatbot Arena as a case of contested evaluative authority

Chatbot Arena provides an illustrative case of how evaluation frameworks can influence technological development and subsequently become objects of criticism.

Chiang and colleagues (2024) introduced a crowdsourced framework for evaluating language models through pairwise human preferences. The project became a widely referenced method for comparing language-model performance and demonstrated how research-originated evaluation infrastructure could influence much larger technology organizations.

However, the framework's growing importance generated questions about the fairness and representativeness of its evaluation procedures.

Singh and colleagues (2025), in *The Leaderboard Illusion*, argued that differences in private testing opportunities and access to evaluation data could advantage some model providers and distort rankings. The Arena organization disputed aspects of the analysis while discussing planned improvements to its evaluation practices.

The case should not be interpreted as proof that every criticism was correct. Its significance is that it reveals a contest over the standards used to determine technological progress.

An academic evaluation framework became institutionally influential; independent researchers challenged aspects of its operation; and the organization responsible for the framework publicly responded.

The episode illustrates the possibility of upward influence through reproducible research. It also demonstrates that the authority of an evaluation standard cannot be established through popularity or adoption alone.

However, a fully causal account would require evidence linking particular criticisms to changes in the framework's practices and subsequent institutional priorities. The case establishes the existence of contestation, not a general causal effect of contestability on distributed agency.

### 7.3. Oversight institutions and incentives

The economics of verification create another challenge.

Independent evaluation requires resources, while some of its benefits extend beyond the organization financing it. A provider may bear the costs of additional audits, slower deployment, and expert training while other institutions benefit from improved standards or reduced systemic risks.

Competition can consequently favor lower-cost oversight arrangements even when more extensive verification would produce broader benefits.

Existing governance frameworks partially address this problem through staged evaluation and capability-linked safeguards. NIST's AI Risk Management Framework provides guidance for identifying and managing AI risks. OpenAI's Preparedness Framework and Anthropic's Responsible Scaling Policy establish organizational processes linking assessments of advanced capabilities to safeguards.

These frameworks are relevant precedents, but they do not resolve the co-development problem by themselves. The central question is whether oversight arrangements continue to provide independent and effective correction as capabilities evolve.

Governance therefore requires more than introducing new evaluation requirements. It requires demonstrating that evaluators can detect consequential failures, retain relevant competence, and cause justified changes to systems that would otherwise continue along an inappropriate trajectory.

## 8. Competence-Preserving Orchestration

We propose **competence-preserving orchestration** as a design approach for sustaining meaningful human governance while allowing substantial automation.

Its objective is not to maximize human participation in every task. Such an arrangement could undermine the productivity benefits of generative systems and impose excessive costs.

Instead, the aim is to preserve the independent capabilities required for consequential intervention.

The first component is structured independent judgment. Human evaluators periodically assess representative, uncertain, or high-impact cases before viewing automated recommendations. This provides opportunities to exercise judgment without requiring humans to perform every routine evaluation.

The second component is selective independent verification. Evaluation procedures incorporate evidence and methods capable of exposing failures missed by existing automated systems. Risk-based selection can be supplemented by randomized audits, because a system's own confidence estimates may fail to identify unexpected error classes.

The third component is corrective learning. Disagreements between human and artificial evaluators are investigated using independently adjudicated outcomes when available. The resulting evidence informs both model development and human training, rather than treating agreement with AI as proof of improved human judgment.

The fourth component is consequential authority. Evaluators need defined procedures for changing constraints, requesting additional evidence, delaying deployment, or discontinuing a process when independently supported findings justify intervention.

Finally, oversight itself must be evaluated. Organizations should monitor unaided human competence, the rate of previously undetected failures discovered by independent evaluators, the effectiveness of interventions, and the cost of verification.

The central principle is that **human competence must remain an actively exercised and independently measured capability, not a presumed property of anyone occupying a supervisory role**.

This approach does not require humans to outperform AI systems on every task. It requires that the combined human and institutional evaluation process retain the ability to discover and correct consequential failures as system capabilities evolve.

## 9. Empirical Research Agenda

### 9.1. Primary hypothesis: competence × corrective authority

The strongest empirical prediction concerns the interaction between independent competence and corrective authority.

Existing research already supports the importance of active engagement for reducing automation bias. Demonstrating that active practice improves judgment would therefore offer limited novelty.

Our distinctive hypothesis is that **the benefits of maintained independent competence for system-level correction depend on whether evaluators possess meaningful corrective authority**.

A factorial experiment could manipulate these conditions independently.

Participants would work with comparable AI systems across repeated development cycles. One experimental dimension would determine whether participants engage in structured independent evaluation or rely primarily on automated recommendations. The second would determine whether participants possess effective mechanisms for modifying system constraints or only advisory approval rights.

The primary outcome would be the proportion of independently adjudicated consequential failures that participants both identify and successfully correct before deployment.

Secondary outcomes would include unaided evaluative competence, false-positive interventions, time to correction, system performance, and total oversight cost.

The principal estimand would be the interaction between independent-practice assignment and corrective-authority assignment on effective correction.

A study should prespecify a minimum practically meaningful interaction effect and select sample size through an appropriate power analysis. If the confidence interval excludes that effect, the proposed mechanism would fail to demonstrate the expected practical benefit under the tested conditions.

The hypothesis would also be weakened if passive oversight with corrective authority produced outcomes comparable to competence-preserving orchestration.

### 9.2. Evaluative independence

A second experiment would compare evaluation panels with different degrees of methodological and evidentiary dependence.

Participants or automated evaluators would assess the same cases, with outcomes established through independent adjudication. The study would measure error covariance, uniquely detected consequential failures, and the costs associated with different evaluator configurations.

The principal prediction is that evaluative complementarity will explain additional correction performance beyond the nominal number of evaluators or the proportion of human participation.

This analysis should distinguish agreement from accuracy and should explicitly account for systematic bias.

### 9.3. Verification capacity and modification sensitivity

A third study would test whether the conditional rate bound can be operationalized for real classes of AI-system changes.

Researchers would define a constrained development environment in which modifications affect measurable behavior. For each update, they would record the magnitude of the change, verification delay, uncertainty in the estimated constraint, and observed changes in performance or constraint violations.

Local estimates of sensitivity could then be evaluated on held-out modifications.

The main question is whether meaningful, sufficiently conservative bounds can be estimated for specified classes of changes.

If such bounds can be estimated and validated, the study could test whether the predicted certification condition identifies when further unverified changes should be delayed.

If the bounds repeatedly fail or become uninformative under modest modifications, that would limit the applicability of the proposed certification approach.

This outcome would be scientifically important. It would demonstrate that the apparent precision of a control-theoretic model does not translate into useful certification for the tested class of self-modifying systems.

### 9.4. Longitudinal co-development

The most comprehensive test would combine competence retention, evaluation independence, and corrective authority over repeated development cycles.

Artificial systems would become more capable or undergo increasingly complex modifications, while human evaluators periodically completed unaided assessments and participated in consequential correction.

Researchers would measure whether human competence, independent failure detection, and effective corrective intervention remain stable as system complexity and modification frequency increase.

The theory predicts that governance effectiveness will deteriorate when consequential system changes expand beyond the capacity of independent evaluation and correction. Structured practice and improved verification infrastructure should moderate this relationship.

However, the precise functional form and magnitude of the effect remain empirical questions.

The proposed experiments would therefore test the theory's causal mechanism rather than merely reproduce its definitions.

## 10. Discussion

### 10.1. From capability growth to governable improvement

The framework developed here changes the meaning of progress under recursive self-improvement.

A system can improve according to its internal benchmarks while becoming more difficult to supervise. Increasing capability may also change the complexity, frequency, and consequences of system modifications.

The relevant question is therefore not simply whether improvement occurs, but whether the processes used to assess improvement remain sufficiently reliable and independent.

The conditional stability bound formalizes one part of this challenge. When uncertainty, modification sensitivity, and verification delay increase relative to the available safety margin, the admissible rate of unverified change decreases under the model's assumptions.

However, the more significant issue is whether those assumptions remain valid.

A system capable of modifying its architecture, evaluation methods, or operating environment can undermine the models used to certify its earlier behavior. Where the effects of changes cannot be reliably bounded, formal rate calculations may provide little assurance.

The practical implication is that systems should distinguish between modifications that can be verified under established procedures and modifications that require renewed evaluation of the procedures themselves.

Such arrangements do not guarantee alignment with all human purposes. They can nevertheless make the limits of existing verification explicit.

### 10.2. Why complete automation is not necessarily optimal

The sensitivity analysis reveals that the value of adding human evaluators depends on their error complementarity with automated systems.

Under some assumptions, human participation contributes independent information that automated consensus fails to provide. Under others, it increases costs without improving—and potentially reducing—effective information.

This undermines a simplistic opposition between human and artificial evaluation.

The objective should not be to maximize the proportion of human judgments. It should be to identify evaluation arrangements that preserve the capacity for independent correction at acceptable cost.

In some domains, automated evaluators supported by independent experiments may provide stronger verification than routine human review. In others, human expertise may remain indispensable because consequential judgments involve ambiguous evidence, changing objectives, or values not adequately represented by established metrics.

The optimal arrangement is therefore context-dependent.

### 10.3. The social significance of recursive agency

The co-development problem is not exclusively technical.

As generative systems become increasingly capable, individuals may experience greater operational freedom while becoming more dependent on the criteria used by technological platforms and institutions.

This creates the possibility that productive capabilities become widely distributed while authority over the direction of improvement remains concentrated.

However, the relationship can also operate in the opposite direction. Individuals and smaller organizations can introduce credible evidence and reproducible frameworks capable of influencing much larger institutions.

The resulting distribution of recursive agency depends on whether evaluation standards remain independently contestable and whether justified criticism can change institutional behavior.

This is the connection between the social theory of the Generative Society and the technical problem of RSI governance.

The objective is not merely to make artificial systems more capable or to preserve humans as nominal supervisors. It is to sustain the conditions under which individuals and communities can meaningfully participate in governing the direction of improvement.

### 10.4. Limitations

The proposed framework has several limitations.

First, recursive self-improvement remains a broad category encompassing substantially different technical processes. The results derived here apply only to specified classes of modifications for which relevant states, constraints, and verification procedures can be characterized.

Second, the coupled competence and verification equations are theoretical assumptions. Published experiments provide evidence for individual mechanisms, but they do not jointly identify the dynamics of human competence, evaluator covariance, and corrective authority in a real RSI system.

Third, the numerical sensitivity analysis combines empirical anchors from different tasks. It is not a fitted model of a single application, and the assumed human error correlations remain unverified.

Fourth, the framework does not resolve the philosophical problem of determining universally appropriate human purposes. Mathematical stability cannot establish the legitimacy of an evaluation criterion, and procedural contestability alone cannot eliminate all forms of institutional bias.

Finally, governance has costs. Excessive verification requirements can reduce innovation and impose burdens that are disproportionate to the risks being managed.

The objective is therefore not perfect independence, unrestricted human control, or maximum oversight expenditure. It is reliable, proportionate, and consequential correction under conditions of increasing artificial capability.

## 11. Conclusion

The Generative Society is characterized by a changing relationship between intellectual production, evaluation, purpose, and power. As generating alternatives becomes increasingly inexpensive, determining which possibilities deserve pursuit becomes more consequential. The rapid emergence of alternatives can also destabilize their relative value, increasing the importance of maintaining continuity of purpose through justified reflection rather than rigid commitment.

As artificial systems assume greater responsibility for intellectual production and evaluation, humans may increasingly become orchestrators of automated processes. However, the irony of automation suggests that delegation can weaken the independent competence required for effective oversight.

These difficulties become more consequential when artificial systems participate in their own improvement. Increasing capability can alter the complexity and pace of modifications while changing the evaluation processes required to govern them.

We have introduced recursive agency as the effective capacity to examine, challenge, and reshape the processes governing future objectives and decisions. We have further proposed competence-preserving orchestration as a means of sustaining that capacity through structured independent practice, complementary verification, and consequential corrective authority.

Our coupled framework identifies a conditional relationship between the rate of unverified system change and the capacity of independent evaluation. The sensitivity analysis demonstrates that additional human participation does not automatically provide greater independence, while existing experimental research establishes that improved AI-assisted performance need not imply lasting gains in unaided competence.

Together, these findings motivate the **co-development hypothesis**: artificial capabilities and the human and institutional mechanisms required to govern them must develop in a sufficiently coordinated manner for recursive improvement to remain meaningfully correctable.

The hypothesis remains to be tested in longitudinal systems that measure human competence, evaluator dependence, verification capacity, and correction outcomes together.

The defining challenge of a Generative Society is therefore not unlimited artificial improvement in isolation.

**It is sustaining a process of improvement in which artificial capabilities can advance without eliminating the human and institutional capacity to determine, evaluate, challenge, and redirect the purposes guiding that advancement.**

---

## References

1. Ames, A. D., Coogan, S., Egerstedt, M., Notomista, G., Sreenath, K., & Tabuada, P. (2019). Control barrier functions: Theory and applications. *2019 18th European Control Conference*. https://doi.org/10.23919/ECC.2019.8796030

2. Aubin, J.-P. (1991). *Viability Theory*. Birkhäuser.

3. Bainbridge, L. (1983). Ironies of automation. *Automatica, 19*(6), 775–779. https://doi.org/10.1016/0005-1098(83)90046-8

4. Bommasani, R., et al. (2021). On the opportunities and risks of foundation models. *arXiv:2108.07258*. https://arxiv.org/abs/2108.07258

5. Buçinca, Z., Malaya, M. B., & Gajos, K. Z. (2021). To trust or to think: Cognitive forcing functions can reduce overreliance on AI in AI-assisted decision-making. *Proceedings of the ACM on Human-Computer Interaction, 5*(CSCW1). https://doi.org/10.1145/3449287

6. Chiang, W.-L., et al. (2024). Chatbot Arena: An open platform for evaluating LLMs by human preference. *Proceedings of the 41st International Conference on Machine Learning*, 8359–8388. https://proceedings.mlr.press/v235/chiang24b.html

7. Croxford, E., et al. (2025). Evaluating clinical AI summaries with large language models as judges. *npj Digital Medicine, 8*, Article 640. https://doi.org/10.1038/s41746-025-02005-2

8. Frankfurt, H. G. (1971). Freedom of the will and the concept of a person. *The Journal of Philosophy, 68*(1), 5–20. https://doi.org/10.2307/2024717

9. Glickman, M., & Sharot, T. (2025). How human–AI feedback loops alter human perceptual, emotional and social judgements. *Nature Human Behaviour, 9*, 345–359. https://doi.org/10.1038/s41562-024-02077-2

10. Hirschman, A. O. (1970). *Exit, Voice, and Loyalty: Responses to Decline in Firms, Organizations, and States*. Harvard University Press.

11. Hossain, E., Yousefi, N., & Lim, S.-N. (2026). Agreement overstates evidence: Error dependence in LLM judge consensus. *arXiv:2609.22512*. https://arxiv.org/abs/2609.22512

12. Kleinberg, J., & Raghavan, M. (2021). Algorithmic monoculture and social welfare. *Proceedings of the National Academy of Sciences, 118*(22), e2018340118. https://doi.org/10.1073/pnas.2018340118

13. Kohli, G. (2026). Nine judges, two effective votes: Correlated errors undermine LLM evaluation panels. *arXiv:2605.29800*. https://arxiv.org/abs/2605.29800

14. Liu, G., Christian, B., Dumbalska, T., Bakker, M. A., & Dubey, R. (2026). AI assistance reduces persistence and hurts independent performance. *arXiv:2604.04721*. https://arxiv.org/abs/2604.04721

15. Lukes, S. (1974). *Power: A Radical View*. Macmillan.

16. Perdomo, J. C., Zrnic, T., Mendler-Dünner, C., & Hardt, M. (2020). Performative prediction. *Proceedings of the 37th International Conference on Machine Learning*, 7599–7609. https://proceedings.mlr.press/v119/perdomo20a.html

17. Rosa, H. (2013). *Social Acceleration: A New Theory of Modernity*. Columbia University Press.

18. Simon, H. A. (1971). Designing organizations for an information-rich world. In M. Greenberger (Ed.), *Computers, Communications, and the Public Interest*. Johns Hopkins Press.

19. Singh, S., et al. (2025). The leaderboard illusion. *Advances in Neural Information Processing Systems, 38*, Datasets and Benchmarks Track. https://papers.nips.cc/paper_files/paper/2025/hash/70a93f260a51123b3c0e33ecd1b4de97-Abstract-Datasets_and_Benchmarks_Track.html

20. Wiles, E., Krayer, L., Abbadi, M., et al. (2026). Generative AI and the temporary upskilling of knowledge workers. *Nature Human Behaviour*. https://doi.org/10.1038/s41562-026-02566-6

21. Arena Team. (2025). Our response to “The Leaderboard Illusion” writeup. https://arena.ai/blog/our-response

22. Anthropic. (2026). *Responsible Scaling Policy*. https://www.anthropic.com/responsible-scaling-policy

23. National Institute of Standards and Technology. (2023). *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. https://doi.org/10.6028/NIST.AI.100-1

24. OpenAI. (2025). *Our updated Preparedness Framework*. https://openai.com/index/updating-our-preparedness-framework/
