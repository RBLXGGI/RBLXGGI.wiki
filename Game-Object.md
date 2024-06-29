Each game in the index is represented by a JSON object. This object has 10 properties.

# Property List
- `name`: the name of the game [string]
- `id`: the placeid of the game [integer]
- `thumb`: the game's thumbnail [string (URL to image)]
- `desc`: a description of the game [string (HTML)]
- `author`: the creator (or group) of the game [string]
- `price`: the cost in robux to play the game (0 if free) [integer]
- `monelevel`: the monetization level, a value that describes how the game is monetized [integer]
  - `0`: The game is 100% free. No payments to access, no gamepasses, no robux purchases, etc.
  - `1`: The game costs a one-time payment to access. It has no other forms of monetary gain.
  - `2`: The game has DLC in the form of one-time-purchase gamepasses.
  - `3`: The game is has micro-transactions but they aren't used to exclusively for predatory practices. The game also cannot use its currency to give advantages in multiplayer (P2W). For example, if the currency can be earned without making a single purchase.
  - `4`: The game is literally designed around profit motivations, whether that speaks to its quality or not. This includes currencies that can only be purchase or very, very rarely obtained without purchase. Also includes any game that provides an advantage to players who purchase. Also includes games that use gacha mechanics (iff it can be played faster through microtransactions).
- `private`: describes the pricing strategy of private servers [integer]
  - `0`: free
  - `1`: one-time purchase
  - `2`: subscription
  - `3`: unavalible
- `privateprice`: the price of a private server (per month if private==2) [integer]
- `tags`: an array/list of tags to categorize the game [array of strings]

# Example Object
Here is an example of what a typical Game Object would look like
```
{
	"name":         "Example",
	"id":           1234567890,
	"thumb":        "https://example.com/image.png",
	"desc":         "<p>Descriptions are written in HTML!</p>",
	"author":       "Mr. Example",
	"price":        0,
	"monelevel":    0,
	"private":      0,
	"privateprice": 0
	"tags": ["FPS", "Multiplayer", "PC", "Finished", "2019", "Colorful", "Ages 13+"]
}
```

# Template Object
Below is a template of the object
```
{
	"name":         "",
	"id":           0000000000,
	"thumb":        "",
	"desc":         "",
	"author":       "",
	"price":        0,
	"monelevel":    0,
	"private":      0,
	"privateprice": 0
	"tags": []
}
```
# Guide
This is a tutorial that will help you get the necessary information to fill out a game object.
## name
The name is the easiest. Just copy and paste the name of the game from Roblox.
## id
The ID for the game is the number found in the URL.
## thumb
For the thumbnail, you need to find the icon asset on the creator hub. This can easily be done using the RoSeal extension which adds a drop down menu found next to the game's name that has an option called "View Icon Asset."

Once you get to the icon asset, simply right click and copy the image link.
## desc
The description will require some manual work, so open a text editor to help. Descriptions are written in HTML.
1. On the game page, press F12 or CTRL+SHIFT+I to open the developer tools. Click on the element selector and then select the game's description.
2. Right click the `<pre class="text game-description">` and then go to copy > inner HTML. Then paste this into your text editor.
3. Now add `<br>` to the end of each line and then remove all the line breaks so that everything is on one line.
4. Now, just in case, open your 'find and replace' tool in your text editor. Set find to `"` and replace to `\"`, then replace all.
5. Now you can copy and paste this into the desc value on the JSON object.

Prior to step 3, you are allowed to add additional information to the description such as social links, additional information, and other things people may deem useful.
## Author
Author is another easy one. Simply copy and paste the name found under the game name.
## price
If the game costs Robux to play, set the value to that price. If it's free just make it 0.
## monelevel
This is a number from 0-4. Use the guide below to help determine which number to set it to.

- `0`: The game is 100% free. No payments to access, no gamepasses, no robux purchases, etc.
- `1`: The game costs a one-time payment to access. It has no other forms of monetary gain.
- `2`: The game has DLC in the form of one-time-purchase gamepasses.
- `3`: The game is has micro-transactions but they aren't used to exclusively for predatory practices. The game also cannot use its currency to give advantages in multiplayer (P2W). For example, if the currency can be earned without making a single purchase.
- `4`: The game is literally designed around profit motivations, whether that speaks to its quality or not. This includes currencies that can only be purchase or very, very rarely obtained without purchase. Also includes any game that provides an advantage to players who purchase. Also includes games that use gacha mechanics (iff it can be played faster through microtransactions).
## private
This is a number from 0-3. Use the guide below to help determine which number to set it to.

- `0`: free
  - Private servers can be made for free which no purchase necessary
- `1`: one-time purchase
  - Private servers can be created by making a one-time purchase.
- `2`: subscription
  - Private servers require a subscription fee of Robux to maintain.
- `3`: unavailable
  - Private servers are not supported on the game.
## privateprice
This is the cost of a private server OR the monthly cost of a private server, depending on what you put for above. Set to 0 if private servers are free or unavailable.
## tags
This is an array of strings that help differentiate the game. It works similar to tags on steam or itch.io. Check out the [Tag List](https://github.com/RBLXGGI/RBLXGGI/wiki/Tag-List) for a list of common tags to use. You don't have to exclusively use the tags on this list, you can write your own if you want.

Although, it is recommended you have at least one of the tags from each of the following categories: Genre OR Subgenre, Multiplayer, Platform, Game State, Year of Release, and Age Rating.