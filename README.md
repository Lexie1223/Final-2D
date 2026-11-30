# GDIM 31 Final: 2D
## Devlogs
### Milestone 1
One technical problem I encountered was that the cat sometimes got stuck near the walls or fell through the edge of the floor. At first, I thought there was something wrong with my jumping code so I checked OnCollisionStay2D() in my player class. This method checks the Ground tag and contact normal to determine whether the player can jump. I first tried using a Physics Material 2D with zero friction, but the cat could still fall near the edge. Then I checked the green collider outlines in the Scene view and adjusted the Size and Offset of the BoxCollider2D components to remove the gaps between the floor and walls. After these changes, the cat could move and jump normally without falling out of the level.


### Milestone 2
TODO.

## Playtesting Reports
### Milestone 1
#### Report 1
https://frenchfries666.itch.io/milestone1-2d to xiangyi Li

I really like the visual design of your game. The platforms, in particular, create a feel reminiscent of a 2D maze. The game offers a fair challenge since there are many items to collect, completing all objectives within the time limit definitely requires some practice. No bugs were encountered during my playthrough.

#### Report 2
https://raincozhang.itch.io/milestone1 to xinyue Zhang

I really liked the simple and clean visual design of your game because it made the environment easy to understand and the items easy to find. However, I noticed that the items flew a little too far when I kicked them, so I think slightly reducing the kicking force could improve the gameplay experience. I did not encounter any noticeable bugs during my playtest.

### Milestone 2
#### Report 1
TODO.

#### Report 2
TODO.

## Open-Source Assets
- [Interior sprites](https://rcpstd.itch.io/interior-tileset-asset-pack-16x16)
- [Ninja cat sprites](https://opengameart.org/content/cat-fighter-sprite-sheet)
- [Food sprites](https://ghostpixxells.itch.io/pixelfood)
- [More food and item sprites](https://ipixl.itch.io/pixel-art-items-part-1)
