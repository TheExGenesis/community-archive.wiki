One of the first apps we built on top of the Twitter Community Archive is a "Google trends" like app. Try it here: https://labs-community-archive.streamlit.app/. [Source code](https://github.com/TheExGenesis/community-archive-apps/).

Below is a few interesting use cases & insights people have found so far using this tool. _(If you find anything novel/interesting please let us know!)_

## Visualizing how ideas spread over time 

Most of the people who have contributed their twitter data so far belong to a community called "tpot" (this part of twitter). It didn't always have this name, some people called it "postrat" or "ingroup" before it got its current name. We can see this happening in the graph below:

<img src="https://github.com/user-attachments/assets/fc3264fb-4b7b-4be8-99b5-7f3b64c91c8a" width="400" />

- Sept 2021, the word "tpot" first appeared
- By March 2022, its usage grew to match the other competing names
- Right after that inflection point, "postrat" & "ingroup" usage died, the community had accepted the new name

We can select a region of this graph to filter tweets by that time range. 

<img src="https://github.com/user-attachments/assets/73bd2b6e-6e45-47bf-9247-216fa7715fe2" width="550" />


The individual tweets you find here all link back to twitter, so you can read the context of the discussion even though we only have a very small subset of twitter data. This is the real power of integration over data silos: we don't need all the data to find useful insights. Individual communities can create these open source "views" into their own data & use it side by side with the global search tools. 

The really exciting thing about this being open source / open data is that we can recreate this search _across communities_. In the future we could plug in Mastodon/Blue sky data, or even blog posts on LessWrong / Substack. You could track how ideas spread across these channels (take the most popular blog posts, how many of them originate as discussions on twitter. Or vice versa: which blogs trigger the most discussion & generate new vocabulary for the community?)



--- 

Notes:

- At the time of writing, this is searching ~3 million from 120 accounts.
- ChatGPT in google trends
- Vibecamp
- X Premium Radar