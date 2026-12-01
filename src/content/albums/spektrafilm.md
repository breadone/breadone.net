---
title: "Spektrafilm is so fucking cool"
pubDate: "2026-12-01"
location: "New Plymouth & Auckland, New Zealand"
---

Been playing around with Spektrafilm. If you haven't heard of it, it's a python library that simulates the characteristics of film within a photo. If that sounded kinda buzzwordy and begging for mountains of vibecoded photo editing software.... yeah I thought so too but it really does work!! 

It's honestly super interesting the way it works, taking the published datasheets of the emulsions from the manufacturers and simulates different wavelengths of light (ie, colours from your photo) interact with the film base and then with the photo print paper of your choice.

So a filter then? Surprisingly not! I absolutely love the halation effect in film, where brighter areas get diffused slightly. It gives the image an overall softer look and to me at least is a huge part of what gives film its look. It's nearly impossible to emulate with a static LUT, since it by definition affects areas around points of light rather than going pixel by pixel.

Spektrafilm handles this brilliantly, you can very clearly see the halation in these shots on top of the usual filmic colours that everybody loves.

My frontend slop of choice is called [Negs](https://getnegs.com). The wrapper you choose doesn't really matter, this one just looked nicest to me. Very highly recommend giving it a go if you enjoy the look as much as I do though