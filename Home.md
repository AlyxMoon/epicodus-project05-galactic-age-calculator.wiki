# Epicodus Project 5 | Galactic Age Calculator

### Brief write-up

As per the instructions for this week, I made this project in a TDD mindset. I thought a nice long-term goal would be to allow a user to enter an age for any planet, and have the rest update to match. To that end, I wanted to make a function to handle all these use cases. I figured the easiest way would be to convert any age to earth age, and then set the rest of the planet ages based on that. That's what `GalacticAgeCalculactor.setAge()` is doing.

We also needed to add life expectancy, but that's essentially the same exact problem and so the relevant function is doing the same thing.

I put most of my focus on having a fun UI. My main goal was to make a "solar system" with rotating planets that you could click on and see the relevant age. So I did just that! I eventually added a sidebar which provides some inputs for the user, and shows their age based on the selected planet.

The solar system is a series of elements all rounded and rotating around the center. While I could have done this in CSS, I opted to use SCSS to make life much easier and avoid having to type out too many redundant rules.

And what I'm rather pleased about is how I made sure each rotation properly reflects how fast they would rotate, based on earth years (1 "earth year" takes 60 seconds). I was eventually going to provide an input that allows a user to speed up the rotation, but did not get around to it. So don't wait for Pluto to rotate, you'll be waiting for 4 hours!

Also, I know Pluto isn't a planet anymore. But it hurts my heart to leave the poor fella out.