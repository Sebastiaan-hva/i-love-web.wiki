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
Ghost text within devtools

