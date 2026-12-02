+++
title = "The Changing World of Software Development"
date = 2025-12-02
description = "The never-ending need for automation. Role of AI, cloud-native and other technologies. Based on my Edhouse Partner Day 2025 keynote."

[extra]
subtitle = "AI, Cloud-Native, and Other Trends"
+++

Not long ago, I was invited to a panel of software architects at Slovácké IT Pivo, a local meetup in Uherské Hradiště. The discussion host asked how we keep up with trends like AI, cloud, and everything in between. My honest answer? We don't 😢. No one can keep up with all of it, but I managed to catch a thing or two that I now want to share with you.

A month later, I gave a talk at Edhouse Partner Day 2025 about those same trends. This article is my attempt to write down the argument I made there. Not as a prediction, but as a snapshot of what I see in the projects and conversations around me. I've spent most of my career as a software engineer and tech lead; these days I spend more time looking at how technology decisions connect to business outcomes. That vantage point has made me suspicious of both hype and nostalgia.

The short version is this: the demand for software grows faster than our capacity to deliver it. Every fulfilled requirement creates three more. Our organizations cannot grow exponentially, and our human resources certainly cannot. The only way out is to automate everything that does not create unique value and to use AI to manage the complexity that remains.

## The engine of change

The engine of change in the world of software development is not a new technology. It is a fulfilled requirement.

Think about what happens when you deliver something a user asked for. Yes, they will be happy, but usually will also immediately ask for three things they want: more functionality, higher performance, UX improvements. And they want all of it ASAP. The better the software, the more people use it, and the more they expect.

![A fulfilled requirement creates demand for more functionality, higher performance, and easier operation, all wanted ASAP](img/engine-of-change.png)

Simply put: the challenges multiply faster than our resources. We can hire more people, but not at the same rate. We can work longer hours, but not forever. We have to focus on building tools and automating away the tasks that do not create unique value. It is not a new idea. It forms the core philosophy of industry. But in software development, we have been surprisingly slow to apply it to ourselves.


## Automating our own work

We are already used to automating the customer's domain. Let's take an app for scientific measurements for example. Naturally you try to automate the domain tasks. An automated procedure measures quality, another calibrates the sensor, another processes the data. That is what the software is for. It is less common, however, to apply the same thinking to our own work. Deployment, infrastructure, orchestration, testing, monitoring—these are the activities that consume a large part of a development team's time and product owners hate them. They do not create unique value. They are the cost of delivering the value. So the question is...

**What developers spend time on, but it does not create unique business value?**

- **Deployment** — taking the new build and putting it on a test machine.
- **Infrastructure** — writing to IT to ask for a virtual machine with 8 GB of RAM.
- **Orchestration** — the new service won't start, so we have to tune the script.
- **Testing** — three features changed, so we have to click through them again.
- **Monitoring** — writing a value to a log, then reading it and drawing a chart.

The good news is that tools are available to help automate these 'chores':

| Area | Tools |
| --- | --- |
| Deployment | Flux, Argo |
| Infrastructure | Ansible, Terraform |
| Orchestration | Kubernetes, Nomad |
| Testing | Playwright, Selenium |
| Monitoring | Grafana, Jaeger, OpenTelemetry |

The tools are mature, and they are used in production by teams of all sizes. Many of these tools live under the Cloud Native Computing Foundation umbrella. Now, this is where my customers usually respond: _We cannot go into the cloud! We do not want to depend on Microsoft or others!_ This brings me to the next question: what does "cloud-native" actually mean?

## What does cloud-native mean?

It is a fair question. Cloud-native is a way of building software around containers, observability, and automation. It is not tied to a particular cloud provider.

Cloud-native software can run in Azure, AWS, or Google Cloud. It can also run in your own data center, on a factory floor, or on a small server under someone's desk. The benefits: scalability, high automation and containerization do not require a hyperscaler. They are already provided by the underlying cloud-native technologies and practices.

It is not just the effectiveness of software development processes that is pushing in this direction.
Users, meanwhile, have their own expectations. They want their data centralized. They want remote access. They want the same experience on their laptop, their phone, and their tablet. The best way to explain it is the question I keep hearing from them: "If this works with my photos on my phone, why doesn't it work with the system I use at work?"

To provide this experience to the users and to access the benefits of the cloud-native ecosystem it is however often
necessary to think differently about the architecture of applications. Another important aspect is now coming to light: Cloud-native technologies and the architectural changes that come with them make systems more exposed. The more services you run, the more endpoints you have, the more identities you manage, the more security matters.

What are the specific transitions I see in software architecture related to the above trends?

## Two enablers and one consequence

I see two transitions that enable the rest, and one that follows from them.

![Three architecture transitions: installation to containerization, monolith to client-server, and implementation to integration](img/architecture-transitions.png)

The first two are enablers: _installation to containerization_ and _monolith to client-server_. The third is enabled by the first two: _implementation to integration_. Let's take them one by one.

### From installation to containerization

Think about what happens when you install software the old way. The installer puts files next to other files in the file system. It writes configuration values among other values. There is no isolation, so conflicts are almost inevitable. Processes share memory and ports with almost no restrictions. And the installer is almost always proprietary. It is yours to maintain, and do not forget about the uninstaller too. If your software depends on other components, good luck.

Containerization addresses all of this. A container image bundles the files, configuration, and interfaces into a single package. The runtime starts it, and the resources it can use are limited by the administrator. The image is built once, so problems surface at build time rather than at the customer's site. There is no uninstaller to maintain: you stop the container, and the resources are freed. Orchestrators like Kubernetes and Docker Compose handle dependencies.

![](img/installation-containerization.png)

I wrote about this transition in more detail in [The Landscape of Deployment](@/blog/landscape-of-deployment/index.md), so I won't repeat the whole story here. The short version is that containerization turns deployment from a risky, repetitive manual process into a repeatable, automated one.

### From monolith to client-server

Monolithic applications bundle the user interface, the logic, and the input/output into a single unit. That works for a while, but it has a cost. Unless heavy maintenance work is done almost non-stop, the application becomes tightly coupled to its platform. I saw this all too often in WPF for Windows - the UI is hard to separate from the rest. Supporting multiple platforms or remote access becomes a major problem, because the data model and the presentation logic are mixed together.

Client-server architecture separates those concerns. The server owns the data model, the logic, and the input/output. The client becomes a thin layer: a user interface and an API client. That thin client can take different forms for different platforms (desktop, web, mobile) without duplicating the business logic. And the backend can scale by adding server instances and routing requests across them.

![Client-server architecture: a thin client with a UI and API client talks to a server container that holds the API, logic, and input/output](img/monolith-client-server.png)

### From implementation to integration

Historically, every team built its own authentication, its own key-value store, its own everything. There were no standardized components, so the application and the platform were tightly coupled. The result was a lot of code that had nothing to do with the product's unique value.

Today, the community provides ready-made services: Keycloak for identity, Redis for key-value storage, and many others. You deploy them in containers on a suitable platform, and you focus on the business logic.

![Integration architecture: community services such as Keycloak and Redis, a Logic.cs file, and a platform](img/integration-architecture.png)

Anyway, I am sure you are starting to feel overwhelmed by the number of technologies and concepts. _Deployment, infrastructure, orchestration, containers, key-value stores, testing, APIs, PubSub_ - the list of things a modern team is expected to know keeps growing. If your head hurts, you're not alone. This is exactly where Gen AI enters the picture.

## The role of Gen AI

The complexity is real. A modern software system is a stack of technologies, each with its own vocabulary. Keeping all of it in your head is a full-time job. And that is before you get to the actual problem you are trying to solve.

This is where Gen AI enters the picture. It will likely not replace engineers, but help them manage complexity. It is a technology that changes the economics of translation. Language models can work with both natural language and programming languages, which means they can help at the level where the complexity actually lives: the translation between what we want and what the machine does.

Tools like Copilot and the protocols around them—MCP (Model Context Protocol), for example—are being built to do exactly that. Anthropic, OpenAI, and others are working to make language models not just models of natural language, but models that can operate in programming languages too. The result is a new kind of assistant: one that can read your code, suggest changes, and automate parts of the work that used to be manual.

### How it was

Programming has always been about translation. I had a specification in my head, and I translated it into code. The compiler translated the code into instructions for the platform. The platform implemented those instructions as operations on bits. I stood on the shoulders of giants: much smarter people than me built the compiler and the platform, so I could focus on the specification.

![How it was vs. how it might be: the programmer translates specification into code, the compiler translates code into instructions, and the platform executes bit operations. In the future, Gen AI may handle the specification-to-code step, leaving the programmer to focus on the specification.](img/abstraction-ladder-before.png)

### How it might be

Now imagine that the translation from specification to code is handled by Gen AI. The compiler and the platform stay where they are. The programmer moves up a level: instead of writing code, they write the specification. And where does the specification come from? From the two things that matter most: understanding the laws of nature and understanding the needs of the people who will use the software.

![How it was vs. how it might be: the programmer translates specification into code, the compiler translates code into instructions, and the platform executes bit operations. In the future, Gen AI may handle the specification-to-code step, leaving the programmer to focus on the specification.](img/abstraction-ladder-after.png)

### What it changes

Gen AI changes how software engineers work. I see at least four effects:

- **We learn faster.** A new framework, a new language, a new codebase—Gen AI can explain it, summarize it, and show examples. The learning curve gets shorter.
- **We prototype faster.** Copilot, agentic mode, and vibe-coding make it possible to go from an idea to a working prototype in hours instead of days. I wrote about the difference between guided and unguided use of these tools in [Agentic Development vs. Vibe-coding](https://www.edhouse.eu/en/blog/detail/agentic-development-vs-vibe-coding/).
- **We automate more.** MCP and agents let us connect models to tools, data, and workflows. The same principle applies: automate what does not create unique value.
- **We become more flexible.** When the tools can handle more of the translation, people can move between roles more easily. A backend developer can contribute to the frontend; a tester can write automation; a product person can build a prototype.

None of this means that the work disappears. The translation becomes cheaper, so the specification becomes more important. And the specification is still a human responsibility because it requires context, judgment, and an understanding of what the software is for.

## The human role

The tools are powerful, but they are still tools. The question is not whether AI will replace us. The question is what we are for. And the answer, I think, is not that different from what it has always been: we are here to understand the problem, decide what matters, and take responsibility for the result.

### Seniors and juniors

A topic that comes up quite often is how the technology affects different levels of seniority.

| Seniors | Juniors |
|---|---|
| ➕ They think beyond a specific technology | ➕ They are not afraid to experiment |
| ➕ They can describe intent in a way AI can process | ➖ They sometimes trust AI blindly |
| ➖ Ego and competition with AI | ❗ They are our future |

Seniors bring something that is hard to automate: they think beyond a specific technology. They have seen enough systems to know which decisions will hold up and which ones will create debt. They can describe intent in a way that AI can process. Their weakness is ego. It is easy to turn the arrival of AI into a competition, one that you will 100% lose.

Juniors bring something equally important: they are not afraid to experiment. They try things, break things, and learn quickly. They sometimes trust AI blindly, which is a real risk. But they are also our future. The point is not to protect them from the tools; it is to teach them when to use them and when to question them.

### We are not an endangered species

AI has enormous brute force for solving problems that have already been solved. It can generate code, summarize documentation, and produce a working prototype faster than any of us. Trying to compete with it on that ground is foolish. It is like competing with a calculator on arithmetic.

But brute force is not the same as judgment. AI needs leadership and control. It needs someone to define the problem, set the constraints, and decide what "good enough" looks like. It needs context that comes from understanding the business, the users, and the consequences of a decision. And at the cutting edge, the current models are often of limited help. Think of a new framework version or a new firmware for newly developed hardware: situations where real creativity is required.

So the lesson is not to compete with AI. The lesson is to use it where it is strong, and to keep our judgment where it is needed. Automate what repeats. Focus on what is unique.

That is the work that remains: the specification, the context, the judgment, and the responsibility. The tools will keep changing. What stays is the work of deciding what to build and why.

## The work that remains

If I had to compress the argument into a few lines, it would be this:

- The challenges multiply faster than our resources.
- The only scalable response is to automate what does not create unique value. Not just in the customer's domain, but in our own work.
- Cloud-native is a way of building software that is quite automation-friendly.
- Reaping the benefits requires architectural changes: containerization, client-server, and integration instead of pure implementation.
- Gen AI is how we manage the associated complexity.

But there is one more point I want to make, and it is the one that matters most to me. Architecture is closely tied to the business model. Some architectural decisions cannot be made without the support of the business and its stakeholders. A technical plan that the business does not understand is a plan that will not happen.

That is why I keep coming back to the same question: what is the work that remains? It is not the work of writing more code. It is the work of deciding what to build, why it matters, and who will take responsibility for it. The tools will keep changing. That work will not.

If you are walking the same paths, I would be happy to compare notes. I always am.
