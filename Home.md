#Welcome to the ruby_character_generator wiki!

source material: [Pathfinder Character Sheet](http://www.wou.edu/~joles12/CS196/PATTH/PathfinderRPGCharacterSheet.pdf)

## Game class
  The main class, currently holds simple dice rolling and ability score generating methods.
At this stage the game class works less like a tabletop game and more like a character generator, though we have plans to eventually use User, and GameMaster classes to play an entire session via the Game class.


## Character class
  Fairly self-explanatory, the character class holds all attributes associated with a pathfinder character. These include level, race, class, all held items and known spells, as well as ability scores and modifiers ect. ect.


## CharacterRace class
  Character race effects ability modifiers, adds ranks to particular skills and effects saving throws and changes other attributes in more complex ways.   


## SkillSet class
  fairly simple so far, the SkillSet class just holds a hash of all available skills and a few methods for updating and displaying a given character's skills


## CharacterClass class
  Holds Character attributes dependent on class, such as feats, hit dice, base attack bonus, blah blah blah.  It also holds the level_table attribute which is a table for level advancement.
[Fighter level advancement chart](http://www.d20pfsrd.com/classes/core-classes/fighter#TOC-Class-Skills)


## ClassLevel class
  This class holds the table previously mentioned in CharacterClass, it takes the form of a 2d hash.







