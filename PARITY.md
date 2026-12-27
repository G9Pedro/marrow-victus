# Parity with Victus d7166d89

Upstream: https://github.com/glisco03/victus by glisco, commit d7166d899c79d212e1e049f28fc17d9058c97e0a.

| Upstream | Here |
|---|---|
| 19 heart aspects, charge times, food values, recipes, order of charging and breaking | Same |
| Hearts kept in the player's data, copied on respawn | Saved with the world by player UUID |
| Heart pictures, charge outline, potion colour | Drawn over vanilla's hearts after they are drawn, with the same shake and wave. The outline lies on top of the heart, not under it |
| Coloured item names | Nearest of the 16 text colours |
| Tooltip | Same text; long descriptions stay on one line |
| Effects of a breaking heart happen during the hit | Totem and Light act at once when the hit would kill; the rest on the next tick |
| Totem heart: saves the player, eats a totem for +15, else +5 | Same |
| Light heart: undoes fall damage, floating item and particles | Health and floating item; no extra poof particles |
| Light heart on a deadly fall: sets the health to the damage, so a long fall can leave you fuller than before (`LightAspect.handleBreak`) | Fixed: the health from before the fall |
| Potion heart: drinking a potion fills an empty one | Right click fills it at once, no drinking time. Effects are kept as they were in the bottle |
| Creeper explosion with its own death message | A plain explosion: no own damage type |
| Archery arrows with punch 2 | Same, from a punch 2 bow given to the arrow |
| Draconic cloud with a "true damage" effect | The server deals the 6 magic damage itself, with the cloud's timing: a second's wait, then at most once a second each |
| Vexes have iron swords and go for the nearest living thing but their owner | Same. They leave creative and spectator players, other vexes and armour stands |
| Iron golem drops nothing and turns on a weak owner | Same, checked twice a second |
| A heart's own damage (blaze, cloud, void, broken, harming) breaks other hearts | Same, dealt right after the hit |
| Grilled heart "eats" cooked mutton | The same hunger and saturation, and a burp |
| Icy heart: no friction while charged | Friction modifier attribute set to nothing |
| Evoker casts a spell on a lone blank heart | Same result, sounds and wait between two; the evoker does not raise its arms or look at it |
| Blank heart burnt leaves a Void heart | Same, when it is in fire or lava as it is destroyed |
| Recipe book entries unlock with the guide book | Unlock with a Blank Heart Aspect |
| Guide book | Left out: the Lavender book library is not on Marrow |
| Creative tab buttons, "Remove First Heart", hearts shown in the tab | Left out: no operation adds buttons to the creative screen |
| Hardcore Revival: a charged Totem heart stops the knockout | Left out: that mod is not on Marrow |
| Ignored by the Origins diet | Left out: Origins is not on Marrow |
| Iron heart description | Reworded, upstream's was a developer's note with a swear word |

## Better than the original

| What | Proof |
|---|---|
| Removing a Diamond heart removes its armour | `HeartAspectComponent.removeAspect` never calls `removeModifiers`; test "diamond armour comes off with the heart that gave it" |
