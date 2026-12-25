---
title: "Transparency Hub: Voluntary Commitments, August 2025"
source_url: https://www-cdn.anthropic.com/5fb26a6974468f83ce87b4799a7ac957ce9d8f96.pdf
description: "PDF, 14 pages"
published: 2025-08-28
---

# Transparency Hub: Voluntary Commitments, August 2025

**Anthropic·s Transparency Hub**

A look at Anthropic's key processes, programs, and practices for responsible AI development.

Executive Summary

Last updated August 28, 2025

Below is information about how we are meeting and working towards our voluntary commitments. Our experience with multiple voluntary frameworks has revealed consistent themes, as well as considerable overlap in their core requirements around safety, security, and responsible development. We are providing an overview organized by key areas of focus. We welcome feedback from the AI community and policymakers to inform our future work.

## Risk Assessment and Mitigation

### Responsible Scaling Policy

In September 2023, we published the first version of our [Responsible Scaling Policy](../../../news/2024/updated-responsible-scaling-policy.md) (RSP), our framework for managing potential catastrophic risks from models.

The policy is centered around implementing safeguards which are proportional to the identified risks. As AI models become more powerful, they require stronger protections. When models reach certain capability thresholds, we will implement additional safeguards around security and deployment.

The RSP is designed to evolve as our understanding of AI risks improves, while maintaining this fundamental commitment to safety. It serves both as our internal guidebook and as a model for industry-wide safety standards.

Related Commitments: G7 Hiroshima Process International Code of Conduct; AI Seoul Summit's Frontier AI Safety Commitments; Seoul AI Business Pledge

### Risk Identification

Anthropic works to identify a wide spectrum of potential risks from AI systems:

For catastrophic risks addressed in our [Responsible Scaling Policy](../../../news/2024/updated-responsible-scaling-policy.md) (RSP), we have identified Capability Thresholds, which correspond to different levels of required security and deployment measures We have adopted capability thresholds for CBRN weapons and autonomous AI research and development.

We also study and assess risks in other domains, including cybersecurity; autonomous capabilities; societal impacts like [representation](../../../research/2023/representation-of-global-opinions.md) and [discrimination;](https://arxiv.org/abs/2312.03689) and [child safety](../../../news/2024/child-safety-principles.md) and [election integrity.](../../../news/2024/elections-related-risks.md)

This system is dynamic and evolving. We also regularly update our [Usage Policy](../../../company/legal/usage-policy.md) to reflect new insights into how our models are being used and adjust our risk identification and assessment strategies accordingly.

Related Commitments: AI Seoul Summit's Frontier AI Safety Commitments

### Internal and External Risk Assessments

Anthropic employs a multi-faceted approach to assessing and mitigating catastrophic and non-catastrophic risks across the AI lifecycle. For example, we may employ the following techniques:

1. Regular evaluations: We conduct systematic evaluations at defined intervals to detect warning signs of increased catastrophic risks.
2. Threat modeling: We collaborate with external experts to develop detailed threat models, particularly in high-risk areas as outlined in our RSP.
3. Red team testing: We employ both internal and external red teaming to proactively identify vulnerabilities and potential misuse scenarios. This includes testing for issues like deception, jailbreaking, emergent capabilities, as well as potential misuse scenarios for risks covered under our [Usage Policy,](../../../company/legal/usage-policy.md) such as engaging in fraud or inciting violence.
4. Expert consultations: We integrate feedback from external subject matter experts to ensure our risk identification processes are robust.
5. External evaluations: We have worked with a variety of independent organizations to conduct additional testing and evaluation of our models, including the UK AI Security Institute (UK AISI), the US Center for AI Standards and Innovation (US CAISI), and Model Evaluation and Threat Research (METR).
6. Research on emergent risks: Our research teams actively investigate potential future risks, such as autonomous AI R&D. We share some of these research findings on our Frontier Red Team·s blog, http://red.anthropic.com/, and our Alignment Science Team·s blog, http://alignment.anthropic.com/
7. Policy vulnerability testing (PVT): Our Safeguards team conducts in-depth testing on a variety of policy topics covered under our [Usage Policy.](../../../company/legal/usage-policy.md)
8. Pre-deployment testing: Before releasing new models, we conduct thorough testing to identify potential risks.
9. External certifications: Our compliance team works to achieve accredited certifications that provide independent validation of our risk frameworks. We achieved the [ISO/IEC 42001:2023 standard](https://www.iso.org/standard/81230.html) for our AI management system, which is the first international standard outlining requirements for AI governance and helps ensure AI systems are developed and used responsibly.

Related Commitments: G7 Hiroshima Process International Code of Conduct; AI Seoul Summit's Frontier AI Safety Commitments; Seoul AI Business Pledge

### Post-Deployment Monitoring

We regularly update our [Usage Policy](../../../company/legal/usage-policy.md) and our classifiers based on how our models are being used in practice. Additionally, Anthropic has also established multiple mechanisms for receiving reports of potential security vulnerabilities and other safety issues from third parties:

1. Responsible Disclosure Policy: We have a publicly accessible [Responsible Disclosure Policy](../../../company/responsible-disclosure-policy.md) on our website with a reporting form for security-related vulnerabilities.
2. Bug Bounty Program: We operate private bug bounty programs through HackerOne, including programs for identifying vulnerabilities in our [models](../../../news/2024/model-safety-bug-bounty.md) and [security vulnerabilities.](https://hackerone.com/anthropic-vdp?type=team)
3. Safety Issue Reporting: Claude.ai and Claude API users can report safety issues,
    - jailbreaks·, and similar concerns at usersafety@anthropic.com.
4. Engagement with Research Community: We maintain open channels of communication with the broader AI research community, allowing for informal reporting of potential issues or concerns.

Anthropic employees can report AI safety-related concerns through three main channels: an emergency alerting and response system for incidents involving potential harmful uses of our services, a general concern sharing forum for suggesting safety improvements, and an anonymous channel specifically for [reporting potential violations of our AI safety commitments under the Responsible Scaling Policy](../../../company/responsible-scaling-policy.md). These channels ensure staff can escalate everything from immediate concerns to long-term safety risks, with confidentiality protections in place so that employees can raise concerns without fear of retaliation.

Related Commitments: G7 Hiroshima Process International Code of Conduct

### Information Sharing on Risks and Threats

1. We are a founding member of the [Frontier Model Forum (FMF),](https://www.frontiermodelforum.org/) an industry organization developing safety research, standards, and evaluations for AI safety and responsibility.
2. We collaborate with government organizations like the UK AI Security Institute and US Center for AI Standards and Innovation for independent testing.
3. We partner with academic researchers and may fund third-party evaluations to advance the science of AI safety and evaluation.
4. We work with domain experts to improve our risk assessments in specific areas.
5. We engage globally on topics such as child safety and election integrity, collaborating with civil society, industry, and governments to share research and gain insights.

Related Commitments: G7 Hiroshima Process International Code of Conduct; AI Seoul Summit's Frontier AI Safety Commitments; Seoul AI Business Pledge

Anthropic implements a number of operational and cybersecurity best practices:

1. Cybersecurity Controls: We implement a [comprehensive cybersecurity program](https://trust.anthropic.com/) and [cybersecurity safeguards](../../../company/responsible-scaling-policy.md) specifically tailored for AI model development.
2. Third-Party Evaluations: We engage with independent assessors to evaluate the effectiveness of our cybersecurity measures and participate in third-party test and evaluation schemes periodically. We make these attestation and compliance artifacts available on our [Trust Center.](https://trust.anthropic.com/)
3. Regular Threat Modeling: We perform regular reviews and updates to our threat model considering tactics, techniques, and procedures used by sophisticated threat actors.
4. AI-Specific Risk Mitigation: We conduct research on making models more resistant to prompt injection and other [adversarial "jailbreaking" techniques](../../../research/2024/many-shot-jailbreaking.md). We also use red teaming to evaluate model vulnerabilities and implement mitigations.
5. Supply Chain Security: We implement inspection and control measures over our third-party supply chain to mitigate potential risks.
6. Enterprise Customers: We offer enterprise-grade security features to ensure customer data is handled safely and securely. These features include [SSO, SCIM, audit logs, and role-based permissions](https://support.anthropic.com/en/collections/10351014-enterprise-plan-features). See more in our [Help Center.](../../../help/plans-team/what-is-the-enterprise-plan.md)

Related Commitments: G7 Hiroshima Process International Code of Conduct

### Cybersecurity During External Testing

We protect the security of the environment of our models, including during evaluations:

Models are protected by two-party controls, with explicit per-user access validation and multifactor authentication.

Internal model evaluations are performed within our own infrastructure, while external evaluations use API access with ·zero data retention· settings to prevent content storage.

Related Commitments: G7 Hiroshima Process International Code of Conduct

controls. We implement technical measures to respect intellectual property rights, including respecting robots.txt.

More details can be found in our [Privacy Center,](https://privacy.anthropic.com/en/) [Help Center,](../../../help/privacy-center/how-long-we-store-data-consumer.md) and our [Privacy Policy.](../../../company/legal/consumer-terms.md#privacy)

Related Commitments: G7 Hiroshima Process International Code of Conduct

## Public Awareness

### Advancements of Global Technical Standards

Anthropic contributes to the development of international technical standards and best practices:

We collaborated with NIST to support development of their AI Risk Management Framework by sharing insights from our technical safety research for incorporation into the companion [playbook.](https://www.nist.gov/itl/ai-risk-management-framework/nist-ai-rmf-playbook)

We co-founded and are an active member in the [Frontier Model Forum (FMF),](https://www.frontiermodelforum.org/) which, among other aims, seeks to advance AI safety research, standards and evaluations.

We are a founding member of [CoSAI](https://www.coalitionforsecureai.org/) and serve on the Executive and Technical Steering Committees and on several working groups.

We collaborate with the Cloud Security Alliance (CSA) on the development of controls applicable to the AI industry and assist in the development of diligence efforts that could take place based on those controls.

We are actively contributing to the development of [standards for evaluating models](../../../news/2024/third-party-model-evaluations.md) and [third-party testing,](../../../news/2024/third-party-testing.md) by launching an initiative to fund evaluations developed by third-party organizations that can effectively measure advanced capabilities in AI models and by proposing a third-party testing regime.

Related Commitments: G7 Hiroshima Process International Code of Conduct; Seoul AI Business Pledge

### Public Report on AI Systems

Anthropic publishes and maintains detailed information on our models and practices:

1. [System Cards:](../../system-cards/old/claude-4-v2.md) With each new model family release, we publish a detailed model documentation in a model or system card or addendum. These cards provide information about model capabilities and performance across various benchmarks; known limitations and potential risks; results of safety evaluations and red teaming; information on model training; and more.
2. [Responsible Scaling Policy (RSP):](../rsp/rsp-2-0.md) We make public our RSP that outlines our framework for evaluating and mitigating potential catastrophic risks posed by AI systems.
3. [Research:](https://www.anthropic.com/research) We regularly publish research on cutting edge safety, [interpretability,](https://transformer-circuits.pub/) [societal impacts,](../../../research/2024/measuring-model-persuasiveness.md) [alignment,](https://alignment.anthropic.com/) and [frontier red teaming.](https://red.anthropic.com/)
4. [Usage Policy:](../../../company/legal/usage-policy.md) Our Usage Policy is intended to help our users stay safe and help ensure our products and services are being used responsibly. Our [Safeguards Help Center](https://support.anthropic.com/en/collections/4078535-safeguards) provides additional best practices and recommendations.
5. [User Guides:](../../../api-guides/home.md) We publish a suite of reference documents for users to learn more about Claude·s capabilities and appropriate uses including a [Prompt Library,](../../../api-guides/build-with-claude/prompt-engineering/claude-prompting-best-practices.md) [Prompt Engineering Guidelines,](../../../api-guides/build-with-claude/prompt-engineering/overview.md) [Release Notes](../../../api-guides/release-notes/overview.md), and [System Prompt](../../../api-guides/release-notes/system-prompts/overview.md) updates.
6. [MCP Directory Policy:](../../../help/general/anthropic-mcp-directory-policy.md) We review remote MCP servers included in our connections directory to ensure they meet our standards for safety, security, and compatibility with other servers as outlined in our MCP Directory Policy.

Related Commitments: G7 Hiroshima Process International Code of Conduct; AI Seoul Summit's Frontier AI Safety Commitments; Seoul AI Business Pledge

### Transparency of AI Generation

Claude currently has multimodal input capabilities and text-based outputs, including text-based artifacts and text-to-speech voice output. While watermarking is most commonly applied to image outputs, which we do not currently provide, we continue to work across industry and academia to explore and stay abreast of technological developments in this area.

Related Commitments: G7 Hiroshima Process International Code of Conduct; Seoul AI Business Pledge

Many of our enterprise customers leverage Claude to increase public health, environmental, and social benefits:

Educational startups like [Juni Learning,](../../../news/2023/introducing-claude.md) which has integrated Claude to help its students achieve academic success, delivering conversational assistance at the level of a true tutor, across a range of subjects like math and critical reading;

Climate companies like [BrainBox AI,](https://caylent.com/case-study/brain-box-ai) whose AI technology partners enabled building operators to reduce energy costs by up to 25% and greenhouse gas emissions by up to 40%; and

[Pfizer](https://www.aboutamazon.com/news/aws/amazon-bedrock-anthropic-ai-claude-3), one of the world's premier biopharmaceutical companies, which is using Claude in the discovery of potential treatments for cancer to get breakthroughs to patients faster. With Claude, Pfizer can gather relevant data and scientific content in a fraction of the time, and then use it to assess trends and generate and validate oncology targets, improving the probability of success.

Read more here: [Customer use cases](https://www.anthropic.com/customers)

We also have [researcher access programs to](../../../help/api-console/external-researcher-access-program.md) provide free Claude credits for researchers advancing AI research. And we support critical infrastructure research through [a contribution to Carnegie Mellon University](../../../news/2025/investing-in-energy-for-ai.md) to advance AI-powered energy solutions and build the cybersecurity workforce needed to protect America·s energy infrastructure.

Anthropic also conducts research on [election integrity](../../../news/2024/elections-related-risks.md), [discriminatory](https://arxiv.org/abs/2312.03689) model outputs, [emotional impacts of AI,](../../../research/2025/support-advice-and-companionship.md) and more. We have created [Constitutional AI in](../../../news/2023/claudes-constitution.md) an effort to better align our models with human values. Within this spirit, we also ran an experiment and published our findings on [·Collective Constitutional AI,· an effort](../../../research/2023/collective-constitutional-ai.md) to collect and incorporate a diverse range of human perspectives and ethical stances into a sample model's training, aiming to create a more globally representative and culturally sensitive AI system.

Related Commitments: G7 Hiroshima Process International Code of Conduct; Seoul AI Business Pledge

### Economic Impact Research

We launched the [Anthropic Economic Index, an](https://www.anthropic.com/economic-index) initiative aimed at understanding AI's effects on labor markets and the economy over time. The index provides analysis based on millions of anonymized Claude conversations, offering insights into how AI is being incorporated into real-world tasks across the modern economy. As part of this effort, we are open sourcing the dataset underpinning our analysis and inviting economists, policy experts, and researchers to provide input on the Index. We plan to release regular updates to support longitudinal analysis of AI use patterns over time.

We·ve also launched our [Economic Future Program, a](../../../news/2025/economic-futures-program.md) multidisciplinary program funding research grants, policy development, and data infrastructure to help society understand and navigate AI's economic transformation. To kickoff the program, we will offer grants between $10,000 and $50,000 for empirical research on AI·s economic impacts. These grants seek to rapidly develop a robust evidence base that can inform policymakers and future research initiatives.

Related Commitments: G7 Hiroshima Process International Code of Conduct; Seoul AI Business Pledge

### AI Education and Professional Development

Anthropic enables organizations and professionals to learn and work with AI tools:

1. As part of our [Anthropic Academy,](https://www.anthropic.com/learn) which provides learning resources from API development guides to enterprise best practices, we also created an [AI Fluency Course.](https://www.anthropic.com/ai-fluency) This course is a foundational resource to provide individuals everywhere with advice on effective, efficient, ethical, and safe human-AI collaboration.
2. [Claude for Education](../../../product/solutions/education.md) helps universities maintain academic integrity while incorporating AI tools in education, backed by Anthropic·s commitment to safety.
3. We launched [Claude for Enterprise,](../../../blog/2024/claude-for-enterprise.md) which helps organizations securely collaborate using internal knowledge in our AI chatbot.
4. Our [Prompt Library](../../../api-guides/build-with-claude/prompt-engineering/claude-prompting-best-practices.md) provides a library of optimized prompts for business and personal tasks.
5. We maintain academic partnerships and created an [External Researcher Access](../../../help/api-console/external-researcher-access-program.md) program to foster collaboration between industry and academia.
6. As part of the [White House's Pledge to America's Youth](https://www.whitehouse.gov/edai/) initiative, we are investing in AI cybersecurity education for K-12 students and educators while supporting programs that prepare young Americans to become the next generation of leaders in these critical fields.

Related Commitments: Seoul AI Business Pledge

Claude is available in [over 160 countries](../../../company/legal/supported-regions.md). We will continue to invest and grow our efforts to internationalize our products in an inclusive and localized way.

We support the National AI Research Resource (NAIRR), which is a public-private partnership through the National Science Foundation that connects U.S. researchers to computational, data, software, model and training resources to enable increased AI research and education.

We endorsed the [CREATE AI Act to](https://www.congress.gov/bill/118th-congress/senate-bill/2714) authorize the NAIRR and are participating in the [NAIRR pilot at the National Science Foundation.](https://new.nsf.gov/focus-areas/artificial-intelligence/nairr)

Related Commitments: Seoul AI Business Pledge

## System Safeguard Commitments

In the following sections, we'll focus specifically on how we address three critical areas that have their own dedicated sets of commitments: Image-Based Sexual Abuse, Election Integrity, and Terrorist and Extremist Content.

### Policy Prohibitions

At the foundation of our Safeguards work is our [Usage Policy,](../../../company/legal/usage-policy.md) which sets standards for how our products and services can be used, including prohibitions on activities associated with terrorism and violent extremism, child exploitation content, and disruptive and deceptive activities related to elections. We have a suite of tools to detect harm and enforce our Usage Policy. These include:

Advanced classifiers, which are AI-powered scanners that examine, sort, and categorize data to detect potential violations of our Usage Policy in both user inputs and AI outputs.

Response steering technology that can steer model outputs if they might lead to harmful responses.

A range of enforcement actions we can take in real-time if a violation is detected, including placing restrictions on accounts or removing them altogether.

Related Commitments: Thorn·s Safety by Design for Generative AI; Munich Accord on Elections; Christchurch Call Commitments

## Image-Based Sexual Abuse

[Claude.ai](http://claude.ai/redirect/website.v1.52cf9e7f-1dca-4936-86b8-d24a8a6f2cd7) is 18+. Our Consumer Terms of Service require individuals to be at least 18 years old to use our services. Organizations building tools that serve minors (such as educational resources) that incorporate our API(s) must comply with the additional guidelines outlined in our [Help Center article.](../../../help/safeguards/organizations-serving-minors.md)

### Detection and Prevention Systems

Claude currently does not produce image or video outputs and is therefore incapable of generating image-based child sexual abuse material (CSAM) or non-consensual intimate images (NCII).

We take a multi-pronged approach to detecting and preventing abusive content. For example, we may employ the following techniques:

On our first-party services, we employ hash-matching technology to [detect and report known CSAM to](../../../help/safeguards/csam-detection-and-reporting.md) the National Center for Missing and Exploited Children (NCMEC) that users may upload. We are implementing a similar tool for detecting NCII and novel CSAM. Our third-party partners maintain their own screening and detection systems.

We run safety classifiers to identify harm. If user inputs violate our [Usage Policy](../../../company/legal/usage-policy.md), we may take action such as automatically modifying the request, issuing warnings, or in serious cases, conducting user suspensions or bans.

We undertake various data preparation and cleaning processes to ensure that training data is of sufficient quality and appropriateness. We are in the process of adopting interventions to avoid ingestion of CSAM, CSEM, and NCII from our training datasets.

### Model Testing

We integrate external testing for violations of our Usage Policy. We commission testing from outside subject matter experts to ensure that our evaluations are robust and take into account new trends in abuse. Results from red teaming are provided to our model finetuning and safeguards teams to assess for integration back into model training, model development, and deployment of safety and enforcement strategies. For example, we used feedback from child safety experts at Thorn around signals often seen in child grooming to update our classifiers, enhance our Usage Policy, finetune our models, and incorporate these signals into testing of future models.

### Monitoring and Reporting

We maintain multiple channels for identifying and reporting violative content. Our in-house Safeguards experts monitor public forums and analyze emerging abuse patterns. We have also established [reporting flows](../../../help/safeguards/report-block-remove-content-claude.md) that allow users to flag concerning content or model behavior.

In addition, we will continue to update the metrics on our [System Trust and Reporting page](https://www.anthropic.com/transparency/platform-security) on a regular basis and include information on child safety testing in our [model documentation.](https://www.anthropic.com/transparency/model-report)

For more information, read our [Progress on our Child Safety Commitments](../child-safety-progress-2025.md)

Related Commitments: Thorn·s Safety by Design for Generative AI; White House's commitments to combat Image-Based Sexual Abuse

## Election Integrity

### Evaluation and Testing

We take a multi-pronged approach to evaluating risks related to campaigning, lobbying, and election related misuse and abuse:

Our Policy Vulnerability Testing (PVT) program, conducted in collaboration with external subject matter experts, examines potential [election-specific risks](https://huggingface.co/datasets/Anthropic/election_questions) related to misinformation, bias, and adversarial abuse.

We also employ advanced monitoring techniques such as our Claude insights and observations [tooling](../../../research/2024/clio.md) to detect and respond to the misuse of our AI systems in elections.

### Mitigations and Industry Collaboration

We collaborate with stakeholders across sectors to share threat intelligence and develop election integrity best practices. Since our models are not trained frequently enough to provide real-time election information, we've implemented several measures to ensure users can access accurate, up-to-date information.

We implement an elections banner on Claude.ai when appropriate in select countries to redirect users to authoritative election resources if they ask for voting information. For example, in the U.S. we partnered with Democracy Works to direct users to authoritative election information during the relevant timeframe.

Claude.ai·s system prompt includes a clear reference to its knowledge cutoff date (the date up to which Claude·s training data extends).

While [computer use is](../../../news/2024/3-5-models-and-computer-use.md) not sufficiently advanced or capable of operating at a scale that would present heightened risks relative to existing capabilities, prior to the U.S. election we put in place measures to monitor when Claude is asked to engage in election-related activity, as well as systems for nudging Claude away from activities like generating and posting content on social media, registering web domains, or interacting with government websites.

To help others improve their own election integrity efforts and drive better safety outcomes across the industry, we released some of the [automated evaluations](https://huggingface.co/datasets/Anthropic/election_questions) and multiple [blog posts](../../../news/2024/us-elections-readiness.md) outlining our approach to election integrity.

Related Commitments: Munich Accord on Elections

## Terrorist and Violent Extremist Content

### Risk Assessment and Mitigation

We conduct pre-launch assessments and rigorous testing, informed by staff expertise and civil society, to mitigate extremist content risks. Our specialized evaluation sets are continuously updated with external insights to address evolving threats.

### Transparency and Collaboration

We engage with external experts on combating extremist content through safety briefings, usage standards consultation, and Policy Vulnerability Testing. We are partnering with the Global Project Against Hate & Extremism, the Polarization and Extremism Research Lab at American University, and the Middlebury Center on Terrorism, Extremism, and Counterterrorism to validate model performance on extremism and will continue to invest in similar partnerships. We have also joined the Global Internet Forum to Counter Terorrism (GIFCT) to help strengthen our ability to spot potential risks early.We will comply with requests for data in response to valid legal requests (e.g. a subpoena or a warrant).

Related Commitments: Christchurch Call Commitments

## List of Voluntary Commitments

Below, you'll find a summary of our voluntary commitments. While we've highlighted the core aims of each commitment, we encourage you to review the complete commitment documents (linked) to fully understand their scope and context.

01 G7 Hiroshima Process International Code of Conduct

02 AI Seoul Summit's Frontier AI Safety Commitments

03 Seoul AI Business Pledge

04 White House's Voluntary Commitments for Safe, Secure, and Trustworthy AI

05 Munich AI Elections Accord

06 Thorn·s Safety by Design for Generative AI: Preventing Child Sexual Abuse

07 White House·s Image-Based Sexual Abuse Commitments

08 Christchurch Call Commitments
