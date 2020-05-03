Sadly, adding player custom skins is not a matter of changing some code like in the game, here we have to create and recolor our own images. But don't worry, it's actually not a hard thing to do!

You can do this in Gimp or Photoshop, and this is entirely up to your preferences.

## Recolor in Gimp

First thing you have to do is to go to this [folder](https://drive.google.com/drive/folders/1CNJJk-TG5IBsCdrLjXqPJJXJ_DtZHVLy) and download the template for the character you want.

Take a screenshot of your desired custom color and paste it into GIMP, and then open the template in a separate window.

![](https://cdn.discordapp.com/attachments/389887888134897664/706627741910433873/unknown.png)

Now, select the Pencil tool, and set the size to something really big *(I use the maximum size of 10k, but if your computer can't handle it, ~1k pixel size might be enough)* and make sure opacity is set to 100.

Take a look at the layers for the template, you'll see there are a lot of them. Each layer corresponds to every different colored zone that the characters can have. Right-click the first layer and then click on `Alpha to selection`.

![](https://cdn.discordapp.com/attachments/322507067573272597/706635100887973988/unknown.png)

You'll notice that a big area has been selected, and if you take a closer look, you'll see that it's all just one color, as I said earlier. Now, in the screenshot, look for the area that corresponds to that body part that you've highlighted. Most of them are pretty easy to spot, but just in case, they're all labeled in a way that can somewhat help you find them.

Once you've located the area *(you might have to zoom in a little for some shades and shadows)*, hold `Ctrl` and click there: this will select the color of that body part. Now, just click and drag the pencil all over the template to paint that layer with the new color.

![](https://media.discordapp.net/attachments/322507067573272597/706640078851801138/unknown.png)

Once you've done that, simply repeat this process with all layers until you hit the `Outline` layer; after that one, all colors stay the same no matter the skin you're using. Once you're done, just hit `Ctrl+e` to save the image as a `.png` file and you're done!

[Video demonstration](https://www.youtube.com/watch?v=5Z88JedBLuQ).

## Recolor in Photoshop

First you need to grab an image from [The Folder™](https://drive.google.com/open?id=1SMjNgynt7c-VdKJJ9_wTcKSasS2NcVSF) of the character you need (make sure it's the regular image, not an "OR").

Open the character you need on photoshop, and take a screencap of the custom skin screen ingame with your skin.

![](https://cdn.discordapp.com/attachments/574303886869790730/706162077042999326/unknown.png)

Go to `Select` -> `Color Range`, set fuzzines to 0 and select the color you want to change.

![](https://cdn.discordapp.com/attachments/574303886869790730/706162346049142854/unknown.png)

Now that we have what we need selected, press `B` (brush tool), alt-click the color you need on the custom color image and paint the new image with that color.

![](https://cdn.discordapp.com/attachments/574303886869790730/706164092666249286/unknown.png)

Now... repeat the process until you finish! Then, save the image as png.

---

Now that we have the png, we need to do some last things. First, name the png like the player name this skin will belong to, and drop it on `Resources/Characters/*the character you need*`. For example:

![](https://cdn.discordapp.com/attachments/574303886869790730/706166712768397332/unknown.png)

And for it to appear on the interface, we need to go to the `Resources/Texts/Interface Lists/Player Skins` folder and edit the character text file, adding a new line with the name of the player:

![](https://cdn.discordapp.com/attachments/574303886869790730/706167358351212645/unknown.png)

Now, it will appear whenever we type the player name on the interface while having the character selected.

*(Thanks Frikinin for the GIMP tutorial!)*