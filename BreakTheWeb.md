# Breaking the web
How to break Javascript && Broadband internet

Table of Content
* [Javascript](https://github.com/dewarian/browser-technologies-2021/wiki/Break-The-Web#javascript)
* [Broadband](https://github.com/dewarian/browser-technologies-2021/wiki/Break-The-Web#broadband)

### Purpose of this assignment
The goal of this assignment is to figure out that the assumptions that you have, aren't necessarily right, and to look from the perspective of the user.

## Javascript

- [ ] What if it comes late?
- [ ] Web API's (intersectionObserver), what browser does not support X API 

### Problems where JavaScript can be the cause
#### Why do people turn off JavaScript?
"To browse a better, cleaner web without nuisances", "To get rid of the obnoxious, both visible and below the surface online ad behaviour". Those two quotes are from an article written by Klint Finley from Wired, he experienced the web for a week without javascript as an experiment on how this would be. Of course, he stated that there are some problems like Netflix or YouTube not running or forget using Google Docs without the internet. Thus somewhat usable but not completely, but in some cases better than normal. He enjoyed a web that allowed his laptop to last longer, browse faster and experience the web without distractions.

In the article, he mentions Crowd Supply, which is a company that stands behind the idea of Free JavaScript which is about using the web without the majority of proprietary JavaScript and now they sell laptops with it, their website on which you can purchase without any javascript.

Another resource says it is because of the incorrect but obnoxiously persistent myth that it is a good security practice. and continues about what JS can or can't do, how it gets executed, and what another alternative is to mitigate risks.

### How to test a website by breaking JavaScript
**Prerequisite**
* Disable Adblocker
* Delete all cookies and site data (`Settings > Privacy & Security > Cookies > All cookies and site data > Remove from SITE`)


### nu.nl
<img src="https://user-images.githubusercontent.com/13199349/110806847-be009280-8282-11eb-8fab-78e1978aa2e0.png" width="600">

With Javascript enabled and requesting a fresh copy of it, you get greeted with a modal, translate pop-up and the entire site is loaded in under 9 seconds according to the network tab. Of the 150 requests, 63 are from javascript. 1.7MB out of 2.3MB and 5.5MB of the 7.7MB on resources.

It creates four cookies which also get stored in the local- and session storage.

<img src="https://user-images.githubusercontent.com/13199349/110807988-e0df7680-8283-11eb-8877-6035f61ba696.png" width="600">

After testing some features on the website, the search opens on hover until the user clicks, but after typing, it doesn't give suggestions. Dark mode turns on and off on the snap. Widgets update every couple of seconds. After refreshing the website it shows advertisements all around the website.

<img src="https://user-images.githubusercontent.com/13199349/110928276-feb1e780-8326-11eb-8bf1-8682079fb73a.png" width="600">

#### What if we turn off javascript?
After turning off javascript the site loaded in 1.66 seconds, only made 44 requests of 3 are javascript, no data transferred nor resources. The network tab sends 3 errors, jquery, an obscure js file, and a CDN with an API key.

All smaller images didn't load and there are some differences in the header. the dropdown won't open nor the account is visible. As expected, no advertisement, modals, cookie request but also no search bar. After navigating the website, many small thumbnails or comments will not show because of the disabled JavaScript. Dark mode will not work anymore even if it is stored in session storage.

When checking the cookies, local- and session storage the amount of data stored in those is also significantly less or none.


---
### How to fix
A possible solution that I could think of is using HTML elements for the elements that aren't usable. E.g. the dropdown menu in the header. Besides this, there is also the aspect of thinking from the content upwards, [nu.nl](nu.nl) is on the right path in the mindset of using JavaScript as an enhancement.


# Broadband

### Problems where broadband can be an issue
No internet connection is the same, not everyone has the same device, thus how a website loads on the user's device is never the same, it might be similar but never the same.
This boils down to how fast is the website on slower than the developer's network? Does the website load in a 'pleasurable' time?

According to a recently updated article on [nomadcapitalist](https://nomadcapitalist.com/2013/12/01/top-5-countries-fastest-internet-speeds-world/) Singapore, Hong Kong(SAR), Thailand, Monaco, and fifth place Switzerland have the best internet in the world currently, coming at an average of 215,19MB/S. While according to the writer, Turkmenistan, Nicaragua, and some Caribbean countries are at a speed around 17MB/S... This is decent, but they didn't advance like the rest of the world, and getting a stable connection is a treasure hunt.


#### When is it a problem?
What does this mean? economics and digitalization are key factors for speedy internet, Asia has the advantage because they started incredibly early with the mobile movement and have the backing of big corporations such as Samsung and Sony.

So now we know we have a general idea of why the internet is not equal, what happens when for the user that wants to visit? We have to put the focus on the first paint and first usable, but also the time it takes, **if a task takes too long a user will simply not complete it.**

#### How to test 'slow' internet
The dev tools in every major desktop browser have a tool called the 'network' tab, where you can blow out the first paint, the resources it loads, how long it takes to load an item but also how big the items are.

<img src="https://user-images.githubusercontent.com/13199349/110935492-c1058c80-832f-11eb-9240-b9d3f921a771.png" width="600">

To summarize the result, on a fast network it takes 3.87 seconds to load the entire webpage, it downloaded 4.3MB of resources where the document itself took 1.54 seconds to load, see the screenshot of the waterfall;

![image](https://user-images.githubusercontent.com/13199349/110935965-70426380-8330-11eb-8325-d90c6c7406d0.png)

But what if we don't have pitch-perfect snappy internet? Let's check the same webpage on a slow 3G network.
To fully load all artifacts, images, text, videos, and embeds it took a whopping **1.6 minutes** to view the entire webpage. The DOMContent loaded in 21.90 seconds to just show text.

<img src="https://user-images.githubusercontent.com/13199349/110936361-10988800-8331-11eb-8611-dc873fa73f10.png" width="600">

The first draw of the website:

![image](https://user-images.githubusercontent.com/13199349/110936651-84d32b80-8331-11eb-9083-6d3e317c35f0.png)

The draw of the website after 18.16 seconds:

![image](https://user-images.githubusercontent.com/13199349/110936749-a92f0800-8331-11eb-9fbf-c1a6d2d9ff26.png)

What has changed? The text got some space, the share functionality got added, and the title changed.

To understand the severity, try your website at [whatdoesmysitecost](https://www.whatdoesmysitecost.com) and see how much it cost to load your webpage. The nomad capitalist webpage that I mentioned earlier costs 2.17MB on someone's postpaid data plan. In Canada that can cost 27 cents.

<img src="https://user-images.githubusercontent.com/13199349/110934537-6881bf80-832e-11eb-94e7-30bd316e3af4.png" width="600">

Whatdoesmysitecost also runs a performance test over the website you put into it, the results from that are as follows.

<img src="https://user-images.githubusercontent.com/13199349/110934775-c57d7580-832e-11eb-9bba-a2ad7032c6eb.png" width="600">



#### Sources
https://nomadcapitalist.com/2013/12/01/top-5-countries-fastest-internet-speeds-world/
https://whatdoesmysitecost.com/test/210312_AiRN_b422613c62939ec954b227d97bc50764#usdCost
https://www.webpagetest.org/result/210312_AiRN_b422613c62939ec954b227d97bc50764/
https://developpaper.com/question/what-does-finish-time-represent-in-the-network-column-of-chrome-devtools/

