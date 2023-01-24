Ok, it's a work in progress, so it's kind of incomplete. Anyway,
# Adding Characters
## Source Code
You might need knowledge on Haxe by the way.

- `template` means that it's used as a placeholder. 

So, first, take this code:

			case 'dad':
				// DAD ANIMATION LOADING CODE
				frames = Paths.getSparrowAtlas('characters/DADDY_DEAREST', 'shared');

				animation.addByPrefix('idle', 'Dad idle dance', 24);
				animation.addByPrefix('singUP', 'Dad Sing Note UP', 24);
				animation.addByPrefix('singRIGHT', 'Dad Sing Note RIGHT', 24);
				animation.addByPrefix('singDOWN', 'Dad Sing Note DOWN', 24);
				animation.addByPrefix('singLEFT', 'Dad Sing Note LEFT', 24);

				addOffset('idle');
				addOffset("singUP", -6, 50);
				addOffset("singRIGHT", 0, 27);
				addOffset("singLEFT", -10, 10);
				addOffset("singDOWN", 0, -30);

				barColor = FlxColor.fromString(getColorCode(curCharacter));

				playAnim('idle');

Put it anywhere you want as long as it's inside `switch (curCharacter)`.

Rename the case from `dad` to your character's name.

There's an animation debug menu so use that for the offsets.

Finally, change `Paths.getSparrowAtlas('characters/DADDY_DEAREST', 'shared');` to `Paths.getSparrowAtlas('characters/template', 'shared');`.

And then, change these:
			

                            animation.addByPrefix('idle', 'Dad idle dance', 24);
				animation.addByPrefix('singUP', 'Dad Sing Note UP', 24);
				animation.addByPrefix('singRIGHT', 'Dad Sing Note RIGHT', 24);
				animation.addByPrefix('singDOWN', 'Dad Sing Note DOWN', 24);
				animation.addByPrefix('singLEFT', 'Dad Sing Note LEFT', 24);

To these:
			

                            animation.addByPrefix('idle', 'idle', 24);
				animation.addByPrefix('singUP', 'up', 24);
				animation.addByPrefix('singRIGHT', 'right', 24);
				animation.addByPrefix('singDOWN', 'down', 24);
				animation.addByPrefix('singLEFT', 'left', 24);

That's all for now!

## HScript
Coming soon!