# Hi, I’m Bill Chen.

I’m double majoring in Computer Science and Statistical Sciences at the University of Toronto, with a minor in Mathematics. I’m working on forecasting, and I spent the summer of 2026 at Kneron working on a compiler for edge AI chips.

[Personal website](https://personal-homepage-six-kappa.vercel.app/en/) · [中文主页](https://personal-homepage-six-kappa.vercel.app/zh/) · [English CV (PDF)](https://personal-homepage-six-kappa.vercel.app/resume/CV_EN.pdf) · [中文简历 (PDF)](https://personal-homepage-six-kappa.vercel.app/resume/CV_ZH.pdf) · [LinkedIn](https://www.linkedin.com/in/ziang-chen-396648344/)

[![A Toronto streetcar passes a pad thai shop, a soccer ball and a house for sale. Open Bill’s illustrated journal.](assets/toronto.png)](https://personal-homepage-six-kappa.vercel.app/en/#about)

I’m totally a foodie. I’ve tried just about every pad thai in downtown Toronto. If you know a place I’ve missed, I’d love to hear about it.

Say we both went to the same restaurant, but on different days. On [StoryPin](https://newhacks25final.vercel.app/), we’d each have our own story under the same pin. I built [that part of our map](https://github.com/billchenziang33/newhacks25/blob/9efc93dc028f8c8fd110fa106b8d40c8eb2a72c4/src/App.jsx#L40-L62) at NewHacks.

[See the map](https://github.com/billchenziang33/billchenziang33/tree/main/showcase#storypin)

## A few things I’ve worked on

### [QLEDA UpUp](https://personal-homepage-six-kappa.vercel.app/en/#qleda)

I built QLEDA UpUp for an IELTS school. If you’re a teaching assistant and you’ve just uploaded a marked assignment, you’ve already done your part. I set it up so the assignment comes off your list right then, and the teacher can include the same copy in that student’s feedback PDF for the day.

The school has used QLEDA UpUp to manage **33 teacher profiles** and **at least 111 student records**, including archived records. I estimate its economic value to the school at **$2,500**.

[Try it with a sample assignment](https://personal-homepage-six-kappa.vercel.app/en/#qleda) · [Before and after marking](https://github.com/billchenziang33/billchenziang33/tree/main/showcase#qleda-upup) · React, TypeScript, Node.js and MySQL · API v128 on CloudBase

### [Toronto Fourcast](https://github.com/billchenziang33/toronto-home-price-prediction-2026)

For SSU Data Dash, my team tried to predict how much a home in Toronto would sell for without knowing the asking price. I wrote the backtest so we could go through six months of sales one month at a time, always training on earlier sales.

One thing we tried was adjusting each estimate based on how far off we’d been on nearby homes. On the same 10,069 simulated sales, our median absolute percentage error went from **7.07% to 7.24%**, so we left that adjustment out.

[Compare the two runs](https://github.com/billchenziang33/toronto-home-price-prediction-2026/blob/main/reports/validation_report.md) · [See the backtest chart](https://github.com/billchenziang33/billchenziang33/tree/main/showcase#toronto-fourcast) · [Reproduce our predictions](https://github.com/billchenziang33/toronto-home-price-prediction-2026#reproduce-the-submitted-predictions)

### [Bill’s Small World](https://bill-chen-small-world.vercel.app/)

I had a bug where I could hold up five fingers and get a four. The rule I wrote was checking the other four fingers and returning the answer before it got to my thumb.

You can [try 4 and 5 with your camera off](https://bill-chen-small-world.vercel.app/). I used two sets of 21 hand landmarks for the example and only changed the position of the thumb. Here’s the [training code](https://github.com/billchenziang33/Bill-Chen-s-small-world#启动).

[See the two hands side by side](https://github.com/billchenziang33/billchenziang33/tree/main/showcase#small-world)

## Research and my internship

**Forecasting at U of T.** I’m trying to find out when it helps to show a model notes on its earlier mistakes. I run the same forecast twice, with and without those notes, and wait until both runs finish before I look at the actual outcome. [How I compare them](https://personal-homepage-six-kappa.vercel.app/en/#forecast)

**Kneron.** Part of my internship was figuring out why a chip would load the same weights more than once. When one of our changes slowed things down, I went back and compared the groupings each version of the compiler had actually tried. The new search had skipped a faster one. [More about my internship](https://personal-homepage-six-kappa.vercel.app/en/#kneron)

## A little more about me

I skate at Varsity Arena every week. In one of my classes, our group put together [a guide to figure skating scores](https://csc316-inside-figure-skating-progra.vercel.app/). You can pick a jump, see how the judges scored it and [look at the movement in 3D](https://billchenziang33.github.io/figure-skate-database-3d/).

[See how one combination earned 21.21 points](https://github.com/billchenziang33/billchenziang33/tree/main/showcase#figure-skating)

I also play soccer and cheer for Manchester City and Argentina. I love singing, and I made the top 15 in Toronto’s K王 singing competition and qualified for the finals.

After a trip to Cancún, I built [Iberostar Tour](https://vercel-public-wheat.vercel.app/) so my friends could see where I’d stayed. Pick **4F** to find my room. And yes, I put the restaurant menus on the map.

[![A frame from Jet Lag showing both hotels, the pools and the beach in the 3D resort I built. Open the project gallery.](showcase/poster.jpg)](https://github.com/billchenziang33/billchenziang33/tree/main/showcase)

[See the tour in motion](https://github.com/billchenziang33/billchenziang33/tree/main/showcase) · [Download the 28.5-second clip](https://github.com/billchenziang33/billchenziang33/raw/refs/heads/main/showcase/iberostar.mp4) · [Play soccer](https://vercel-public-wheat.vercel.app/party/games.html)

[More projects](https://personal-homepage-six-kappa.vercel.app/en/#projects) · [Memory Care](https://memory-care-lake.vercel.app/) · [Supply chain map](https://supply-chain-agent-gold.vercel.app/dashboard?demo=1)
