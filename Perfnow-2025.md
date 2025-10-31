## Tammy Everts (Speedcurve) - How fast is fast enough?

it depends.

Fast is magical (catherinejue.com/fast)
Fast eliminates cognitive function. getting content before your brain even processes it is magical.

No one praises tools explicitly for their speed.

Fast is pragmatic. make your site fast enough to improve business metrics.
If there's no return of investment. there's no point in making pages faster.

Pragmagical?
space between them would ideally be as smal as possible.

Who are you trying to please?

AB testing of page speed where part of users are throttled. Conversion suffered for the slower cohort.
slow site = fewer conversions.
slow site = lower return rate.
LCP highest conversion rate at 1.1 sec for example
performance plateau starts at 2.8 sec for example
there's no size fits all correlation. it depends on the site.
if your metrics stay on the performance platau, the metrics won't change.

Google core web vitals
Not one size fits al metrics but they are important.
Helps with succes with Search.
It's a starting point not a finish line.
Google thresholds are not your business thresholds.

On average Customers with a good INP had a higher conversion rate than customers with a poor INP.
200ms is "good" INP for google.
Peak conversion rate varies between sites have different peaks on differnet INP.
Find your own target. 200ms might not be good enough.
Metrics do not equal feelings. 

People spending a long time on your site can also be a bad thing. 
Usability testing is important.
Engagement tasks vs Produtivity tasks.

One slow step can make the whole journey feel slow.

Creating a Flow - a state in whihc people are so involved in an activity that nothing else seems to matter;
The experience is so enjoyable that people wil do it no matter the cost.
It's very hard to achieve this.

Pragmatic - unique to your site.

Magic - 100ms.

Know who you're trying to please.
Know why users are on your site.
Identify the right metrics and thresholds.
Meet your targets and mtigate regressions.
Never stop monitoring.
Alwasys err on the side of creating an experience that is't just good enough but create one that is delightful


## Harry Roberts - How to think like a performance engineer.
https://csswizardry.com/Obs.js/demo/

Rich Harris -

tools of the trade 
- crux (hrome user experience report)
before crux no one knew how fast their site was.
It beacons of user experience data to a central public repository.
CrUX Tools (API's) 
treo - is a graphical way of looking at CrUX data.
can easily compare with competitors.
dev tools - csswizardry.gumbroad.com
webpagetest.org - gold standard in performance testing. hyper forensic. (snapshot of devtools)

The metrics that matter.
Agree on what you're benchmarking.
Which number on which dashboard on which tool is important. dial in the variabels.

core web vitals are the most elegent metric we have to measure performance.

LCP - INP - CLS
start here.

enabler metris - stepping stones.
time to first byte.
a good TTFB doesn't mean you have a good website. a bad ones does mean you have a bad one.
It's a compounding effect.
Customer won't even know what the TTFB is.
A lot of factors impact TTFB.

domcontentloaded. considered a legacy metric.
fires after deferred js has finished running.
there is no good domconentloaded time.
if the domcontentloaded is longer than the LCP. there is a time where your JS is loaded but doesn't work yet.
the 75th percentile is a common metric. different users are hard to summarize with one number. 
Reliability Engineers look at 95-98th percentile.
Optimize for the 95th percent.

reliable, reliastic & repeatable tests.

test conditions - urls, device type, connection speed, locaiton.
you should know which urls to test. (dark pattern. make a unsubscribe page slower.)
Search console. will tell you broadly what your to do list is.
Device test. survivorship bias. you will have no users on mobile if your site doesn't work on it.
Lighthouse data can give wrong data.
most tools run too slowly. Lighthouse is not representing most users.
go back to that 75th-100th percentile.
in webpagetests. test different connection speeds.
Connection speed that fits your users.
allign lab data with real data.
geographic locale if you work globally.
test depending on the speed of the country.

cold-start scenarios
over focus on worst case scenario. why disable cache when testing.
don't over focus on cold-start. 
cold starts tend to show your most obvious issue's.

application panel to give tools context. (local storage, session storage & cookies)
Cookie banners in tools is not a realistic way of testing a page. customers are not seeing that on every page.
Run a test where users accept or decline cookies and do a test where the user already has done tha.
Why test an empty shopping cart. 
Realistic test is probably faster.
And even these tests aren't the same as users clicking around.
a redirect could delay the TTFB.
pasting URL's into webpagetest is not a good test.

soft navigations and spa
you can't use the navigate command with single page applications
you have to script actual interactions.
soft nav should be faster than hard nav for you to use a SPA.

You can't just do one test

## Marcy Sutton Todd - A11Y & Performance
Khan academy Senior Frontend Engineer (https://marcysutton.com/)

### What
broad spectrum of disabillities
how quickly a website can be interactable and responds to user actions.
Create digital space without barrieres to access.
Worked on: https://www.deque.com/axe/axe-core/


### Real world examples
Skeleton loaders (states)
i.e. homedepot
Chrome A11Y inspector.
A11Y tree.
Screenreader announcement tested for loading. But the site loads too quickly most of the time.
Aria-busy state. fails silently

Device access in any location.
Key WCAG mobile web success criteria.
Test & Reflow. make sure your layout stays intact on bigger screen scales. you could design for zoomed in reflowed interfaces.

Keystroke-level performance
What if we measured performacne by the number of keyboard commands it took to complete a task on a website?
Can keyboard users skip past repeated content? The world may never know.
Are users focred through inactive widgets? i.e. dialog
Can keyboard users operate interactive contrals at all?
How discoverable are the keyboard shortcuts?
Can screen reader users perform the same functions?

netherlandsrails.com not tab-able
use a Bypass block to skip the header. If a menu is closed tabbing across it shouldn't open it. The user should manually open it.

Codepen has a keyboard trap you can't exit.
Make links desernable. add information to them.

### What can you quantify?
lighthouse metrics. https://www.matuzo.at/blog/building-the-most-inaccessible-site-possible-with-a-perfect-lighthouse-score/
Cypress acessibility tool (paid)
Chrome/Firefox extensions.
Number of seconds until a screen reader can read page content aloud.
minimise expensive operations.
use the browser deafult HTML elemetn and CSS.
Incluse default ARIA and tabindex values in HTML rednered from the sever.
Prioritize accessible actions in the critical rendering path.
Accept the privacy concerns for tracking screen readers.
Benefit from Event Coalescing for A11Y
Try the navigation Timing API for measuring the DOM.

Count number of heading or landmark violations.

Is reduced-motion supported on your website. (opennews.org/articles/motion-sick)

Number of minutes spent conducting inclusive user testing and processing takeaways.

### Why
Disabled people need access.
to prevent acess debt.
do you treat mobile the same way?
It should start in the research and design process.
It's EU law. (EAA)

### Send off
Have an impact and solve interesting engineering challenges:
designing accessible affordances
choosing the best html semantics
keyboard mechanics
a11y-supported aria scripting (https://www.a11yo.com/)
creating safe alternatives to motion
automated testing
and so much more


## Michael Hladky Big Data, Zero JS: Cross-Browser Virtual scrolling (Contain & Content-visibility)
CEO / GDE for Angular, MVP, Nx Champion (push-based.io)
Using CSS to improve performance.

contain:layout, paint, content, strict;

content-visibilitity: auto;

Drastic performance impact with latest CSS features.

Browser render waterfall.

Scripting introduces changes to DOM or styles.

Recalculate Styles apply CSS to the related DOM.

Layouting calculates the nodes dimensions.
Hit test on UI interaction map to DOM nodes.

Paint fills pixels on layers.
Composite computes overlaps of the layers.

render performance concepts.
border-box reduces nodes to layout
visible boundary limits paint area
screen viewport skips recalc styles for offscreen nodes.

CSS triggers
Imame-geek.com/css-triggers

Full page triggers
Zoom-out test. test if there is a alot of layout changes.
Built a test-setup to test individual things.

Browsers has to adjust some boxes multiple times.

performance impact of contain:layout;

shield from outer layout. absolute nodes.
contains inner layouting. contained nodes.
how to only measure layout and not paint?
Reduce the box size to 0.

lab measurement.

performance impact of contain: paint;
cuts paint area at border-box. 

contain:content & containt:strict (biggest performance impact)

(image table)

render performance concepts
content-visibility is native check that can prevent loading from elements that are not on the screen.


content-visibility:auto; promises to fix a lot of performance issue's.
You have to deal with fixed sizes.

Content-visibilty works better on and off screen

How to optimize a website?
quick sources - every img & svg should have contain:content; content-visibility:auto;
every tile has a border:
content-visibility:auto;

## Ines Akram - fast, green, responsible
W3G co-chair

Demo:
Constraint = Creativity 

Website carbon checker tool

https://www.w3.org/TR/web-sustainability-guidelines/



## Umar Hansa - modern performance workflows
Diagnostics.
Socialdemo
Lesser known dev tools.
LCP request discovery insights.
Network dependency tree.
Timespan in lighthouse. User journey testing. INP. INP breakdown.
Challenges: repeatability, observability, continuity 
Recorder panel.
Performance panel recording.
Puppeteer code GitHub actions.
Site wide throttling.
Individual request throttling (Canary). Throttle request url.
font-display: swap;
Some websites only display the problems while testing this way 
Request conditions change priorities (relative).
Enable with a flag.

Use of AI assistance. Debug with AI.

Code suggestions in dev tools (AI).
Ghost text within devtools.

Chrome dev tools MCP server/ playwright.
mcp.json in vscode.
Claude can do the same.
Faster testing with AI.

Automation with GitHub actions.


## Ethan Gardner - the people side of web performance

Soft skill gaps in engineers -
How you say things matter.
Don't say no. Say not right now.
Think like a marketer.
Marketing opens new doors. Performance keeps them open.
Search for common ground. Be relatable.
"If we can't measure it, how can we improve it?"

Get to know you questions
Has there ever been friction working with engineering in the past?
What gets them excited?
What are their interests and needs?


Product completion 
Make a report 
What are the competitors?
Web performance article leaderboard

Imnediate outcomes
Marketing became a teammate
Secured a budget
Executive buy in

Current work vs challenges 
What are their challenges?
What are they working on?

Go shopping for ideas

When to dig deeper?
Effectively loading ads without impacting performance.
Slow ads are not unique. Ads cab cause hundreds of requests.

Present a hypothesis.
furthermore.co.uk/insights/hdd-canvas
One ad partner can impact the others. Remove certain partners causing issues.
Increase user engagement. No change in ad revenue.

Acknowledge and differentiation 

What users are saying about slow sites.
"Unusable 🗑️" call for termination of employees or want the company to go out of business.

Making numbers count (book).
Quantative data into real examples.

Be the interpreter.

Explain the psychological effects of INP

Use the same tactics that doctors/nurses use to explain graphs/data.

Provide guidance. Document what makes a good third party vs a bad one.



Self asses.

How to create a team working agreement (article)
How we work repo's. (JS repo example)

Framing a disagreement as a question. Team inclusive language.
Reflection.
Communication most demanded soft skill.

Prepare for common scenarios.
What i do when i'm approached with a lighthouse test (article)
Get to the point (book).
Smart talk (book). How to say no. Working sith difficult people.

Go make some allies.
Deliver on soft skills.
Find common ground.
Prioritize high impact improvements.


## Tim Kadlec (MC from day 1) - Stubborn Empathy
Cloudflare

talks about his 5 kids.
Nate Koechley: Professional frontend engineering video.0
The monoculture & the machine - everything is focused on a single browser.
The localhost delusion is an extension of the same problem. 
Safari does no progressive loading. blocks the entire page if css isn't loaded.
Cross-browser testing is an act of user advocacy.
Firefox shipped LCP last year and INP this year. and INP is coming to safari 229 preview built.

P75 INP (desktop only)
firefox slower than chrome.
P75 LCP 
chrome slower than firefox.
telescope agent open source tool performance data from all browser.
AI slop increases review time, bugs and unnecassary code.
The machine operates on abstraction without acountability.
We are the user's line of defense.
Agentic web. (AI agent + web)
Crawl-to-refer ratio.
The death of the browser. (video)
Uncompromising quality and the pursuit of delight.


## Andy Davies - Making sense of long animation frames.

we're shipping more and more javascript. the web only gets bigger.

Download size doesn't translate to impact.

Runtime costs are a hidden danger.

long tasks = main thread task > 50ms
We can measure long tasks with RUM.
But we do get no detail on their cause.

Lo-AF - times the time it takes for a frame to displayed to the user. 60fps ideal.

Scripts execute during render phase too not just before rendering.
Scripts can force style & layout.
browsers sometimes perform style and layout mid-frame.
Need a refresher on the Event Loop (In the loop, jake archibald)

Paint Timing Mixin
adds paintTime & presentationTime - Chrome canary only.
LoAF's can occuracross the page lifecycle.
Normally at least once before FCP.
Often a LoAF intersecting DCL.
deferred scripts execute as one long task right before DOM-content loaded.

How do LoAFs affect visitor behaviour?
People with faster experiences have longer sessions.

Pages can generate many LoAF entries..

Worst example is 21.000 long frames. in 65 min. 

Query entries via PerformanceOBserver. (chrome/edge)
Entries are only created for visible tabs.
Did the frame handle an interaction?
Measures a wider range of interacctions than INP, but also has less detail.
Also works for wheel events. (zoom, scroll)
Longest LoAF = Maximum potential input delay.
Estimate responsivenss to user input.
Total Blocking Duration (selfmade metric)
What about LoAFs before FCP?
Updated total block duration calculatoin.
default thresholds need reviewing too.
FPS = 1000ms/ LoAF

useful data:
how many frames were delayed and for how long?
where did the frames spend their time?
what was the longest time a visitor might wait for a response?
how long was the main thread unable to respond to user input?
what was the approximate framerate?

It can help understand runtime cost.

Entry for each script executions > 500ms

can find out What script executed?

Why dit it execute?

Issue's mostly called by first party scripts (Next.js)
May generate many entries per page.

helps answer issue's. which scripts are causing what issues.
LoAF can debug slow interactions.

Use timestamps to mpa scripts to phase.

Assign scripts that are left to INP phases.

Challenges:
source not always visible.
wrapper can mess with things.
attribution issues

Name sources using # sourceURL (also for external scripts)

No Script entries for extensions. (privacy)
RUM over CrUX. lcp for firefox and safari.

## Michal Mocnoy - Measuring interactions and navigations
google chrome speedmetrics. web performance timeline API. open web standard, maintian open web vitasl.

2 pillars of core web vitals.

able to measure contentufl paint. (with feature flags) not only the largest.
measurable in performance timeline.

Have single-page apps ruined the web? (jamstack TV)

Transitional apps. switches from MPA to SPA with view transitions.
MPA & SPA frameorks can change the routing and switch to the other.

More SSR, less CSR; more efficient CSR
partial progressive selective hydratoin

Declarative partial updates proposal (new)

Transitional web. 20-50% SPA's now.

measure navigations.
interaction-contentful-paint.

Container timing API

https://developer.chrome.com/docs/web-platform/soft-navigations-experiment?hl=nl

go measure.


## Nadia Makarevich - React rendering techniques. comparing initial load performance;
Worked on Jira, react libraries.
www.developerway.com (~40 articles)
react server components (RSC)

SPA ap, routes and data fetching.
Basic SSR
SSR + data feching
Server components
CSR -> SSR: cost & benefit
Next.js app router
SPA transitions are unbeatable in terms of speed.
SPA's come at the cost of initial load. 
LCP, SEO and social media performance will suffer.

SSR Server 
no interactivity gap:2.5s
  
SSR with data fetching removes client side wait.

"use client"
can't be async
can't fetch data in the body


## Barry Pollard - Speculations about web performance
Chrome DevRel, W3C web performance WG, http archive/web alamanac. @tunetheweb.

loading=lazy
works on iframe

fetchpriority=high // cheatcode for LCP
works on link attributes. should be used on preload element not just on the img.

JS await scheduler.yield()

helps interacting to next paint.

await globalThis.scheduler?.yield?.()

"simple to use, progressive enhancement, built in APIs are the best!" - barry pollard

The extensible web manifesto. how to implement web platform features.

web developers iterate before they get standardized.
Virtuous cycle.

web-vitals.js library.

people don't update their libraries.

<lnk rel=prefetch ... >

Speculation rules API

pretender pages developer chrome article

Speculation rules allow you to write a rule in json for prefetching.

Eagerness settings.

immediate, eager, moderate, conservative.

etsy experiment. 0 TTFB for 35P. 800ms save of LCP.

You can even fully prerender a page for an instant page load with pre-render instead of preload.

www.scalemates.com
aggrives pre-render using speculation rules.
it's meant for document loads not for SPA's. 

Speculation risks:
Server load
CDN costs
Client cost
Logout links
add to cart/buy links
stale ccontent


 Pretender until script.

Origin trial in january 2026.

Mobile viewport heuristics - moderate
 
Hover equivalent for mobile. Has shipped for chrome.
~500ms

Mobile viewport heuristics - eager
~100ms

WebKit feature flag safari. Mozilla working on it.
Shopify is using it.


Instead of making it faster start loading it earlier.


https://docs.google.com/presentation/d/1YZR_Oay1nzE9ujHndF-1yNkjNx2bRXy3MRNY7P5ngZA/edit?usp=drivesdk



## Vinicius Dallacqua - Teaching agents about performance insights.

How to get data from a trace file.
AI yap

## Rich Harris - fine-grained everything 
Svelte

Frameworks without the framework article

Reacts issue with overwriting the DOM. (States)

React compiler v1.0

What we got wrong?
Overestimated what we could do with w compiler.

Creator of solid ryan. 
The way of creating optimal performance is fine grained reactivity.
Svelte5

Astro

Rendering is a solved problem
Data is not a solved problem
SSR is about performance abd resilience.

RSC in nextjs
'use server'

Demo showing performance gain from RSC refresh versus CSR.

Demo of fetch logic only checking the needed requests.

To do app ^2

Underscore in Svelte prevents user from retrieving data back.
Constraints.
Query parameters.

Component updates that rely on the same data should be reloaded simultaneously.

Strict typing is important.

Async svelte + remote functions.

Challenges:
Forking. svelte.dev/playground.

MPA flaws. SPA can have 1 frame transitions with caching and preloading.


