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