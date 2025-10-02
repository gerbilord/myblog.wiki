## Blog Background
This is my first personal blog post ever! I was inspired by my friend Josephine. She is one of the few developers I know that actually does developer stuff outside of work. After she completes a personal project, she will often make a blog post to remember what she did. I just forget. I won't forget anymore. That was the old me.

Side note: I don't forget everything I've done. Just the things that I don't take pictures of to hang on my wall. Turns out that is most of my personal projects. Who knew my Hearthstone Battlegrounds plugin would be hard to photograph?

"Get on with it!"

## Orbweaver Background
I have many varying keyboards. I keep getting new ones because the previous one isn't perfect. The only perfect device I've found is the Razer Orbweaver. It is a gaming keypad.

<img width="326" height="300" alt="image" src="https://github.com/user-attachments/assets/829231ea-b4d8-4a74-bb72-21e003c59fdd" />

It fits my hand so well, being __curvy__, and the thumb button is so well placed. It __feels__ amazing... or rather, I don't notice my fingers hurting after 10 hours of gaming.

My brother gifted me my first one in high school, which I still have. I've played many hours of Dota on that thing. I purchased another one for my home home.

One day I was playing Deadlock, and I accidentally double jumped. Or in Dota I accidentally used my ultimate. What the heck is happening? Turns out my thumb button is jittery...chatty? Anyways, it was broken, time to buy a new one... Except they don't make it anymore. And I'll be damned if I use the Razer Tartarus. That thing is garbage. I'll just use my Razer Orbweaver from home home. After a game with the other Orbweaver, I was very angry to discover THE SHIFT KEY WAS BROKEN.

Sigh... I have been thinking about designing an open source version... but that will take a while, I'll just fix the ones I have. I honestly don't know why I didn't think of this before. 

## Fixing it
I decided to fix the broken shift key first. It seems easier than the thumb button since the shift key standard mx switch. 

Let's crack this bad boy open. I followed some guide online that was very lacking. I discovered undocumented screws after almost breaking the plastic off. But I eventually got it apart!

<img width="240" height="190" alt="image" src="https://github.com/user-attachments/assets/071bfdac-0f97-48eb-85de-3cf0e1f09a4c" /> <img width="212" height="270" alt="image" src="https://github.com/user-attachments/assets/0dd769ae-808c-4da2-9040-dcdc7e2a5ba9" />

We have separated the PCB. Time to desolder the switch. I was not expecting this LED to be imbedded in the switch. I'll have to take it off too!

I learned something from this experience. I knew I was not very good at soldering. But holy hell do I __suck__ at desoldering. I would heat up the solder, then by the time I carefully put the soldering iron down and picked up the pliers to pull the switch out, the solder was hard again. I repeated this like 17 times. (I have purchased tools to hopefully help with my next desoldering experience).

This is how it looked like after pulling with pliers.

<img width="414" height="500" alt="image" src="https://github.com/user-attachments/assets/b37b87d2-9874-4502-9127-55ef7a669107" />


After more pliers I was able to get the metal out. I hope this poor board still works after I've incinerated the crap out of it.
<img width="414" height="500" alt="image" src="https://github.com/user-attachments/assets/70e58424-671b-49d6-bbf9-c6f07362d38e" />


I couldn't buy the same mx switch, it was some special Razer one that I couldn't identify online. So I purchased a pack of 20 'sample' switches. I compared each one to the pre-existing switch for the closest feel. I ended up going with an mx blue.

The soldering went much more smoothly, even if I definitely put too much solder.

<img width="400" height="500" alt="image" src="https://github.com/user-attachments/assets/a4c5e5ba-1366-4bdb-aad6-788dad616747" />
<img width="400" height="500" alt="image" src="https://github.com/user-attachments/assets/e1866f93-2b37-45c6-9e54-d3f487425b71" />



During my fight with desoldering, I also accidentally touched the soldering iron to a different switch... Turns out its not just the tip of the soldering iron that gets hot.

<img width="400" height="500" alt="image" src="https://github.com/user-attachments/assets/ad317f7f-fd8c-4c15-b35f-4ede592a7f25" />

I think it will still work, but I was worried the cap wouldn't fit. So I scraped off the excess with a knife.
<img width="200" height="250" alt="image" src="https://github.com/user-attachments/assets/fb2063df-66fa-49f8-86ae-a90bc9a8b7a4" />

After fighting with the ribbon cable, I was able to bring it to the computer to test the keys.

<img width="400" height="500" alt="image" src="https://github.com/user-attachments/assets/c6ae7d25-3d2e-4de9-9682-dc46c0a65132" />

Praise be! it worked! I almost broke it putting it back together. But I managed, I even had 2 extra screws! Hope those weren't important...

Its now fixed, and the shift key doesn't have an led, but I don't care!
<img width="818" height="1087" alt="image" src="https://github.com/user-attachments/assets/daa42ca6-5815-40f4-940c-216948303a1e" />




 