# Victus (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Victus in the game](./docs/cover.webp)

![before](./docs/before.webp)

![broken](./docs/broken.webp)
<!-- /pictures -->

Heart aspects are special hearts that take the place of your normal ones. Eat one and it sits in your health bar. When a hit breaks it, it does something: it feeds you, sets your foes alight, calls a golem, or saves your life. Then it charges again.

Unofficial Marrow port of [Victus](https://github.com/glisco03/victus) by glisco (MIT). Not made by, endorsed by, or affiliated with the upstream author. Built for Marrow 0.3.18 and Minecraft 26.4.1. Client and server both need it.

## What it does

- 19 heart aspects with upstream's recipes and charge times, a Void heart that takes the last one out, a Broken Heart that takes all out, and the Blank Heart Aspect the others are made from.
- A hit breaks the heart at your new health and every heart above it. Hearts charge in order, as far as your health reaches.
- You can hold as many hearts as half your maximum health.
- Hearts are saved with the world by player, and stay through death.
- Potions of Bleeding Heart and Resurgence, brewed as upstream. Monsters with Heartbleed that a player kills can drop a Blank Heart Aspect.
- A Blank Heart Aspect that burns leaves a Void heart. An evoker can turn one into an Evoking heart.
- Broken Hearts in buried treasure, Heartbleed splash potions in dungeons and mineshafts.

There are no options, as upstream has none.

## Different from upstream

See `PARITY.md`. The main ones: there is no guide book, no button to remove a heart in creative, and drinking a potion into a Potion heart takes no drinking time.

## Better than the original

- Taking a Diamond heart out (Void or Broken Heart) takes its armour with it. Upstream leaves the armour on until you die or log in again.

## Install

In the Marrow launcher, or `marrow add victus`.

## Status

Its in-game test, [`tests/e2e/victus.json`](./tests/e2e/victus.json), passes in the real Minecraft 26.4.1.
