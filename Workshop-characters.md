Yes, workshop is also here! Kinda. Some characters are already done, but workshop is so huge I can't do them all.

---

## Using existing workshop characters

So by default, you will just be able to use the base cast. But there are more than 20 workshop characters already included! To use them, you need to go to the `Resources/Texts/Interface Lists/` folder. The interface will load the `Characters.txt` list when you open it, so you just need to modify the content, each line meaning a character.

There's a `Characters W.txt` file included, but it won't be used by anything, it's just there to show you the characters that are already done. I usually rename the two files so it's easy to swap between base cast and workshop.

## Adding a new workshop characters

You want to add a new worshop character? Ok, but be warned, you will have to add code to the scripts. Don't worry, I'll guide you through.

First of all, we need the character render, which can be found on your steam folder `Steam/steamapps/workshop/content/383980/`. Character folders are not named, so you will have to manually find the character you need. For this example, we will use Guadua's `1866016173` as it's the "official" example.

![](https://cdn.discordapp.com/attachments/574303886869790730/706804312457871370/unknown.png)

Inside the character's folder, you will find a `portrait.png` file, and that's what we need. As you can see on the image below (left), this render, as most other renders, has a lot of air from all sides. I usually crop them so we get as low resolution as possible (right), but hey that's personal preference.

![](https://cdn.discordapp.com/attachments/574303886869790730/706805812604960818/unknown.png)

Also, you may have noticed, but all renders already included are upscaled x4. This is so they can show more crisp on the overlay, since the original resolution being so low will make them show blurred (this has no effect on the vs screen). But if you don't mind the blurriness, you can go on with the original resolution. Just in case, there's a chance you can find workshop pngs already upscaled and cropped [here](https://drive.google.com/open?id=1SMjNgynt7c-VdKJJ9_wTcKSasS2NcVSF).

Ok, now that we got the png, next thing to do is to create a folder in the `Resources/Characters` folder with the name of the character, drop the png inside, and rename it `Normal.png` (if it's the default skin). Next, go to `Resources/Texts/Interface Lists` and add the name of your character as a new line on the `Characters.txt` file. And finally, go to `Resources/Texts/Interface Lists/Skin Lists` and add a text file with the name of your character. Inside that text, add new lines with the name of the skins, for now we can just type "Normal" as a single line.

![](https://cdn.discordapp.com/attachments/574303886869790730/706808791278157824/unknown.png)

From now on, you can now see the character on the interface *and in the overlay*! Right? Well, we still have to do a final step. We will now focus on the scoreboard, but the VS screen follows the same instructions.

![](https://cdn.discordapp.com/attachments/574303886869790730/706810205593403403/unknown.png)

This is the time to dive into the code. Open `Resources/Scripts/RoA Scoreboard.js` with your preferred text editor, and go all the way down until you see a big wall of character names and numbers. Those are the positions for the characters on the overlay. First we name the character, then we name the "neutral" position for the default skins, and then we give numerical positions (x, y, scale). Yes, you will have to position the image through code. It's not the coolest thing, but at least you only need to do it once per character!

![](https://cdn.discordapp.com/attachments/574303886869790730/706810600298250271/unknown.png)

So yeah, add your character and keep changing those numbers until it looks good.

![](https://cdn.discordapp.com/attachments/574303886869790730/706811720412430396/unknown.png)

You may have noticed, some characters have "alt" positions. This is for a collection of images that share the same position. I noticed some workshop characters (like Zetta or Mayu) have different arts for the character select screen, so I also included those. For them to work, you need to call the files `Alt (name of skin)`, and it will grab the new position. Also, these alts are only for the overlay, the VS screen will use the normal skins.

If you just want to add a single art with no recolors, you can do like the original skins (LoA, HD...) and create a new line with the name of the skin or png file. By default, the code will use the neutral position unless the name of the skin is there on the character positions.