---
layout: single 
title: "Assignment 3: Visual AI and Culture: Snoopy, Pochacco, and Miffy"
permalink: /assignment3/ 
---

Sarah Farzaneh

Professor David Wrisley

IM-UH 1511 Introduction to Digital Humanities

The Great Dissection of Snoopy, Pochacco, and Miffy Parallels

Cartoon characters have been a great part of all our childhoods, especially the humorous, cute, and tiny cartoon animals. This distant viewing assignment demonstrates the different ways how white fur and black details on characters make them similar. 

When I first began building the corpus, I tried using image downloader to get all my images, but I found that it did not get all the images of the characters I wanted and would get different images instead. For this reason, I ended up choosing all the images one by one myself from Pinterest so I chose every image accordingly. I tried choosing images more than just drawings of a figure that would be always in the same style, I mixed actual pictures of a stuffed animal of the chosen characters, and made sure to mix in the many different outfits they are drawn in. Since Miffy, Snoopy, and Pochacco are all the type of cartoon animals people put everywhere (in albums, shows, comics, etc) it was not a difficult process to find unique pictures of them, especially since many fans draw them in their own artstyle. Then I ended up with a folder named “similar characters” with four different folders inside for Miffy, Snoopy, Pochacco, and I also added a folder inside called “snoopywithcharacters” where all the images inside were, as the name suggests, Snoopy with different characters. It was 137 images in total. 

Additionally, I decided to name each of my folders by the names of each character (like Snoopy, Pochacco, Miffy) to see what level of accuracy the data analysis would get if the names of the characters were provided. I added a Snoopy with characters folder too to see how it would react if these similar images suddenly were in the same image. Initially, I was going to name each folder depending on the pose, outfit, and background that follows with each image of these characters, but then I decided to go for something less complicated to see how it would handle images that feel too simple and straightforward.

![folders](../assets/images/folders.png)

In Orange Data Mining, I put the “similar characters” folder in, then when I clicked on image grid, I noticed that on the top left it grouped more minimalistic images with tiny figures floating in a blank background and black and white text followed with it like in the Miffy image (The image just says “Miffy”) with simple drawings. In the top right, all the images are on more warmer tones compared to other images in the grid. Also, one of the figures in the images in that group has a full shadow covering it while it’s out in the sun so it probably got grouped into the top right due to that. 

Moving on, in the bottom left it is more simplistic (and similar to the top left) where the figures are drawn with just plain black lines and if the image had any color it would also be plainly colored clothes only. In the bottom right, the images there are more packed, or they feel all over the place. The backgrounds in some of the images have a lot of color and textures with the characters being the center of the image. 

![orange](../assets/images/orange.png)

I used SqueezeNet first, then moved to InceptionV3 to compare the results that I got. I used hierarchical clustering for both. With SqueezeNet, it grouped realistic and textured characters, so it was not focusing on how the characters are displayed. What mattered the most to it was central rounded silhouettes and saturated color blocks rather than if the image was photographic or illustrated. I found it unclear why a 3D plush photo, a pixel-art landscape, and flat character drawings would all end up in the same cluster, since they all belong to completely different kinds of art. I am assuming it is due to all of them having the same round bright red, pink, blue colors standing out in the middle. Or it could be because it is a smaller model so it does not focus on texture and it matters too little for it. 

![sqe](../assets/images/sqe.png)
![sqeh](../assets/images/sqeh.png)

On the other hand, with InceptionV3, the clusters I looked at were much more consistent in style. It grouped Pochacco images that had the illustrated white dog with black floppy ears in the center of a plain bright background, and there was one Snoopy with character image but it makes visual sense for it to be added there since the image followed the same concept as all the Pochacco’s. It is also important to note that all the eyes of the characters in this cluster are literally just two black dots, so InceptionV3 focuses more on artstyle and background simplicity compared to SqueezeNet. 

![incep](../assets/images/incep.png)
![inceph](../assets/images/inceph.png)

If the grouping was up to me, I would leave Snoopy and Pochacco as separate clusters rather than group them based on eye shape and background; even if it does make visual sense. These clusters also connect to Impett and Offert (2023), because while I am using these neural networks to analyze my chosen character’s parallels, I am also doing the reverse since I am looking at what these networks themselves “see” as they do not know who Miffy, Snoopy, and Pochacco are, they are only seeing the shapes, colors, and art styles. I find this intriguing as it portrays how a computer understands things we view as a norm to have some form of social knowledge on, it really highlights how nothing could compare to the complexity of a human brain and how we comprehend things, even from a very early age. 

Furthermore, when I clicked on the confusion matrix for both, it revealed that SqueezeNet got 84 out of 137 right and InceptionV3 got 69 out of 137 correct. This proves that SqueezeNet got more exact matches, especially with Snoopy where it was 19 correct compared to InceptionV3 which was only 11. Even with the Snoopy with characters file, SqueezeNet got 6 more images right (27 images) unlike InceptionV3. Also, I noticed a human error in my Snoopy file, where I accidentally added a pancake Miffy image to that folder instead. I only realized I did that when I opened the Snoopy images misclassified into Pochacco then I saw a Miffy image. This demonstrates how distant viewing can help find human errors too.  

![squeeze](../assets/images/squeeze.png)
![ssm](../assets/images/ssm.png)

![insception](../assets/images/insception.png)

Since there was a confusion between Snoopy and Pochacco, I wondered if it was just a coincidence that they looked too similar, but it turns out that Pochacco was intentionally created that way. In ["If you love Pochacco, you may have PEANUTS to thank" on r/sanrio](https://www.reddit.com/r/sanrio/comments/1fre6u0/if_you_love_pochacco_you_may_have_peanuts_to_thank/) it was mentioned that Japan really adored Charlie Brown and his friends, especially Snoopy. Sanrio was the official manufacturer of “PEANUTS” merch in Japan, and when their contract ended, in 1989 they decided to introduce their own white puppy inspired by Snoopy, called Pochacco who was loved by Japan as much as Snoopy was. However, the computer does not recognize these facts, and it only looks at the way the character is styled, colored, and shaped, following with the background that comes with the image.  

This also relates to Arnold and Tilton's chapter on distant viewing, because computers do not see characters the way we do, they read images as numbers and pixel patterns, and only make sense when you zoom out and interpret them if followed by context made by a human. Therefore, even though distant viewing helps recognize patterns across all the 137 images of Miffy, Snoopy, and Pochacco, the results are not completely objective since the folder names I chose and the way the models are built shape what gets clustered together.

Besides using Orange Data Mining for this assignment, I added my Snoopy folder in DV explorer, into image classification, and the results that I got were either somewhat accurate, or completely different from what the image actually is. There was a Snoopy resting image that got 30.64% classified as an envelope. I am assuming it is because the position Snoopy is in looks like a closed envelope if I put myself in the perspective of how a computer would see it, however it is still quite unclear. There was also 4.02% paper towel, and I understand it is because Snoopy is almost fully white, and the image already has a white background, also the minimal amount of black in this picture can create a dirty paper towel, or illustrated paper towel look. To add on, DV explorer got a pancake Miffy image almost correct, where it said 13.91% chocolate syrup, and 8.86% soup bowl. This indicates that it can recognize simple images of everyday life, as many people eat pancakes with syrup on bowls all around the world. However, this was not a soup bowl, but maybe it recognized it as that due to the angle of the picture. Also, this was not chocolate syrup, but pancake syrup (I doubt it would know the difference though).

![dvsno](../assets/images/dvsno.png)

![dvmif](../assets/images/dvmif.png)

Ultimately, our beloved tiny cartoon animals are well known all over the world, so many people are able to immediately distinguish them, unlike computers. Computers are unable to see like we do with our own two eyes, they look at patterns and pixels. This assignment has taught me more about the difference between how we look at things versus computers, and that the way they analyze images is distinctly different.